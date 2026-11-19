# Day 18 — Troubleshooting

## Part 1 — Procedure

### 1. Application

1. **Names & namespaces**: Service name = DNS name used by the app, every object in the right namespace
2. **Selectors**: Service `selector` ↔ pod labels (empty endpoints = wrong selector)
3. **Ports**: Service `targetPort` ↔ `containerPort`, expected `port` / `nodePort`
4. **Env vars**: DB host (= Service name), user, password
5. **Editing**: be careful of Deployment / ReplicaSet → edit the Deployment, not the pod (changes on a managed pod are lost, many pod fields are immutable)

### 2. Control plane / nodes

1. **Status**: nodes `Ready`? control plane pods / kubelet + containerd services running? (stopped kubelet → `start` it)
2. **Logs**: control plane pods, kubelet journal (API dead → `crictl`)
3. **Configuration**: static pod manifests, kubelet files & args
4. **Certificates**: dates, SANs, paths pointing to existing files

### 3. Network

0. Nodes `Ready`? (no CNI config → `NotReady` → pods `Pending`, no node)
1. Pods status
2. Services (+ endpoints)
3. DNS chain: CoreDNS pods → `kube-dns` endpoints → Corefile → pod `resolv.conf`
4. CNI plugin pods
5. CNI pod logs
6. Inspect configurations (CNI config, pod CIDR)
7. kube-proxy
8. iptables

---

## Useful commands

```bash
k get nodes -o wide
k get pods -A -o wide
k get all -n <ns>                                    # misses cm, secrets, ingress, endpointslices, netpol
k describe all -n <ns>
k logs <pod> --previous                              # (-p) logs of the crashed container
k logs -f <pod>                                      # follow live
k config set-context --current --namespace=<ns>
k run -it --rm --restart=Never busybox --image=busybox -- sh   # "--" before the command · nslookup: busybox:1.28
```

---

## Part 2 — Commands per step

### 1. Application

**Names & namespaces**

```bash
k get svc -n <ns>                                    # Service names = DNS names
k get deploy,pods -n <ns> -o wide
```

**Selectors**

```bash
k describe svc <svc> -n <ns> | grep -i selector
k get pods -n <ns> --show-labels
k get endpoints <svc> -n <ns>                        # empty = selector / readiness problem
k get endpointslices -l kubernetes.io/service-name=<svc> -n <ns>
```

**Ports**

```bash
k describe svc <svc> -n <ns>                         # Port / TargetPort / NodePort / Endpoints
k describe pod <pod> -n <ns> | grep -i port          # containerPort
```

**Env vars**

```bash
k set env deploy/<deploy> -n <ns> --list
k describe deploy <deploy> -n <ns> | grep -A10 -i environment
```

**Editing**

```bash
k edit deploy <deploy> -n <ns>                       # pods get recreated
k edit pod <pod>                                     # immutable field -> refused, copy saved in /tmp/kubectl-edit-xxx.yaml
k replace --force -f /tmp/kubectl-edit-xxx.yaml      # delete + recreate the pod
```

### 2. Control plane / nodes

**Status**

```bash
k get nodes
k get pods -n kube-system
k describe node <node> | grep -A8 -iE 'conditions|taints'
ssh node01
systemctl status kubelet containerd                  # only systemd services on a kubeadm node
systemctl start kubelet                              # stopped kubelet = classic exam case
systemctl enable kubelet
```

**Logs**

| Component | kubeadm (static pods / DaemonSet) | "the hard way" (systemd) |
|---|---|---|
| kube-apiserver, controller-manager, scheduler | `k logs -n kube-system kube-controller-manager-controlplane` | `journalctl -u kube-apiserver` |
| kube-proxy | `k logs -n kube-system -l k8s-app=kube-proxy` | `journalctl -u kube-proxy` |
| kubelet | `journalctl -u kubelet -f` | same |

API dead → `kubectl` doesn't answer, go through the runtime:

```bash
crictl ps -a | grep kube-apiserver                   # -a: Exited containers too (crash loop)
crictl logs <container-id>                           # why it doesn't start
crictl ps -a --name etcd
crictl inspect <container-id> | grep -A5 args        # actual args of the container
ls /var/log/pods/                                    # logs survive the container
journalctl -u kubelet -f | grep -i apiserver         # kubelet side: manifest errors, image pull…
```

