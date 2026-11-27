# Mock exam 3 — 2026-11-27

**Score: 79 % (pass: 74 %)** — lost points on Q10, Q14; partial credit on Q2, Q11 (21 pts lost).

| Q | Weight | Topic | Result | File |
|---|---|---|---|---|
| 1 | 6 | sysctl for kubeadm (persistent) | ✅ | — |
| 2 | 8 | ServiceAccount + ClusterRole/Binding + pod | ⚠️ partial | [`cka_mock_exam3_q2_pvviewer.yaml`](cka_mock_exam3_q2_pvviewer.yaml) |
| 3 | 6 | StorageClass | ✅ | [`cka_mock_exam3_q3_rancher-sc.yaml`](cka_mock_exam3_q3_rancher-sc.yaml) |
| 4 | 8 | ConfigMap → Deployment env | ✅ | — |
| 5 | 8 | PriorityClass on existing pod | ✅ | — |
| 6 | 8 | NetworkPolicy allow ingress | ✅ | [`cka_mock_exam3_q6_ingress-to-nptest.yaml`](cka_mock_exam3_q6_ingress-to-nptest.yaml) |
| 7 | 12 | Taint + toleration | ✅ | [`cka_mock_exam3_q7_prod-redis.yaml`](cka_mock_exam3_q7_prod-redis.yaml) |
| 8 | 6 | PVC not binding | ✅ | [`cka_mock_exam3_q8_app-pvc.yaml`](cka_mock_exam3_q8_app-pvc.yaml) |
| 9 | 8 | Broken kubeconfig | ✅ | — |
| 10 | 10 | Scale not working (controller-manager) | ❌ | — |
| 11 | 6 | HPA on custom metric | ⚠️ partial | [`cka_mock_exam3_q11_api-hpa.yaml`](cka_mock_exam3_q11_api-hpa.yaml) |
| 12 | 6 | HTTPRoute 80/20 split | ✅ | — |
| 13 | 4 | Helm: install new release, uninstall old | ✅ | — |
| 14 | 4 | Pod CIDR from kubeadm-config | ❌ | — |

> Q14 (4 pts, one line) and Q11 were left half-done while Q10 ate time on a wrong lead. **Do the short tasks first**; on troubleshooting, look at `kube-system` within 2 minutes.

---

## Session setup

```bash
export PROMPT_COMMAND='history -a'          # write each command to ~/.bash_history immediately
export HISTSIZE=10000 HISTFILESIZE=10000
export do='--dry-run=client -o=yaml'
```

## Q1 — sysctl (persistent)

```bash
echo br_netfilter | sudo tee /etc/modules-load.d/k8s.conf    # module loaded at boot
sudo modprobe br_netfilter                                   # BEFORE: /proc/sys/net/bridge/ only exists once loaded
cat <<EOF | sudo tee /etc/sysctl.d/k8s.conf
net.ipv4.ip_forward = 1
net.bridge.bridge-nf-call-iptables = 1
EOF
sudo sysctl --system                                         # reads sysctl.d/*
sysctl net.ipv4.ip_forward net.bridge.bridge-nf-call-iptables
```

- I did: `echo 1 > /proc/sys/...` (not persistent) before `modprobe`, then `vi /etc/sysctl.conf` + `sysctl -p`
- `sysctl -p` reads **only** `/etc/sysctl.conf`; `sysctl --system` reads `/etc/sysctl.d/*` too

## Q2 — ServiceAccount + RBAC (⚠️ partial)

ClusterRole and ClusterRoleBinding were missing.

```bash
k create serviceaccount pvviewer
k create clusterrole pvviewer-role --resource=persistentvolumes --verb=list
k create clusterrolebinding pvviewer-role-binding --clusterrole=pvviewer-role --serviceaccount=default:pvviewer   # ns:name
k run pvviewer --image redis $do > t.yaml    # add spec.serviceAccountName: pvviewer
k apply -f t.yaml
k auth can-i list pv --as=system:serviceaccount:default:pvviewer   # yes
```

## Q3 — StorageClass

```bash
vi sc.yaml                                   # provisioner, allowVolumeExpansion, volumeBindingMode
k apply -f sc.yaml
```

## Q4 — ConfigMap → Deployment env

```bash
k create cm app-config -n cm-namespace --from-literal=ENV=production --from-literal=LOG_LEVEL=info
k set env deploy/cm-webapp -n cm-namespace --from=configmap/app-config   # env + valueFrom.configMapKeyRef
k exec -n cm-namespace deploy/cm-webapp -- env | grep -E 'ENV|LOG_LEVEL'  # sh-safe; /bin/bash may not exist
```

