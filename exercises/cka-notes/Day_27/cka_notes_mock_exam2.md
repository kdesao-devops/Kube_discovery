# Mock exam 2 — 2026-11-26

**Score: 75 % (pass: 74 %)** — lost points on Q5, Q9; partial credit on Q8, Q11.

| Q | Weight | Topic | Result | File |
|---|---|---|---|---|
| 1 | 6 | Default StorageClass | ✅ | [`cka_mock_exam2_q1_local-sc.yaml`](cka_mock_exam2_q1_local-sc.yaml) |
| 2 | 10 | Deployment + sidecar, shared emptyDir | ✅ | [`cka_mock_exam2_q2_logging-deployment.yaml`](cka_mock_exam2_q2_logging-deployment.yaml) |
| 3 | 10 | Ingress (nginx class, host) | ✅ | [`cka_mock_exam2_q3_webapp-ingress.yaml`](cka_mock_exam2_q3_webapp-ingress.yaml) |
| 4 | 8 | Deployment rolling update | ✅ | [`cka_mock_exam2_q4_nginx-deploy.yaml`](cka_mock_exam2_q4_nginx-deploy.yaml) |
| 5 | 10 | CSR + Role/RoleBinding | ❌ | [`cka_mock_exam2_q5_john-developer-csr.yaml`](cka_mock_exam2_q5_john-developer-csr.yaml) |
| 6 | 10 | Pod + Service, nslookup | ✅ | [`cka_mock_exam2_q6_nginx-resolver.yaml`](cka_mock_exam2_q6_nginx-resolver.yaml) |
| 7 | 10 | Static pod on node01 | ✅ | [`cka_mock_exam2_q7_nginx-critical.yaml`](cka_mock_exam2_q7_nginx-critical.yaml) |
| 8 | 10 | HPA on memory | ⚠️ partial | [`cka_mock_exam2_q8_backend-hpa.yaml`](cka_mock_exam2_q8_backend-hpa.yaml) |
| 9 | 10 | Gateway HTTPS listener | ❌ | [`cka_mock_exam2_q9_web-gateway.yaml`](cka_mock_exam2_q9_web-gateway.yaml) |
| 10 | 10 | Helm: find + uninstall release | ✅ | — |
| 11 | 6 | NetworkPolicy (pick the right file) | ⚠️ partial | — |

> Q5 + Q9 = 20 pts left untouched. Do the "known" tasks fast to keep time for them.

---

## Session setup

```bash
export PROMPT_COMMAND='history -a'          # write each command to ~/.bash_history immediately
export HISTSIZE=10000 HISTFILESIZE=10000
export do='--dry-run=client -o=yaml'        # k create ... $do > x.yaml
```

## Q1 — Default StorageClass

```bash
vi sc.yaml                                   # annotation storageclass.kubernetes.io/is-default-class: "true"
k apply -f sc.yaml
k get sc                                     # local-sc (default)
```

## Q2 — Deployment + sidecar

```bash
k create deploy logging-deployment -n logging-ns --image=busybox $do > deploy.yaml   # then add 2nd container + emptyDir
k apply -f deploy.yaml
k logs -n logging-ns deploy/logging-deployment -c log-agent       # without -c: first container only
k exec -n logging-ns deploy/logging-deployment -c app-container -- tail /var/log/app/app.log
```

## Q3 — Ingress

```bash
vi in.yaml
k apply -f in.yaml
curl -s http://kodekloud-ingress.app/
```

## Q4 — Rolling update

Task says **use** `kubectl apply` to create *and* update.

```bash
k create deploy nginx-deploy --image nginx:1.16 $do > deploy2.yaml
k apply -f deploy2.yaml
# edit image -> nginx:1.17, then:
k apply -f deploy2.yaml                      # I used: k set image deploy nginx-deploy nginx=nginx:1.17
k rollout status deploy nginx-deploy
k rollout history deploy nginx-deploy
```

## Q5 — CSR + RBAC (❌, not done)

```bash
cat <<EOF | k apply -f -                     # heredoc: inline the base64 request
apiVersion: certificates.k8s.io/v1
kind: CertificateSigningRequest
metadata:
  name: john-developer
spec:
  signerName: kubernetes.io/kube-apiserver-client
  request: $(base64 -w0 /root/CKA/john.csr)
  usages: [digital signature, key encipherment, client auth]
EOF
k certificate approve john-developer
k get csr john-developer                     # Approved,Issued
k create role developer --resource=pods --verb=create,list,get,update,delete -n development
k create rolebinding developer-role-binding --role=developer --user=john -n development
k auth can-i delete pods --as=john -n development   # yes
k auth can-i list pods --as=john -n default         # no
```

