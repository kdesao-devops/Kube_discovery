# CKA — Exam-day refresher (v1, to update after killer.sh B)

Read Friday before logging in. 10 minutes max.

**Fri 2026-12-04, 14:30 · 120 min · ~16 questions · pass 66 %.**
Allowed: kubernetes.io/docs · kubernetes.io/blog · helm.sh/docs · gateway-api.sigs.k8s.io (search bar OK, no external results).

---

## 1. First 60 seconds

```bash
export do="--dry-run=client -o yaml" now="--force --grace-period 0"
echo "set et ts=2 sw=2" >> ~/.vimrc
s() { ssh -t "$1" 'export do="--dry-run=client -o yaml" now="--force --grace-period 0"; echo "set et ts=2 sw=2" >> ~/.vimrc; exec bash'; }
```

| Where | Copy | Paste |
|---|---|---|
| Terminal | Ctrl+Shift+C | Ctrl+Shift+V |
| Firefox | Ctrl+C / Ctrl+F | Ctrl+V |
| Anywhere | select | middle click |

---

## 2. Every question

1. **Copy-paste the `ssh` / context command** from the question. `exit` at the end.
2. **`-n <ns>`** everywhere. Copy names from the question, don't type them.
3. **Read the deliverable**: exact file path, exact output format (names only? which user?).
4. Generate (`$do`) → edit → **`apply`**. A file not applied = 0.
5. **Verify**: `k get`, Running/Ready, `auth can-i`, `exec ... curl`, `cat` the output file.
6. Existing pods don't pick up SA / ConfigMap-env / automount changes → `rollout restart`.

## 3. Time

- **5 minutes without progress → flag, next.** Come back at the end.
- Short / low-effort tasks first. Never leave a one-liner undone.
- Troubleshooting: look at `k get pods -n kube-system` within 2 minutes.

---

## 4. Generate, don't write

`k create`: deploy · job · cronjob · cm · secret · sa · token · ns · role · rolebinding · clusterrole · clusterrolebinding · ingress · quota · pdb · priorityclass
Dedicated verbs: `k run` (pod) · `k expose` (svc) · `k autoscale` (hpa) · `k set image|env|resources|serviceaccount` · `k scale` · `k rollout`
YAML only: DaemonSet / StatefulSet (from a deploy dry-run) · PV / PVC / SC · NetworkPolicy · Gateway / HTTPRoute · VPA · LimitRange · CSR

Unsure of a field → `k explain <res>.spec.xxx` **on the resource the question names**.

---

## 5. Traps already hit

| Trap | Right way |
|---|---|
| `k edit` refused (pod / PVC spec) | `k replace --force -f /tmp/kubectl-edit-xxx.yaml` |
| Taint syntax | `key=value:Effect` · toleration = copy the real taint (`describe node \| grep -i taint`) |
| Env var with node name | `fieldRef.fieldPath: spec.nodeName` |
| `mountPath` = file path | `mountPath` = directory · `path` (projected/cm/secret) = file inside |
| `automountServiceAccountToken` | SA **root** (no spec) · pod: `spec.template.spec`, overrides SA |
| RoleBinding to SA | `--serviceaccount=ns:name` · check `--as=system:serviceaccount:ns:name` |
| NetworkPolicy `ports` | same level as `to`/`from` · one `- to` + `ports` per target · egress: allow DNS 53 UDP+TCP |
| NetworkPolicy selectors | same `-` = AND · separate `-` = OR |
| HPA / VPA | HPA `autoscaling/v2` + `scaleTargetRef` · VPA `targetRef` |
| Helm | `-n` on every command · `--version` = CHART version · `search repo x --versions` |
| Kustomize | `k apply -k <dir>/` · `kustomize build` / `k kustomize` to check |
| Scale does nothing | controller-manager down → fix manifest in `/etc/kubernetes/manifests/`, never delete the RS |
| sysctl persistent | `/etc/sysctl.d/*.conf` + `sysctl --system` (not `-p`) · modprobe first |
| custom-columns ready | `.status.readyReplicas` (not `.spec.replicas`) |
| `expose` | `--name=` · `nodePort` only by edit |

---

## 6. Snippets

```yaml
# NetworkPolicy egress: db1 only on 1111, db2 only on 2222, nothing else
spec:
  podSelector: {matchLabels: {app: backend}}
  policyTypes: [Egress]
  egress:
  - to: [{podSelector: {matchLabels: {app: db1}}}]
    ports: [{port: 1111}]
  - to: [{podSelector: {matchLabels: {app: db2}}}]
    ports: [{port: 2222}]
```

```yaml
# Projected SA token
volumes:
- name: token
  projected:
    sources:
    - serviceAccountToken:
        path: token
        expirationSeconds: 3600
```

```bash
# Join a node
kubeadm token create --print-join-command                    # controlplane → paste on the node
# Upgrade: repo per minor (sed v1.x) → kubeadm pkg → upgrade plan/apply → drain → kubelet+kubectl → daemon-reload + restart → uncordon
# Worker: kubeadm pkg → kubeadm upgrade node → kubelet → restart → uncordon (from controlplane)

# etcd backup (flags from /etc/kubernetes/manifests/etcd.yaml)
ETCDCTL_API=3 etcdctl --endpoints=https://127.0.0.1:2379 --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/server.crt --key=/etc/kubernetes/pki/etcd/server.key snapshot save <file>

# API down → node eyes
crictl ps -a --name kube-apiserver ; crictl logs <id> ; journalctl -u kubelet -f
```

---

## To review

- [ ] Update with killer.sh A corrections (Q13 HTTPRoute, Q16 CoreDNS, Q5 Kustomize)
- [ ] Update with killer.sh B mistakes