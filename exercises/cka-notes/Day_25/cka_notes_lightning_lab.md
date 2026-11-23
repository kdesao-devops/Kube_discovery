# Day 19 — Lightning lab

**Score: 77 / 100 — passing grade 80% → Failed.** Raw shell history: [`cka_lightning_lab_history.md`](cka_lightning_lab_history.md).

| Task | Topic | Points | Result |
|---|---|---|---|
| 01 | kubeadm upgrade 1.36 → 1.37 | 15 | ✅ |
| 02 | custom-columns to a file | 15 | ✅ |
| 03 | broken kubeconfig | 8 | ✅ |
| 04 | rolling update + change-cause | 12 | ✅ |
| 05 | alpha-mysql PVC | 20 | ❌ 1/3 checks |
| 06 | etcd backup | 10 | ✅ |
| 07 | pod with a secret volume | 20 | ❌ 2/4 checks |

> **Lesson #1**: as soon as the task imposes a container name, a volume or `readOnly` → `k run` is not enough: `--dry-run=client -o yaml` → edit → `apply`. Reread every word of the task against the YAML before moving on. Task 07 alone = 20 points (~87% with it).

---

## Task 01 — Upgrade 1.36 → 1.37 (one node at a time, gold-nginx rescheduled)

Order: **drain** → kubeadm package → `kubeadm upgrade apply` (control plane) / `kubeadm upgrade node` (worker) → kubelet/kubectl → `daemon-reload` + restart → **uncordon**.

### Control plane

```bash
k drain controlplane --ignore-daemonsets             # gold-nginx moves to node01
k get pods -o wide -A -w

sed -i 's#/v1.36/#/v1.37/#' /etc/apt/sources.list.d/kubernetes.list   # apt repo is per minor
apt-get update
apt-cache madison kubeadm                            # latest 1.37 patch -> 1.37.2-1.1 (exact string, no "x")

apt-mark unhold kubeadm && apt-get install -y kubeadm='1.37.2-1.1' && apt-mark hold kubeadm
kubeadm upgrade plan
kubeadm upgrade apply v1.37.2

apt-mark unhold kubelet kubectl && apt-get install -y kubelet='1.37.2-1.1' kubectl='1.37.2-1.1' && apt-mark hold kubelet kubectl
systemctl daemon-reload
systemctl restart kubelet
k uncordon controlplane
```

`kubeadm upgrade plan` shows two targets: latest patch of the current minor **and** next minor → the table below is the 1.36 option, ignore it (task = 1.37):

```text
COMPONENT   NODE           CURRENT   TARGET
kubelet     controlplane   v1.36.0   v1.36.6
kubelet     node01         v1.36.0   v1.36.6
```

### Worker node01

```bash
k drain node01 --ignore-daemonsets                   # from controlplane: node01 has no admin kubeconfig
k get pods -A -o wide -w                             # gold-nginx back on controlplane

ssh node01
sed -i 's#/v1.36/#/v1.37/#' /etc/apt/sources.list.d/kubernetes.list
apt-get update
apt-mark unhold kubeadm && apt-get install -y kubeadm='1.37.2-1.1' && apt-mark hold kubeadm
kubeadm upgrade node                                 # worker: syncs kubelet config from the cluster (often no visible change) — skipped in the lab
apt-mark unhold kubelet kubectl && apt-get install -y kubelet='1.37.2-1.1' kubectl='1.37.2-1.1' && apt-mark hold kubelet kubectl
systemctl daemon-reload
systemctl restart kubelet
exit

k uncordon node01
k get nodes                                          # both v1.37.2
k get pods -o wide | grep gold-nginx                 # still on controlplane (uncordon doesn't move pods back)
```

> Pitfall from the task: kubelet won't start with `--pod-infra-container-image` (flag removed in 1.35) → remove it from `/var/lib/kubelet/kubeadm-flags.env`, restart the kubelet.

---

## Task 02 — Deployments of admin2406 → `/opt/admin2406_data`

```bash
k get deploy -n admin2406 --sort-by=.metadata.name \
  -o custom-columns=DEPLOYMENT:.metadata.name,CONTAINER_IMAGE:.spec.template.spec.containers[*].image,READY_REPLICAS:.status.readyReplicas,NAMESPACE:.metadata.namespace \
  > /opt/admin2406_data
cat /opt/admin2406_data
```

