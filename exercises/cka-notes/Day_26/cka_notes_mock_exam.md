# Mock exam 1 — 2026-11-25

**Score: 69 % (pass: 74 %)** — lost points on Q1, Q9, Q10, Q12.

| Q | Weight | Topic | Result | File |
|---|---|---|---|---|
| 1 | 8 | Multi-container pod, Downward API, emptyDir | ❌ | [`cka_mock_exam_q1_mc-pod.yaml`](cka_mock_exam_q1_mc-pod.yaml) |
| 2 | 7 | Install cri-docker on node01 | ✅ | — |
| 3 | 6 | VPA CRDs → file | ✅ | — |
| 4 | 8 | Service ClusterIP (imperative) | ✅ | [`cka_mock_exam_q4_messaging-service.yaml`](cka_mock_exam_q4_messaging-service.yaml) |
| 5 | 10 | Deployment | ✅ | [`cka_mock_exam_q5_hr-web-app.yaml`](cka_mock_exam_q5_hr-web-app.yaml) |
| 6 | 12 | Troubleshoot pod `orange` | ✅ | — |
| 7 | 8 | Service NodePort | ✅ | [`cka_mock_exam_q7_hr-web-app-service.yaml`](cka_mock_exam_q7_hr-web-app-service.yaml) |
| 8 | 8 | PersistentVolume hostPath | ✅ | [`cka_mock_exam_q8_pv-analytics.yaml`](cka_mock_exam_q8_pv-analytics.yaml) |
| 9 | 10 | HPA + stabilization window | ❌ | [`cka_mock_exam_q9_webapp-hpa.yaml`](cka_mock_exam_q9_webapp-hpa.yaml) |
| 10 | 9 | VPA Recreate | ❌ | [`cka_mock_exam_q10_analytics-vpa.yaml`](cka_mock_exam_q10_analytics-vpa.yaml) |
| 11 | 6 | Gateway API | ✅ | [`cka_mock_exam_q11_web-gateway.yaml`](cka_mock_exam_q11_web-gateway.yaml) |
| 12 | 8 | Helm repo update + upgrade | ❌ | — |

> Q9 + Q10 + Q12 = 27 pts on the "new" curriculum topics (autoscaling, Helm): pure memorization.

---

## Q1 — Multi-container pod (❌)

Pod `mc-pod` in `mc-namespace`: `mc-pod-1` nginx with `NODE_NAME` = node name, `mc-pod-2` logs `date` every second to `/var/log/shared/date.log`, `mc-pod-3` prints that file to stdout. Shared non-persistent volume.

My mistakes: `NODE_NAME` hardcoded (`value: "mc-pod-1"`), no volume, no commands on containers 2 and 3.

| Need | Answer |
|---|---|
| Env = node name | Downward API: `valueFrom.fieldRef.fieldPath: spec.nodeName` |
| Shared, non-persistent volume | `emptyDir: {}`, mounted in **both** containers |
| Log every second | `sh -c "while true; do date >> /var/log/shared/date.log; sleep 1; done"` |
| Print file to stdout | `sh -c "tail -f /var/log/shared/date.log"` |

```bash
k run mc-pod -n mc-namespace --image=nginx:1-alpine --dry-run=client -o yaml > x.yaml   # skeleton, then add containers/volume
k apply -f cka_mock_exam_q1_mc-pod.yaml
k exec -n mc-namespace mc-pod -c mc-pod-1 -- env | grep NODE_NAME
k logs -n mc-namespace mc-pod -c mc-pod-3                                              # "Does the sidecar display logs?"
```

## Q2 — cri-docker on node01

```bash
ssh bob@node01                       # password: caleston123
sudo -i                              # package is in /root
dpkg -i /root/cri-docker_0.3.16.3-0.debian.deb
systemctl enable --now cri-docker    # enable at boot + start
systemctl status cri-docker          # active (running) + enabled
```

## Q3 — VPA CRDs

