# Day log — Mon 2026-11-30 (D-4)

## Results

| Exam | Score | Pass | Points lost |
|---|---|---|---|
| Lightning lab, attempt 1 | 80 % | 80 % | Forgot to change the pod name |
| Lightning lab, attempt 2 | **100 %** (45 min) | 80 % | — |
| Mock exam 1, attempt 1 | 85 % | 74 % | `NODE_NAME` from `metadata.name` instead of `spec.nodeName`; wrong name for `hr-web-app-service` |
| Mock exam 1, attempt 2 | **96 %** | 74 % | Q12 Helm partial |

**Exam booked: Fri 2026-12-04, 2:30 PM Europe/Paris, 120 min, online proctored.**

---

## Lightning lab

### Q1 — kubeadm upgrade 1.36 → 1.37

```bash
sudo apt-cache madison kubeadm                     # empty for 1.37 → repo still points to v1.36
vi /etc/apt/sources.list.d/kubernetes.list         # v1.36 → v1.37 in the URL
sudo apt update && sudo apt-cache madison kubeadm
sudo apt-mark unhold kubeadm && sudo apt-get install -y kubeadm='1.37.3-1.1' && sudo apt-mark hold kubeadm   # full version string, '1.37' fails
sudo kubeadm upgrade plan
sudo kubeadm upgrade apply v1.37.3
kubectl drain node01 --ignore-daemonsets           # gold-nginx moves to controlplane
sudo apt-mark unhold kubelet kubectl && sudo apt-get install -y kubelet='1.37.3-1.1' kubectl='1.37.3-1.1' && sudo apt-mark hold kubelet kubectl
sudo systemctl daemon-reload && sudo systemctl restart kubelet
kubectl uncordon controlplane
```

### Q2 — custom-columns

```bash
k get deploy -n admin2406 -o=custom-columns="DEPLOYMENT:.metadata.name,CONTAINER_IMAGE:.spec.template.spec.containers[*].image,READY_REPLICAS:.spec.replicas,NAMESPACE:.metadata.namespace" --sort-by .metadata.name > /opt/admin2406_data
```

### Q3 — kubeconfig

```bash
vi CKA/admin.kubeconfig
```

### Q4 — deployment + rolling update

```bash
k create deployment nginx-deploy --image=nginx:1.16 --replicas=1 $do > x.yaml && k apply -f x.yaml
k set image deployments nginx-deploy nginx=nginx:1.17
```

### Q5 — alpha-mysql PVC

```bash
k get pvc -n alpha ; k describe pvc -n alpha ; k describe pv alpha-pv
k edit -n alpha pvc alpha-claim                    # PVC spec immutable → edit fails, copy saved in /tmp
k replace --force -f /tmp/kubectl-edit-3964130998.yaml
k get pvc -n alpha                                 # Bound
```

### Q6 — etcd backup

```bash
etcdctl --endpoints=https://10.244.105.133:2379 \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt --cert=/etc/kubernetes/pki/etcd/server.crt --key=/etc/kubernetes/pki/etcd/server.key \
  snapshot save /opt/etcd-backup.db                # https + 2379 + 3 certs; plain IP or :2380 fails
etcdutl --write-out=table snapshot status /opt/etcd-backup.db
```

### Q7 — pod with read-only secret volume

```bash
k run secret-1401 -n admin1401 --image busybox $do --command -- sleep 4800 > z.yaml   # set the pod name!
vi z.yaml                                          # container name secret-admin, volume secret dotfile-secret, readOnly: true
k replace -f z.yaml --force --grace-period 0
```

---

## Mock exam 1

### Q1 — multi-container pod

- `NODE_NAME` → `fieldRef.fieldPath: spec.nodeName` (not `metadata.name` = pod name)
- Reader container crashed with "file not found": **race condition**, containers start in parallel and `tail -f` ran before the writer created the file
- Fix: `touch /var/log/shared/date.log; tail -f /var/log/shared/date.log` (or `tail -F`)
- Writer uses `>>` (append), volume is `emptyDir: {}`
- Repeated `replace --force` = new pod + empty emptyDir → the race starts over every time; wait 15–20 s before `describe`
- Debug: `k logs <pod> -c <container> --previous`, `Restart Count` in `describe`

### Q3 — VPA CRDs

```bash
k get crd | grep -i VerticalPodAutoscaler > /root/vpa-crds.txt
```

### Q4 — messaging-service

```bash
k create service clusterip messaging-service --tcp=6379:6379 $do > t.yaml   # then fix selector to match the messaging pod
k apply -f t.yaml
```

### Q5/Q7 — hr-web-app + NodePort service

```bash
k create deployment hr-web-app --replicas=2 --image=kodekloud/webapp-color $do > a.yaml && k apply -f a.yaml
k expose deployment hr-web-app --type=NodePort --port=8080 --name=hr-web-app-service $do > z.yaml   # --name! default = deployment name
vi z.yaml                                          # add nodePort: 30082 (not settable with expose)
k replace -f z.yaml --force
```

### Q12 — Helm (partial) → see `cka_cheatsheet_helm.md`

- `helm install`/`upgrade` without `-n kk-ns` → duplicate release in `default`, the real one untouched
- `helm search repo` without `--versions` → only latest shown
- Completion: `source <(helm completion bash)`, not `./script.sh` (subshell)

---

## Admin

- Retake: included by default if bought directly from LF and not marked "single attempt"; "Claim Free Retake" button appears only after a fail. No-show = no retake.
- Plan: Tue system check + killer.sh (training, harder than the real exam) · Wed killer.sh solutions + To review · Thu light review, empty desk · Fri relax, log in ~14:00

## Spotted while writing (not discussed, to validate)

- Q2 lightning: `READY_REPLICAS` should be `.status.readyReplicas`; `.spec.replicas` = desired count (same value here by luck)
- Q4 mock: simpler `k expose pod messaging --name=messaging-service --port=6379` (selector copied from pod labels)
- Q3 mock: `grep` keeps the CREATED AT column; names only: `k get crd -o name | grep -i verticalpodautoscaler` or `awk '{print $1}'`

---

## To review

- [x] Run the system check on the exam Mac
- [ ] killer.sh session 1
- [ ] `spec.nodeName` via `fieldRef`
- [ ] `expose --name=` + `nodePort` by edit
- [ ] `touch` before `tail -f` in a sidecar reader
- [ ] Helm: `-n` on every release command, `search repo --versions`
- [ ] custom-columns: `.status.readyReplicas`