- Image: `.spec.template.spec.containers[*].image` · ready count: `.status.readyReplicas` (not under `template`).
- `k get deploy -n <ns> -o json` to find the path before writing the columns.

---

## Task 03 — Broken `/root/CKA/admin.kubeconfig`

Wrong apiserver port in `server:` → `6443` (compare with `--secure-port` / `--advertise-address` in `kube-apiserver.yaml`).

```bash
cat /root/CKA/admin.kubeconfig
cat /etc/kubernetes/manifests/kube-apiserver.yaml
vi /root/CKA/admin.kubeconfig
k get nodes --kubeconfig /root/CKA/admin.kubeconfig  # verify
```

---

## Task 04 — nginx-deploy 1.16 → 1.17 + change-cause

```bash
k create deployment nginx-deploy --image=nginx:1.16 --replicas=1
k get deploy nginx-deploy -o jsonpath='{.spec.template.spec.containers[*].name}'   # -> nginx
kubectl set image deployments/nginx-deploy nginx=nginx:1.17                         # <container>=<image>
k annotate deployments.apps nginx-deploy kubernetes.io/change-cause='Updated nginx image to 1.17'
k rollout history deploy nginx-deploy                # CHANGE-CAUSE shown
```

> `k create deployment` names the container after the **image** (`nginx`), not the deployment → `nginx-deploy=nginx:1.17` fails. `--record` is deprecated: use the annotation.

---

## Task 05 — alpha-mysql not running (❌ failed)

What I did: `k get all -n alpha`, `k get pv`, `k describe pvc alpha-claim`, then `k edit pvc alpha-claim` → **doesn't work**: a PVC spec is immutable (except increasing `resources.requests`), the edit is refused.

Correct approach (names to check in the lab):

```bash
k get pv alpha-pv -o yaml                            # capacity, accessModes, storageClassName (PV = cluster-scoped, -n ignored)
k get deploy alpha-mysql -n alpha -o yaml | grep -A3 claimName   # PVC name the deployment expects
k describe pod -n alpha <pod>                        # event: persistentvolumeclaim "<name>" not found
```

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: <claimName from the deployment>
  namespace: alpha
spec:
  storageClassName: <same as alpha-pv>
  accessModes:
  - <same as alpha-pv>
  resources:
    requests:
      storage: <= alpha-pv capacity
  volumeName: alpha-pv                               # optional: force the binding
```

```bash
k get pvc -n alpha                                   # Bound   alpha-pv
k get deploy -n alpha                                # 1/1
```

---

## Task 06 — etcd backup

```bash
ETCDCTL_API=3 etcdctl --endpoints=https://127.0.0.1:2379 \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/server.crt \
  --key=/etc/kubernetes/pki/etcd/server.key \
  snapshot save /opt/etcd-backup.db                  # path required
etcdutl snapshot status /opt/etcd-backup.db -w table # verify
```

---

## Task 07 — secret-1401 with a secret volume (❌ failed)

What I did: `k run secret-1401 -n=admin1401 --image=busybox -- sleep 4800` → container named `secret-1401` (`k run` = pod name) and **no volume**.

```bash
k run secret-1401 -n admin1401 --image=busybox --dry-run=client -o yaml -- sleep 4800 > secret-1401.yaml
vi secret-1401.yaml
```

```yaml
spec:
  containers:
  - name: secret-admin                               # rename
    image: busybox
    args: ["sleep", "4800"]
    volumeMounts:
    - name: secret-volume
      mountPath: /etc/secret-volume
      readOnly: true
  volumes:
  - name: secret-volume
    secret:
      secretName: dotfile-secret                     # secretName, not name
```

```bash
k apply -f secret-1401.yaml                          # pod already exists -> k replace --force -f secret-1401.yaml
```

---

## To review

- [ ] **Lesson #1**: container name / volume / readOnly imposed → dry-run YAML, reread the task against it
- [ ] Redo task 07 from scratch: secret volume `readOnly`, `secretName`, custom container name
- [ ] Redo task 05: PV ↔ PVC binding (storageClassName, accessModes, size, `volumeName`), PVC spec immutable
- [ ] Upgrade without notes, worker included: repo → kubeadm → `kubeadm upgrade node` → kubelet → restart → uncordon
- [ ] `drain` from the control plane only; check where gold-nginx ends up
- [ ] custom-columns + `--sort-by` from memory (`containers[*].image`, `.status.readyReplicas`)
- [ ] `set image`: find the container name first
- [ ] Redo the full Lightning lab and pass 80%
