# killer.sh CKA-A — session review

| Session | Score | Note |
|---|---|---|
| 1 (2026-12-01) | 41 / 74 | ran out of time, several questions at 0 |
| 2 (2026-12-02, env reset) | **72 / 74** | finished with 15 min left |

Pass mark on the real exam: 66 %. killer.sh is deliberately longer/harder than the real exam.

---

## Errors & fixes per question

| Q | Topic | What went wrong | Fix |
|---|---|---|---|
| 1 | kubeconfig | `contexts` file had `name:` prefixes; `cert` = wrong user, then **private key** instead of cert | `config get-contexts -o name`; jsonpath filter on exact user name + `--raw` + `base64 -d` |
| 2 | cert-manager | `crlDistributionPoints` at spec level; file never applied | nest under `selfSigned`; `k apply -f` |
| 5 | Kustomize | — (0/6, no idea) | see below |
| 7 | `k top` scripts | wrote the **output** into the files, `k top node` in `pod.sh`, used alias `k` | `echo 'kubectl ...' > file` |
| 8 | join node | didn't know how to get the join command | `kubeadm token create --print-join-command` |
| 11 | DaemonSet | only 2/3 instances, toleration didn't match | check the real taint, copy key/effect exactly |
| 12 | spread | `topologyKey: zone` (label doesn't exist) → 3 Pending; selector on `kubernetes.io/os`; then rollout stuck with 4 pods | `kubernetes.io/hostname`, selector = pod labels; `k replace --force` |
| 13 | Gateway API | `parentRefs` = route name instead of Gateway; wrong backend; `headers` written as object | see below |
| 14 | certs | session 2: `renew all` instead of `apiserver` | `kubeadm certs renew apiserver` — read the exact word |
| 15 | NetworkPolicy | selected `vault`/`db2`, Ingress instead of Egress | see below |
| 16 | CoreDNS | didn't know where the config lives; backup with `describe`; typo `custom.domain`; session 2: backup missing | see below |

---

## Q1 — kubeconfig extraction

```bash
KC=/course/1/kubeconfig
k --kubeconfig $KC config get-contexts -o name > /course/1/contexts      # names only
k --kubeconfig $KC config current-context > /course/1/current-context
k --kubeconfig $KC config view --raw \
  -o jsonpath='{.users[?(@.name=="account-0027@internal")].user.client-certificate-data}' \
  | base64 -d > /course/1/cert                                           # --raw: otherwise DATA+OMITTED

head -1 /course/1/cert                         # -----BEGIN CERTIFICATE-----
openssl x509 -in /course/1/cert -noout -subject  # CN = account-0027
```

| base64 starts with | decoded |
|---|---|
| `LS0tLS1CRUdJTiBDRVJUSUZJQ0FURS0t` | `BEGIN CERTIFICATE` ✅ |
| `LS0tLS1CRUdJTiBSU0EgUFJJVkFURSBLRVkt` | `BEGIN RSA PRIVATE KEY` ❌ |

## Q2 — ClusterIssuer

```yaml
spec:
  selfSigned:
    crlDistributionPoints: ["http://example.com/crl"]   # under selfSigned, not spec
```

Editing the file isn't enough → `k apply -f`, `k get clusterissuer course-issuer` (cluster-scoped, no `-n`).

## Q5 — Kustomize (remove ConfigMap, add HPA, override in prod)

Order: remove from code → build OK → apply → delete from cluster (otherwise `apply` recreates it).

```bash
# HPA skeleton (needs the type + a namespace where the deploy exists, even in dry-run)
k -n api-gateway-staging autoscale deploy api-gateway --min 2 --max 4 --cpu=50% --dry-run=client -o yaml
# --cpu=50  without % = 50 cores on recent kubectl ; older versions: --cpu-percent=50
# in base: remove namespace, creationTimestamp, status
```

Prod patch (strategic merge = identify with apiVersion + kind + name, only changed fields):

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: api-gateway
spec:
  maxReplicas: 6            # integer, no quotes
```

```bash
k kustomize /course/5/api-gateway/base                                       # all 3 must build
k kustomize /course/5/api-gateway/prod | grep -A12 HorizontalPodAutoscaler   # maxReplicas: 6
k kustomize /course/5/api-gateway/staging | k apply -f -
k kustomize /course/5/api-gateway/prod    | k apply -f -
k -n api-gateway-staging delete cm horizontal-scaling-config               # apply never deletes
k -n api-gateway-prod    delete cm horizontal-scaling-config
```

- Overlay patches that target the removed ConfigMap → build error → remove them too.

## Q7 — command in a file

```bash
echo 'kubectl top node' > /course/7/node.sh
echo 'kubectl top pod --containers=true' > /course/7/pod.sh   # pods AND containers
cat /course/7/*.sh ; sh /course/7/pod.sh
```

- The file contains the **command**, not its output.
- No alias `k` in scripts (only exists in the interactive shell).

## Q8 — join a node

```bash
sudo kubeadm token create --print-join-command   # on the control plane
sudo kubeadm join ...                            # on the node (no sudo → IsPrivilegedUser)

k get nodes -o wide                              # Ready, VERSION = kubelet version
k -n kube-system get pod -l k8s-app=kube-proxy -o wide   # kube-proxy Running on the new node
# on the node: kubelet --version ; systemctl is-active kubelet ; systemctl is-enabled kubelet
```

## Q11 / taints & tolerations

- Fix the **toleration** in the DS (`spec.template.spec`), never remove the taint.
- A toleration only **allows**, it never attracts → to force a node: `nodeSelector` / `nodeAffinity`.

```bash
k get node <cp> -o jsonpath='{.spec.taints}{"\n"}'
```

CLI format `key[=value]:effect`:

| Char | Role |
|---|---|
| `/` | part of the **key** (`prefix/name`, like labels) |
| `=` | key / value separator (value optional; no `/` allowed in a value) |
| `:` | effect separator |
| trailing `-` | removes the taint |

```bash
k taint node node01 env=prod:NoSchedule     # add
k taint node node01 env=prod:NoSchedule-    # remove
```

```yaml
tolerations:
- key: env
  operator: Equal        # key + value must match ("Equal", no s)
  value: prod
  effect: NoSchedule
- key: node-role.kubernetes.io/control-plane
  operator: Exists       # no value allowed with Exists
                         # no effect → tolerates all effects of this key
- operator: Exists       # no key → tolerates every taint (handy for DaemonSets)
```

| Effect (on the taint, mandatory) | Pods without toleration |
|---|---|
| `NoSchedule` | not scheduled, running ones stay |
| `PreferNoSchedule` | avoided if possible |
| `NoExecute` | not scheduled **and** evicted |

## Q12 — one pod per node (labels vs selectors)

A label = a sticky note; a selector = a search. Objects of a Deployment only find each other by label search.

| Field | Selects |
|---|---|
| `metadata.labels` (top) | nothing — labels of the Deployment itself (but required by Q12) |
| `spec.selector.matchLabels` | the owned pods; must be included in template labels; **immutable** |
| `template.metadata.labels` | pod labels — what everything else targets |
| `nodeSelector` | nodes |
| `labelSelector` (spread / affinity) | pods to count / avoid → the pod's **own** labels (its siblings) |
| `topologyKey` | a **node** label defining the domains (`kubernetes.io/hostname` = 1 domain per node) |

```yaml
spec:
  template:
    spec:                                 # spec.template.spec, not the Deployment spec
      affinity:                           # option 1
        podAntiAffinity:
          requiredDuringSchedulingIgnoredDuringExecution:
          - labelSelector:
              matchLabels:
                id: very-important
            topologyKey: kubernetes.io/hostname
      topologySpreadConstraints:          # option 2 — ONE of the two is enough
      - maxSkew: 1
        topologyKey: kubernetes.io/hostname   # not "zone" (real one: topology.kubernetes.io/zone)
        whenUnsatisfiable: DoNotSchedule
        labelSelector:
          matchLabels:
            id: very-important
```

- `topologyKey` label missing on nodes + `DoNotSchedule` → nodes rejected (`missing required label`) → all Pending.
- Anti-affinity = at most 1 matching pod per node. Spread = max difference `maxSkew`; here the 3rd pod stays Pending because the tainted control plane is still **counted** (0 pods) (`nodeTaintsPolicy: Ignore` by default).
- Rollout stuck: 3 replicas × 25 % maxUnavailable = 0 → old pod never removed (`4 total`) → grader fails. Fix: `k replace --force -f x.yaml` (= delete + create).
- The grader checks the cluster, not the YAML.

```bash
k get nodes --show-labels                       # check the label before writing a topologyKey
k -n project-tiger describe pod <pending>       # Events: exact reason
k -n project-tiger get deploy deploy-important  # 2/3
k -n project-tiger get pods -o wide             # 2 Running on 2 nodes + 1 Pending
```

## Q13 — Ingress → HTTPRoute

| AWS | Ingress | Gateway API |
|---|---|---|
| LB type | `ingressClassName` | **GatewayClass** |
| ALB + listener (infra team) | — | **Gateway** (already exists, don't touch) |
| listener rules (app team) | `rules` | **HTTPRoute** |
| target group | `backend.service` | `backendRefs` (Service) |

| Ingress field | HTTPRoute field |
|---|---|
| (existing Gateway: `k -n project-r500 get gateway`) | `spec.parentRefs[].name` |
| `host` | `spec.hostnames` |
| `path` + `pathType: Prefix` | `rules[].matches[].path` (`type: PathPrefix`) |
| `service.name` + `port.number` | `rules[].backendRefs[]` (`name`, `port`) |

```yaml
spec:
  parentRefs:
  - name: main                       # the Gateway, not the route
  hostnames:
  - r500.gateway
  rules:
  - matches:
    - path: {type: PathPrefix, value: /desktop}
    backendRefs:
    - {name: web-desktop, port: 80}
  - matches:
    - path: {type: PathPrefix, value: /mobile}
    backendRefs:
    - {name: web-mobile, port: 80}
  - matches:
    - path: {type: PathPrefix, value: /auto}
      headers:                       # LIST, same item as path → AND
      - name: User-Agent             # type defaults to Exact
        value: mobile
    backendRefs:
    - {name: web-mobile, port: 80}
  - matches:
    - path: {type: PathPrefix, value: /auto}
    backendRefs:
    - {name: web-desktop, port: 80}
```

- One Ingress path = one rule. The most specific match wins, not the order.
- `unknown field` → `k explain httproute.spec.rules.matches.headers` (`<[]Object>` = list).
- 404 on every path = route not attached / not applied → `k -n project-r500 describe httproute` (`Accepted`, `ResolvedRefs`).

```bash
curl r500.gateway:30080/desktop
curl r500.gateway:30080/auto -H "User-Agent: mobile"
```

## Q15 — NetworkPolicy (egress)

The `podSelector` is the **subject** of the sentence. "X connects to" → `Egress`/`to`; "X receives from" → `Ingress`/`from`.

```yaml
spec:
  podSelector:
    matchLabels:
      app: backend
  policyTypes:
  - Egress
  egress:
  - to:                              # one rule per destination,
    - podSelector: {matchLabels: {app: db1}}
    ports:
    - {protocol: TCP, port: 1111}    # otherwise db1 also reachable on 2222
  - to:
    - podSelector: {matchLabels: {app: db2}}
    ports:
    - {protocol: TCP, port: 2222}
                                     # vault: nothing to write, blocked by default
```

| You write | Effect on selected pods |
|---|---|
| `Egress` in `policyTypes`, no/empty `egress` | all outbound blocked, DNS included |
| `Egress` not in `policyTypes`, no `egress` | outbound free |
| `egress: [{}]` | everything allowed |
| `egress: []` | nothing allowed |
| `policyTypes` omitted | `Ingress` always; `Egress` only if an `egress` section exists |

- Restricting egress with Service names → allow port 53 UDP + TCP.

```bash
k -n project-snake exec <backend-pod> -- curl -m 2 <IP_db1>:1111    # works
k -n project-snake exec <backend-pod> -- curl -m 2 <IP_vault>:3333  # timeout
```

## Q16 — CoreDNS custom domain

```bash
k -n kube-system get cm coredns -o yaml > /course/16/coredns_backup.yaml   # get -o yaml, never describe
k -n kube-system edit cm coredns
```

```
kubernetes custom-domain cluster.local in-addr.arpa ip6.arpa {   # add the domain, keep cluster.local
```

```bash
k -n kube-system rollout restart deploy coredns       # "reload" plugin works but takes 1-2 min
k run tmp --image=busybox:1 --rm -it --restart=Never -- nslookup kubernetes.default.svc.custom-domain
k run tmp --image=busybox:1 --rm -it --restart=Never -- nslookup kubernetes.default.svc.cluster.local
k replace -f /course/16/coredns_backup.yaml           # restore if broken
```

- `custom-domain` ≠ `custom.domain`.

### Where does each component live?

`/etc/kubernetes/manifests` only holds the 4 control plane static pods.

| Component | Runs as | Config |
|---|---|---|
| apiserver, CM, scheduler, etcd | static pods | `/etc/kubernetes/manifests/*.yaml` |
| kubelet | systemd service | `/var/lib/kubelet/config.yaml`, `/etc/kubernetes/kubelet.conf` |
| CoreDNS | Deployment `kube-system` | ConfigMap `coredns` |
| kube-proxy | DaemonSet `kube-system` | ConfigMap `kube-proxy` |
| CNI | DaemonSet | `/etc/cni/net.d/` |
| kubeadm | — | ConfigMap `kubeadm-config` |

```bash
k get pods -A | grep -i dns                                        # where does it run?
k -n kube-system get deploy coredns -o yaml | grep -A5 volumes     # which ConfigMap is mounted?
```

Not in `k get pods -A` → systemd → `systemctl` / `journalctl -u`. Also click the doc links at the top of the question.

---

## Exam environment

- Click highlighted text in the question (`ssh ...`, names, paths) to copy it, paste in the VM: `Ctrl+Shift+V` in the terminal, `Ctrl+V` elsewhere. Nothing can come from your own PC.
- Name files per question (`q13.yaml`), not `x.yaml` / `t.yaml` → session 1: `replace -f x.yaml` re-applied the Q6 PV instead of the route.
- `>` is run by the **first shell that sees it unquoted**:

```bash
k exec mypod -- cat /etc/hostname > /course/9/out.txt   # file written where kubectl runs
k exec mypod -- sh -c 'cat /etc/hostname > /tmp/out'    # file written in the container
k cp mypod:/tmp/out /course/9/out.txt                   # copy a file out of a container
ssh node1 'sudo crictl ps' > /course/x/out.txt          # remote command, local file
```

- Run `k exec` from the question host, not from a worker (file would land on the worker; kubectl often not configured there).

## Time strategy

- First pass: everything under ~5 min, flag the rest.
- Stuck on a field → `k explain`, then skip.
- End of each question: verify the **result** (`get`, `curl`, `cat`), not the YAML.

---

## To review

- [x] Redo Q12 cold: anti-affinity only, then spread only, and explain why the 3rd pod is Pending in each case
- [x] Write a toleration and a taint with a value from memory (`key=value:effect`)
- [x] Redo Q13 without notes (`headers` as a list)
- [x] Redo Q15 from the sentence: subject → podSelector, verb → direction
- [ ] Redo Q16: find the CoreDNS config by walking pod → deploy → volumes → ConfigMap
- [x] Redo Q5: Kustomize patch on an HPA + manual ConfigMap deletion
- [ ] Q14: `kubeadm certs check-expiration` / `kubeadm certs renew apiserver`
- [ ] Q1: jsonpath user filter + `openssl x509 -noout -subject`