**Configuration**

```bash
cp /etc/kubernetes/manifests/kube-apiserver.yaml /tmp/   # backup OUTSIDE the folder: kubelet reads every file in it
vi /etc/kubernetes/manifests/kube-apiserver.yaml         # kubelet recreates the pod automatically
ps aux | grep kubelet                                    # real flags (--config, --kubeconfig)
systemctl cat kubelet                                    # unit + drop-in 10-kubeadm.conf
systemctl daemon-reload && systemctl restart kubelet     # after changing the kubelet config
```

| File | Role / what to check |
|---|---|
| `/etc/kubernetes/kubelet.conf` | kubeconfig of the kubelet → apiserver address & port (6443) |
| `/etc/kubernetes/bootstrap-kubelet.conf` | only used for the first join (TLS bootstrap) |
| `/var/lib/kubelet/config.yaml` | main config → `clientCAFile`, cert paths |
| `/var/lib/kubelet/kubeadm-flags.env` | extra flags |

**Certificates**

```bash
ls /etc/kubernetes/pki/
openssl x509 -in /etc/kubernetes/pki/apiserver.crt -noout -text   # Not After, Subject Alternative Name
kubeadm certs check-expiration
```

### 3. Network

**0. Nodes**

```bash
k get nodes
k describe node <node> | grep -i ready               # "cni plugin not initialized" = no file in /etc/cni/net.d
```

**1. Pods**

```bash
k get pods -A -o wide                                # Pending + NODE <none> = scheduling · ContainerCreating = CNI
```

**2. Services**

```bash
k get svc,endpoints -n <ns>
k get endpointslices -l kubernetes.io/service-name=<svc> -n <ns>
```

**3. DNS chain**

```bash
k get pods -n kube-system -l k8s-app=kube-dns
k get endpoints kube-dns -n kube-system
k get cm coredns -n kube-system -o yaml              # Corefile
k exec <pod> -- cat /etc/resolv.conf                 # nameserver = kube-dns IP
k run tmp --rm -it --restart=Never --image=busybox:1.28 -- nslookup <svc>.<ns>
```

**4. CNI plugin pods**

```bash
k get ds -A
k get pods -A | grep -iE 'flannel|calico|cilium|weave'
```

**5. CNI pod logs**

```bash
k logs -n <cni-ns> <cni-pod>
```

**6. Configurations**

```bash
ls /etc/cni/net.d/                                   # empty = no CNI installed
ls /opt/cni/bin/
grep cluster-cidr /etc/kubernetes/manifests/kube-controller-manager.yaml   # must match the CNI CIDR
```

**7. kube-proxy**

```bash
k get pods -n kube-system -l k8s-app=kube-proxy
k logs -n kube-system -l k8s-app=kube-proxy
k get cm kube-proxy -n kube-system -o yaml | grep '\.conf:'           # keys = file names in the container
k get ds kube-proxy -n kube-system -o yaml | grep -- --config         # must point to one of these keys (mountPath /var/lib/kube-proxy)
```

**8. iptables**

```bash
iptables -t nat -L KUBE-SERVICES -n | grep <clusterIP>
iptables-save | grep <svc>
```

---

## To review

- [ ] Redo the procedure from memory (app → control plane / nodes → network), then compare
- [ ] App: broken selector, wrong `targetPort`, wrong env var → fix on the Deployment
- [ ] Edit an immutable pod field: `edit` → `/tmp` copy → `replace --force`
- [ ] Broken static pod manifest: find the error with `crictl ps -a` / `crictl logs` while the API is down
- [ ] Stopped kubelet / wrong apiserver port in `kubelet.conf` / wrong `clientCAFile` in `config.yaml`
- [ ] Certificates: `openssl x509 -noout -text`, `kubeadm certs check-expiration`
- [ ] Node NotReady with no CNI: find it, install a CNI with the right pod CIDR
- [ ] kube-proxy wrong `--config`: compare the DaemonSet with the ConfigMap keys
- [ ] DNS chain end to end with `nslookup` (busybox:1.28)
