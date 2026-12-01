# Day log — Tue 2026-12-01 (D-3)

## Results

| Exam | Score | Rating | Points lost |
|---|---|---|---|
| killer.sh CKA-A | **41 / 74 subtasks (55 %)** | Medium | 5 questions at 0 (gave up / no time), 4 partial (rigor) |

Free points with no new knowledge (Q1, Q2, Q7, Q11, Q12): **+8 → 49/74 = 66 %**.

---

## ServiceAccount token (morning revision)

### Flow

```bash
k create sa dashboard-sa
k create role pod-reader --verb=get,list,watch --resource=pods      # Role = verbs + resources
k create rolebinding pod-reader-rb --role=pod-reader \
  --serviceaccount=default:dashboard-sa                             # subjects live in the binding · ns:name
k auth can-i list pods --as=system:serviceaccount:default:dashboard-sa
k set serviceaccount deploy/web dashboard-sa                        # triggers a rollout
```

- In the pod: only `serviceAccountName: dashboard-sa`. `serviceAccount` = deprecated alias, the API fills both (seen together in `k edit`).
- Pod SA can't be changed on a running pod → recreate.
- `k create token <sa>` = token for use **outside** a pod (dashboard login, `curl -H "Authorization: Bearer ..."`). Not related to the pod mount.

### Auto-mounted token (`kube-api-access-xxxxx`)

- Injected by the ServiceAccount admission controller — never written by hand.
- Since 1.24: no Secret, not in etcd. The **kubelet** requests it (TokenRequest API) and writes it to a tmpfs, refreshed at ~80 % of its lifetime.
- In the container: `/var/run/secrets/kubernetes.io/serviceaccount/{token,ca.crt,namespace}`.
- One SA per pod → one token, **per pod** (bound to pod name + UID), invalid once the pod is deleted.

```bash
k exec <pod> -- cat /var/run/secrets/kubernetes.io/serviceaccount/token | cut -d. -f2 | base64 -d   # sub, kubernetes.io.pod, exp, aud
```

### LAB — disable automount + manual projected token

```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: dashboard-sa
automountServiceAccountToken: false     # ROOT of the SA (no spec)
---
# Deployment spec.template.spec
serviceAccountName: dashboard-sa
containers:
- name: web-dashboard
  volumeMounts:
  - name: token
    mountPath: /var/run/secrets/kubernetes.io/serviceaccount   # the DIRECTORY, not .../token
    readOnly: true
volumes:
- name: token
  projected:
    sources:
    - serviceAccountToken:              # path INDENTED under it
        path: token                     # file name inside mountPath
        expirationSeconds: 3600         # min 600
    # if the app uses in-cluster config, add ca.crt:
    # - configMap: {name: kube-root-ca.crt, items: [{key: ca.crt, path: ca.crt}]}
```

```bash
k patch sa dashboard-sa -p '{"automountServiceAccountToken": false}'
k rollout restart deploy web-dashboard           # automount is read at pod CREATION only
k get pod <pod> -o jsonpath='{.spec.volumes[*].name}'   # only "token"
```

| Mistake | Fix |
|---|---|
| `mountPath: .../serviceaccount/token` → file lands at `.../token/token` | `mountPath` = directory · `path` = file inside |
| `path:` at the same level as `serviceAccountToken:` | indent under it · `k apply --dry-run=server -f` |
| `automountServiceAccountToken` at Deployment root → `unknown field` | on the SA root (or `spec.template.spec` for the pod) |
| `k explain deploy...automountServiceAccountToken` | explain the resource the question names: `k explain sa.automountServiceAccountToken` |
| SA patched, check still fails | existing pods unchanged → `rollout restart` |

- Volume types: `hostPath`/`nfs` = **where** the content is; `configMap`/`secret`/`downwardAPI`/`projected` = **what** to generate → `path` is relative to the generated dir (projected merges several sources into one dir; one volume can be mounted at different paths per container).
- `subPath` mounts a single file but is **never updated** (no token / ConfigMap refresh).
- Automount on SA = all pods using it · on pod = this pod only, and **overrides** the SA. Grader checks the object named in the question.

---

## Helm (lab)

```bash
helm search repo nginx --versions | grep 1.27     # read CHART VERSION, not APP VERSION
helm upgrade dazzling-web bitnami/nginx --version 19.1.1 -n <ns>   # no pull needed; --version = chart version
helm history dazzling-web -n <ns>
helm rollback dazzling-web [rev] -n <ns>          # no rev = previous · creates a NEW revision
helm show chart bitnami/nginx --version <v>       # test a version exists without installing
```