```bash
k get crd | grep -i verticalpodautoscaler | awk '{print $1}' > /root/vpa-crds.txt   # names only, not the CREATED AT column
cat /root/vpa-crds.txt
```

## Q4 — Service ClusterIP, imperative

```bash
k expose pod messaging --port=6379 --name=messaging-service   # selector = pod labels (tier: msg)
```

## Q5 — Deployment

```bash
k create deploy hr-web-app --image=kodekloud/webapp-color --replicas=2
```

## Q6 — Troubleshoot `orange`

Command typo `sleeeep` → `sleep`.

```bash
k describe pod orange                # events / container state
k logs orange --all-containers       # "sleeeep: not found"
k edit pod orange                    # fix -> rejected, copy saved in /tmp
k replace --force -f /tmp/kubectl-edit-xxxx.yaml
```

## Q7 — Service NodePort

```bash
k expose deploy hr-web-app --name=hr-web-app-service --type=NodePort --port=8080 --dry-run=client -o yaml > a.yaml   # no flag for nodePort
# add nodePort: 30082 under ports, then:
k apply -f a.yaml
```

## Q8 — PersistentVolume

```bash
k apply -f cka_mock_exam_q8_pv-analytics.yaml
k get pv pv-analytics                # Available, 100Mi, RWX
```

## Q9 — HPA (❌)

`webapp-hpa` for `kkapp-deploy`, CPU 50 %, scale-down stabilization 300s. Edit the provided `/root/webapp-hpa.yaml`.

- `apiVersion: autoscaling/v2` (v1 has no `metrics`/`behavior`)
- `metrics[].resource.target`: `type: Utilization` + `averageUtilization: 50`
- `spec.behavior.scaleDown.stabilizationWindowSeconds: 300`
- `k autoscale` can't set `behavior` → YAML required

```bash
k create -f /root/webapp-hpa.yaml
k get hpa webapp-hpa
k explain hpa.spec.behavior.scaleDown --api-version=autoscaling/v2   # if field path forgotten
```

## Q10 — VPA (❌)

`analytics-vpa` for `analytics-deployment`, mode Recreate.

- VPA is a **CRD**: `apiVersion: autoscaling.k8s.io/v1` (check with `k api-resources | grep -i vpa`)
- `spec.targetRef` (not `scaleTargetRef` like HPA)
- `spec.updatePolicy.updateMode: "Recreate"` (`Off` | `Initial` | `Recreate`)

```bash
k create -f cka_mock_exam_q10_analytics-vpa.yaml
k get vpa analytics-vpa
```

## Q11 — Gateway

> Pitfall: check the namespace in the question (`nginx-gateway`). `apply` answering `configured` on a "new" object = it already existed somewhere → wrong place.

```bash
k apply -f cka_mock_exam_q11_web-gateway.yaml
k get gateway -A
```

## Q12 — Helm upgrade (❌)

Release `kk-mock1` (podinfo) in `kk-ns`: update the repo, then upgrade the chart to 6.11.2.

```bash
helm ls -A                                                   # release + namespace
helm repo ls                                                 # repo name (here also kk-mock1)
helm repo update kk-mock1                                    # repos are local: -n is useless here
helm search repo kk-mock1/podinfo -l | head                  # -l: all versions
helm upgrade kk-mock1 kk-mock1/podinfo -n kk-ns --version 6.11.2   # <release> <repo>/<chart>
helm ls -n kk-ns                                             # CHART column = podinfo-6.11.2
```

---

## To review

- [ ] Redo Q1 from memory: Downward API (`fieldRef spec.nodeName`) + `emptyDir` shared by 2 containers
- [ ] Redo Q9 from memory: HPA v2 with `behavior.scaleDown.stabilizationWindowSeconds`
- [ ] Redo Q10 from memory: VPA (`targetRef`, `updatePolicy.updateMode`)
- [ ] Redo Q12: `helm repo update` → `search -l` → `upgrade --version`
- [ ] Copy-paste names/namespaces from the question, verify with `k get <res> -A`
- [ ] Session start: `export PROMPT_COMMAND='history -a'` to keep history after a reload