- I did: dry-run + vi for the CM, then `k edit` + `replace --force` on the Deployment → unnecessary (deletes/recreates it)
- `exec` without `-n` → pod not found

## Q5 — PriorityClass

```bash
k create priorityclass low-priority --value=50000
k edit pod lp-pod -n low-priority            # add priorityClassName: low-priority, DELETE spec.priority line
k replace --force --grace-period 0 -f /tmp/kubectl-edit-*.yaml
k describe pod lp-pod -n low-priority | grep -i priority
```

- Trap: existing pod has `spec.priority: 0` (set by admission) → replace refused if kept with `priorityClassName`

## Q6 — NetworkPolicy

```bash
k get pod np-test-1 --show-labels            # run=np-test-1 -> podSelector
vi net.yaml
k apply -f net.yaml
```

- Rule without `from` = all sources. My `- from:` (empty) also works (`from: null`) but looks like a mistake

## Q7 — Taint + toleration

```bash
k taint node node01 env_type=production:NoSchedule   # key=value:effect (env_type:production is wrong)
k run dev-redis --image redis:alpine
k run prod-redis --image redis:alpine $do > x.yaml   # add tolerations
k apply -f x.yaml
k get pods -o wide                                   # prod-redis on node01, dev-redis elsewhere
```

## Q8 — PVC not binding

```bash
k describe -n storage-ns pvc app-pvc         # RWX
k describe -n storage-ns pv app-pv           # RWO -> mismatch
k edit -n storage-ns pvc app-pvc             # fails: PVC spec is immutable
k replace --force --grace-period 0 -f /tmp/kubectl-edit-3714779298.yaml
k get pvc -n storage-ns                      # Bound
```

## Q9 — Broken kubeconfig

```bash
vi /root/CKA/super.kubeconfig
k get nodes --kubeconfig /root/CKA/super.kubeconfig   # verify
```

## Q10 — Scale not working (❌)

```bash
k scale deploy nginx-deploy --replicas=3
k get pods -n kube-system                    # kube-controller-manager not running
sed -i 's/kube-contro1ler-manager/kube-controller-manager/g' /etc/kubernetes/manifests/kube-controller-manager.yaml
k get pods -n kube-system | grep controller-manager   # Running after ~20s
k get deploy                                 # 3/3
```

- Wrong lead: deploy logs, then **deleted the ReplicaSet** → nothing recreates it (no controller-manager, no GC either)
- Scale/rollout not acting = controllers down → check `kube-system` first

## Q11 — HPA custom metric (⚠️ partial)

```bash
k explain hpa.spec.metrics.pods --recursive  # short name; "k explain autoscale" doesn't exist
vi /root/api-hpa.yaml                        # type: Pods, AverageValue "1000", min 1 / max 20
k apply -f /root/api-hpa.yaml
k get hpa -n api
```

- I only `cat` the file: never completed nor applied

## Q12 — HTTPRoute 80/20 · Q13 — Helm

Done, commands not in history (other terminal).

## Q14 — Pod CIDR (❌)

```bash
k -n kube-system get cm kubeadm-config -o yaml | awk '/podSubnet:/{print $2}' > /root/pod-cidr.txt
cat /root/pod-cidr.txt                       # 172.17.0.0/16
```

| | Where | Example |
|---|---|---|
| Cluster podSubnet | `kubeadm-config` CM | `/16` |
| Node podCIDR | `k get node <n> -o jsonpath='{.spec.podCIDR}'` | `/24` |

- I only `cat` the file: never written

---

## To review

- [ ] sysctl: `modules-load.d` + `sysctl.d` + `sysctl --system`; modprobe before touching `net.bridge.*`
- [ ] RBAC for SA: `--serviceaccount=ns:name`, verify with `auth can-i --as=system:serviceaccount:ns:name`
- [ ] `k set env deploy/x --from=configmap/y`
- [ ] PriorityClass on pod: remove `spec.priority` before replace
- [ ] Taint syntax `key=value:effect`
- [ ] PVC spec immutable → `replace --force`
- [ ] Scale does nothing → `k get pods -n kube-system` first; never delete the RS
- [ ] HPA `type: Pods` + `AverageValue`; always `apply` the provided file
- [ ] Cluster podSubnet (kubeadm-config) vs node podCIDR
- [ ] Short tasks first; never leave a one-liner undone