- `helm search repo bitnami/nginx` → `No results found` while `helm search repo nginx` lists it (Helm 3.22.1, KodeKloud mirror). Workaround: `helm search repo nginx | grep '^bitnami/'`.
- `FetchReference ... us-central1-docker.pkg.dev/kk-lab-prod/... not found`: version in the index but missing from the lab mirror → lab issue, not mine.
- Bash completion re-inserted `rollback` after `helm rollback <tab>` → type the release name.

---

## killer.sh CKA-A

| Q | Topic | Score | Cause |
|---|---|---|---|
| 1 | Contexts / cert extraction | 2/3 | `name:` prefix in contexts file; cert of `account-0028` instead of `0027` → read the question |
| 2 | Helm + ClusterIssuer | 4/5 | file never **applied**; `crlDistributionPoints` must be under `selfSigned` |
| 3 | StatefulSet scale | 1/1 | |
| 4 | Pod names in file | 1/1 | |
| 5 | Kustomize (base/overlays, HPA) | 0/6 | gave up |
| 6 | PV + PVC + Deployment | 6/6 | |
| 7 | `node.sh` / `pod.sh` | 0/2 | skipped, no time to come back |
| 8 | Add node (join) | 0/4 | didn't find how to join |
| 9 | Pod calling the API (secrets) | 2/2 | |
| 10 | SA + Role + RoleBinding | 6/6 | |
| 11 | DaemonSet on all nodes | 3/4 | toleration didn't match the control-plane taint; moved on |
| 12 | Deployment spread / anti-affinity | 8/11 | wrong `topologySpreadConstraints`, no anti-affinity → pods Pending, not checked |
| 13 | HTTPRoute (paths + User-Agent header) | 0/5 | gave up, too complex in the time |
| 14 | kubeadm certs expiration / renew | 2/2 | |
| 15 | NetworkPolicy egress per port | 0/7 | gave up |
| 16 | CoreDNS custom domain | 0/3 | gave up |
| 17 | Pod + container logs/info | 6/6 | |

**Recurring:** file written but not applied (mock 3 Q11 + Q14, killer Q2) · no final check (Q12 Pending).

### Q8 — join a node

```bash
kubeadm token create --print-join-command        # on the controlplane
# on the new node: kubelet/kubeadm at the controlplane version first, then paste the join command
systemctl restart kubelet
```

### Q15 — egress per target and port

```yaml
egress:
- to:
  - podSelector: {matchLabels: {app: db1}}
  ports:
  - port: 1111
- to:
  - podSelector: {matchLabels: {app: db2}}
  ports:
  - port: 2222
# vault not listed → blocked. db1 + db2 in the same "to" with both ports → each reachable on both ports = wrong
```

### Q11 — copy the real taint

```bash
k describe node <controlplane> | grep -i taint
```

---

## Environment (remote desktop)

| Where | Copy | Paste |
|---|---|---|
| Terminal | Ctrl+Shift+C | Ctrl+Shift+V |
| Firefox / editor | Ctrl+C | Ctrl+V |
| Anywhere | select | middle click |

- Ctrl+F (not Cmd+F) to search a page in the remote Firefox. Cmd shortcuts are caught by macOS.
- Lag: Chrome private window, no extensions, wired connection, full screen.
- `export` doesn't follow `ssh`. Define once on the base host:

```bash
s() { ssh -t "$1" 'export do="--dry-run=client -o yaml" now="--force --grace-period 0"; echo "set et ts=2 sw=2" >> ~/.vimrc; exec bash'; }
s <host>                                          # instead of ssh <host> · lost after sudo -i
```

- killer.sh: 36 h window, solutions after the countdown, Restart = whole environment reset (all answers lost). CKA-A and CKA-B = 17 different questions each.
- Allowed docs: kubernetes.io/docs, kubernetes.io/blog, helm.sh/docs, gateway-api.sigs.k8s.io. Search bar OK, no external results.

---

## Plan

- **Wed:** restart session A → Q15, Q13, Q16, Q5, Q8, then Q11/Q12 fast. Session expires Thu ~01:00.
- **Thu morning:** killer.sh CKA-B, exam conditions. Afternoon: solutions of missed questions only. Evening: stop, desk + ID + PSI check.
- **Fri:** `cka_exam_day_refresher.md`, exam 14:30.

---

## To review

- [ ] Q15 NetworkPolicy egress per port, from the solution then cold
- [ ] Q13 HTTPRoute with `matches.headers` (User-Agent) + fallback rule
- [ ] Q16 CoreDNS: backup + custom domain in the Corefile
- [ ] Q5 Kustomize: remove resource, add HPA in base, patch in prod, `k apply -k`
- [ ] Q8 `kubeadm token create --print-join-command` + join
- [ ] Q11/Q12 redo fast: taint copied, pods Running on different nodes
- [ ] Test the copy/paste shortcuts and the `s()` function in the remote desktop
- [ ] 5-minute rule: flag and move on