- `-w0`: no line breaks in the base64
- CSR name ≠ user name: RBAC uses the cert CN (`john`)

## Q6 — Pod + Service + nslookup

```bash
k run nginx-resolver --image nginx --port 80 --expose $do > x.yaml   # Service + Pod; rename Service -> nginx-resolver-service
k apply -f x.yaml
k get pods -o wide                                                    # pod IP
k run test --image=busybox:1.28 --rm -it --restart=Never -- nslookup nginx-resolver-service > /root/CKA/nginx.svc
k run test --image=busybox:1.28 --rm -it --restart=Never -- nslookup <pod-ip> > /root/CKA/nginx.pod
```

> I lost time with `k run ... -- sh -c` / `kubectl debug`, then copied the output with `vi`. `--rm -it --restart=Never -- <cmd> > file` does it in one line.

## Q7 — Static pod

```bash
k run nginx-critical --image nginx --restart=Always $do > nginx-critical.yaml   # name nginx-critical, NOT nginx-critical-node01
ssh node01
grep staticPodPath /var/lib/kubelet/config.yaml                                 # /etc/kubernetes/manifests
# copy the YAML into /etc/kubernetes/manifests/nginx-critical.yaml, exit
k get pods                                                                      # nginx-critical-node01 (mirror pod)
```

## Q8 — HPA memory (⚠️ partial)

- Provided `/root/webapp-hpa.yaml` = trap: wrong name (`webapp-hpa`), wrong target (`kkapp-deploy`), no metrics
- `k autoscale` only has `--cpu-percent` → memory needs YAML (`autoscaling/v2`)
- My history: describes/edits of HPAs `backend-deployment` and `webapp-hpa` in `backend` → check with `k get hpa -n backend` that only `backend-hpa` is left

```bash
vi /root/webapp-hpa.yaml
k apply -f /root/webapp-hpa.yaml
k get hpa -n backend                         # backend-hpa  <unknown>/65%  3  15 (no metrics-server: expected)
```

## Q9 — Gateway HTTPS (❌, not done)

```bash
k get gateway web-gateway -n cka5673 -o yaml   # only http/80
k edit gateway web-gateway -n cka5673          # add https/443 listener, hostname, tls.certificateRefs
k get gateway web-gateway -n cka5673           # PROGRAMMED True
```

## Q10 — Helm: vulnerable image

```bash
helm list -A                                 # NAME = release, CHART = chart-version
kubectl get pods -A -o jsonpath='{range .items[*]}{"\n"}{.metadata.namespace}{"/"}{.metadata.name}{":\t"}{range .spec.containers[*]}{.image}{", "}{end}{end}' | grep webapp-color:v1
helm get manifest atlanta-page-apd -n atlanta-page-04 | grep image   # confirm the release
helm uninstall atlanta-page-apd -n atlanta-page-04
helm list -A
```

- `helm get all atlanta-page-apd-0.1.0` failed: that's the **CHART** column, commands take the **release name**
- `helm uninstall` needs `-n <ns>`; it has no `-A`

## Q11 — NetworkPolicy (⚠️ partial)

```bash
cat /root/net-pol-1.yaml /root/net-pol-2.yaml /root/net-pol-3.yaml
k apply -f /root/net-pol-3.yaml              # the only one allowing frontend and not databases
k get netpol -n backend                      # net-policy-3 only; never apply the others "to test"
```

| File | Verdict |
|---|---|
| net-pol-1 | Too broad: any namespace with a given label |
| net-pol-2 | Allows frontend **and** databases |
| net-pol-3 | ✅ frontend only |

---

## To review

- [x] Redo Q5 from memory: CSR heredoc (`base64 -w0`, `signerName`, `usages`) → approve → role/rolebinding → `auth can-i --as`
- [ ] Redo Q9 from memory: Gateway HTTPS listener with `tls.certificateRefs`
- [x] HPA memory in YAML (`autoscaling/v2`, `type: Utilization`); clean up leftover HPAs
- [ ] Static pod: `metadata.name` without the node suffix, file on the node in `staticPodPath`
- [x] nslookup in one line: `k run --rm -it --restart=Never -- nslookup ... > file`
- [x] Helm: release name (NAME) vs chart (CHART); `uninstall -n`
- [x] `k logs -c <container>` for multi-container pods
- [ ] NetworkPolicy: read all files, apply only one
