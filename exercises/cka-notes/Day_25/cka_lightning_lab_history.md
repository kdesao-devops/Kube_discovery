# Day 19 — Lightning lab: raw shell history

Raw history kept as typed, in order. `# ✗` = wrong or useless command, with why. Clean commands: [`cka_notes_lightning_lab.md`](cka_notes_lightning_lab.md).

## controlplane

```bash
    1  kubeadm version
    2  sudo apt update
    3  sudo apt-cache madison kubeadm                  # ✗ still the 1.36 repo: no 1.37 listed
    4  kubeadm -h
    5  vi /etc/apt/sources.list.d/kubernetes.list      # /v1.36/ -> /v1.37/
    6  sudo apt update
    7  sudo apt-cache madison kubeadm
    8  k get ndoes                                     # ✗ typo
    9  k get nodes
   10  k describe node controlplane -o wide            # ✗ describe has no -o
   11  k describe node controlplane
   12  k cordon controlplane                           # ✗ useless: drain cordons too
   13  k get pods -o wide -A
   14  k get pods -o wide -A -w
   15  k drain controlplane                            # ✗ fails without --ignore-daemonsets
   16  k get pods -o wide -A -w
   17  k drain controlplane --ignore-daemonsets
   18  k get pods -o wide -A -w
   19  k get pods -h
   20  sudo apt-mark unhold kubeadm && sudo apt-get update && sudo apt-get install -y kubeadm='1.37.x-*' && sudo apt-mark hold kubeadm   # ✗ "x" typed literally
   21  sudo apt-mark unhold kubeadm && sudo apt-get update && sudo apt-get install -y kubeadm='1.37.2-1.1' && sudo apt-mark hold kubeadm
   23  kubeadm version
   24  sudo kubeadm upgrade plan
   25  sudo kubeadm upgrade apply v1.37.2
   26  # replace x in 1.37.x-* with the latest patch version
   27  sudo apt-mark unhold kubelet kubectl && sudo apt-get update && sudo apt list kubelet
   28  sudo apt-get install -y kubelet='1.37.2-1.1' kubectl='1.37.2-1.1' && sudo apt-mark hold kubelet kubectl
   29  sudo systemctl daemon-reload
   30  sudo systemctl restart kubelet
   31  k uncordon controlplane
   32  k describe node controlplane
   33  ssh node01
   34  k get node
   35  k get pods -A -w -o wide
   36  kubectl drain node01 --ignore-daemonsets
   37  k get pods -A -w -o wide
   38  sudo apt-mark unhold kubelet kubectl && sudo apt-get update && sudo apt-get install -y kubelet='1.37.2-1.1' kubectl='1.37.2-1.1' && sudo apt-mark hold kubelet kubectl   # ✗ wrong node (meant for node01)
   39  ssh node01
   40  kubectl uncordon node01
   41  k get admin2406                                 # ✗ missing resource type
   42  k get deploy admin2406                          # ✗ namespace passed as a name
   43  k get deploy -n admin2406
   44  k get deploy -n admin2406 -o json
   45  k get deploy -n admin2406 -o custom-columns=DEPLOYMENT:.name   # ✗ 45-69: path trial and error
   46  k get deploy -n admin2406 -o custom-columns=DEPLOYMENT:.spec.metadata.name
   47  k get deploy -n admin2406 -o custom-columns=DEPLOYMENT:.spec
   48  k get deploy -n admin2406 -o custom-columns=DEPLOYMENT:.metadata
   49  k get deploy -n admin2406 -o custom-columns=DEPLOYMENT:.metadata.name
   50  k get deploy -n admin2406 -o custom-columns=DEPLOYMENT:.metadata.name,CONTAINER_IMAGE:spec.template.spec.image
   51  k get deploy -n admin2406 -o custom-columns=DEPLOYMENT:.metadata.name,CONTAINER_IMAGE:spec.template
   52  k get deploy -n admin2406 -o custom-columns=DEPLOYMENT:.metadata.name,CONTAINER_IMAGE:spec.template.spec
   53  k get deploy -n admin2406 -o custom-columns=DEPLOYMENT:.metadata.name,CONTAINER_IMAGE:spec.template.spec.container
   54  k get deploy -n admin2406 -o custom-columns=DEPLOYMENT:.metadata.name,CONTAINER_IMAGE:spec.template.spec.containers.image
   55  k get deploy -n admin2406 -o custom-columns=DEPLOYMENT:.metadata.name,CONTAINER_IMAGE:spec.template.spec.containers
   56  k get deploy -n admin2406 -o custom-columns=DEPLOYMENT:.metadata.name,CONTAINER_IMAGE:spec.template.spec.containers.image
   57  k get deploy -n admin2406 -o custom-columns=DEPLOYMENT:.metadata.name,CONTAINER_IMAGE:spec.template.spec.containers[].image
   58  k get deploy -n admin2406 -o custom-columns=DEPLOYMENT:.metadata.name,CONTAINER_IMAGE:spec.template.spec.containers[].image,READY_REPLICAS:spec.template.spec.status
   59  k get deploy -n admin2406 -o custom-columns=DEPLOYMENT:.metadata.name,CONTAINER_IMAGE:spec.template.spec.containers[].image,READY_REPLICAS:spec.template.spec.
   60  k get deploy -n admin2406 -o custom-columns=DEPLOYMENT:.metadata.name,CONTAINER_IMAGE:spec.template.spec.containers[].image,READY_REPLICAS:.spec.template.spec.
   61  k get deploy -n admin2406 -o custom-columns=DEPLOYMENT:.metadata.name,CONTAINER_IMAGE:spec.template.spec.containers[].image,READY_REPLICAS:.spec.template.spec.containers[].image
   62  k get deploy -n admin2406 -o custom-columns=DEPLOYMENT:.metadata.name,CONTAINER_IMAGE:spec.template.spec.containers[].image,READY_REPLICAS:.spec.template.spec.
   63  k get deploy -n admin2406 -o custom-columns=DEPLOYMENT:.metadata.name,CONTAINER_IMAGE:spec.template.spec.containers[].image,READY_REPLICAS:.spec.template.status
   64  k get deploy -n admin2406 -o custom-columns=DEPLOYMENT:.metadata.name,CONTAINER_IMAGE:spec.template.spec.containers[].image,READY_REPLICAS:.spec.template.status.conditions[].readyReplicas
   65  k get deploy -n admin2406 -o custom-columns=DEPLOYMENT:.metadata.name,CONTAINER_IMAGE:spec.template.spec.containers[].image,READY_REPLICAS:.spec.template.status.conditions
   66  k get deploy -n admin2406 -o custom-columns=DEPLOYMENT:.metadata.name,CONTAINER_IMAGE:spec.template.spec.containers[].image,READY_REPLICAS:.spec.template.status.readyReplicas
   67  k get deploy -n admin2406 -o custom-columns=DEPLOYMENT:.metadata.name,CONTAINER_IMAGE:spec.template.spec.containers[].image,READY_REPLICAS:spec.template.status.readyReplicas
   68  k get deploy -n admin2406 -o custom-columns=DEPLOYMENT:.metadata.name,CONTAINER_IMAGE:spec.template.spec.containers[].image,READY_REPLICAS:template.status.readyReplicas
   69  k get deploy -n admin2406 -o custom-columns=DEPLOYMENT:.metadata.name,CONTAINER_IMAGE:spec.template.spec.containers[].image,READY_REPLICAS:status.readyReplicas
   70  k get deploy -n admin2406 -o custom-columns=DEPLOYMENT:.metadata.name,CONTAINER_IMAGE:spec.template.spec.containers[].image,READY_REPLICAS:status.readyReplicas,NAMESPACE:.metadata.namespace
   71  k get deploy -n admin2406 -o custom-columns=DEPLOYMENT:.metadata.name,CONTAINER_IMAGE:spec.template.spec.containers[].image,READY_REPLICAS:status.readyReplicas,NAMESPACE:.metadata.namespace > /opt/admin2406_data   # no --sort-by: worked because the API returns names sorted
   72  cat /opt/admin2406_data
   73  cat CKA/                                        # ✗ directory
   74  cat CKA/admin.kubeconfig
   75  cat /etc/kubernetes/manifests/kube-apiserver.yaml
   76  vi CKA/admin.kubeconfig                         # fix: apiserver port -> 6443
   77  k create deployment --dry-run=client -o=yaml nginx-deploy --image=nginx:1.16 --replicas=1
   78  k create deployment --dry-run=client -o=yaml nginx-deploy --image=nginx:1.16 --replicas=1 > nginx-deploy.yaml && k apply -f nginx-deploy.yaml
   79  k -h
   80  kubectl set image deployments/nginx-deploy nginx-deploy=nginx:1.17   # ✗ container is named "nginx" (from the image)
   81  kubectl set image deployments/nginx-deploy nginx=nginx:1.17
   82  k annotate -h
   83  k describe deployments.apps nginx-deploy
   84  k annotate deployments.apps nginx-deploy kubernetes.io/change-cause='Updated nginx image to 1.17'
   85  k get all -n alpha
   86  k get pv -n alpha                               # PV = cluster-scoped, -n ignored
   87  k edit deployment.apps/alpha-mysql              # ✗ missing -n alpha
   88  k edit deployment.apps/alpha-mysql -n alpha
   89  k get pvc                                       # ✗ missing -n alpha
   90  k get pvc -n alpha
   91  k get -n alpha pvc alpha-claim
   92  k describe -n alpha pvc alpha-claim
   93  ETCDCTL_API=3 etcdctl --endpoints=https://127.0.0.1:2379 --cacert=/etc/kubernetes/pki/etcd/ca.crt --cert=/etc/kubernetes/pki/etcd/server.crt --key=/etc/kubernetes/pki/etcd/server.key snapshot save   # ✗ no file path
   94  ETCDCTL_API=3 etcdctl --endpoints=https://127.0.0.1:2379 --cacert=/etc/kubernetes/pki/etcd/ca.crt --cert=/etc/kubernetes/pki/etcd/server.crt --key=/etc/kubernetes/pki/etcd/server.key snapshot save /opt/etcd-backup.db
   95  k edit pvc -n alpha alpha-claim                 # ✗ PVC spec immutable: edit refused -> task 05 failed
   96  k run --dry-run=client -o=yaml secret-1401 -n=admin1401 --image=busybox -- sleep 4800   # ✗ YAML generated but never edited/saved
   97  k run  secret-1401 -n=admin1401 --image=busybox -- sleep 4800   # ✗ container named secret-1401 + no secret volume -> task 07 failed
   98  history
```

## node01

```bash
    1  kubectl drain <node-to-drain> --ignore-daemonsets   # ✗ placeholder pasted
    2  kubectl drain node01 --ignore-daemonsets        # ✗ no admin kubeconfig on node01: drain from controlplane
    3  k list                                          # ✗ not a command
    4  k get nodes                                     # ✗ same, no kubeconfig
    5  sudo apt-mark unhold kubelet kubectl && sudo apt-get update && sudo apt-get install -y kubelet='1.37.2-1.1' kubectl='1.37.2-1.1' && sudo apt-mark hold kubelet kubectl   # ✗ repo still on /v1.36/
    6  vi /etc/apt/sources.list.d/kubernetes.list      # /v1.36/ -> /v1.37/
       # ✗ missing: install kubeadm 1.37.2 + kubeadm upgrade node
    7  sudo apt-mark unhold kubelet kubectl && sudo apt-get update && sudo apt-get install -y kubelet='1.37.2-1.1' kubectl='1.37.2-1.1' && sudo apt-mark hold kubelet kubectl
    8  sudo systemctl daemon-reload
    9  sudo systemctl restart kubelet
   10  k get node                                      # ✗ no kubeconfig on node01
   11  history
```
