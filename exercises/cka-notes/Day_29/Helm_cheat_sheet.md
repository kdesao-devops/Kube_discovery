# Helm cheat sheet (CKA)

## Mental model = apt

| Helm | apt equivalent | Namespaced (`-n`)? |
|---|---|---|
| **repo**: catalogue of charts (`kk-mock1`) | `sources.list` entry | ❌ global |
| **chart**: the package (`kk-mock1/podinfo`, version `6.11.2`) | package (`kubeadm=1.37.3`) | ❌ |
| **release**: an installed instance of a chart (`helm ls`) | installed package | ✅ **always `-n`** |
| **revision**: each install/upgrade/rollback of a release (1, 2, 3…) | — | ✅ |

- Rule: **repo/chart commands never take `-n`; release commands always do.**
- Repo name and release name can be identical (`kk-mock1`), so check which one a command expects.
- `--version` = **CHART VERSION** column, not APP VERSION.

## Setup

```bash
source <(helm completion bash)         # NOT ./script.sh: a subshell loses the completion
helm upgrade -h | less                 # every subcommand -h has Examples
```

## 1. What is installed? (releases)

```bash
helm ls -A                             # all namespaces: NAME, NAMESPACE, REVISION, STATUS, CHART (= chart-version)
helm ls -n kk-ns                       # without -n/-A: current ns only
helm ls -A -a                          # also pending/uninstalled(--keep-history)/superseded; default = deployed + failed only
helm status kk-mock1 -n kk-ns          # status, revision, notes
helm history kk-mock1 -n kk-ns         # all revisions + chart version of each → "what was it before?"
helm get values kk-mock1 -n kk-ns      # user-supplied values (--all = with defaults)
helm get manifest kk-mock1 -n kk-ns    # rendered K8s YAML actually applied
```

## 2. Which repos exist?

```bash
helm repo ls                           # NAME + URL
helm repo add bitnami https://charts.bitnami.com/bitnami
helm repo update                       # refresh catalogue (= apt update); optionally: helm repo update kk-mock1
helm repo remove bitnami
```

## 3. Which charts / versions are available?

```bash
helm search repo podinfo               # LATEST version only!
helm search repo podinfo --versions    # -l: every version (= apt-cache madison)
helm search repo podinfo --versions | grep 6.11.2
helm search repo kk-mock1/             # everything in one repo
helm show values kk-mock1/podinfo --version 6.11.2   # default values.yaml (what can I --set?)
helm show chart  kk-mock1/podinfo      # Chart.yaml metadata
```

## 4. Pull (download without installing)

```bash
helm pull kk-mock1/podinfo --version 6.11.2            # → podinfo-6.11.2.tgz (not "podinfo-6.11.2" as chart name)
helm pull kk-mock1/podinfo --version 6.11.2 --untar    # → ./podinfo/ directory
helm template myrel ./podinfo -n ns > out.yaml          # render YAML locally, nothing installed
```

## 5. Install

```bash
helm install kk-mock1 kk-mock1/podinfo -n kk-ns --version 6.11.2   # <release> <repo>/<chart>
helm install web ./podinfo -n web --create-namespace               # from a local dir/tgz; ns created if missing
helm install web kk-mock1/podinfo -n web --set replicaCount=2 -f my-values.yaml
helm install web kk-mock1/podinfo -n web --dry-run                 # preview
```

## 6. Upgrade

```bash
helm upgrade kk-mock1 kk-mock1/podinfo -n kk-ns --version 6.11.2   # no --version → LATEST chart
helm upgrade kk-mock1 kk-mock1/podinfo -n kk-ns --reuse-values --set replicaCount=3   # keep old values + override
helm upgrade --install web kk-mock1/podinfo -n web                 # install if absent, upgrade otherwise
helm ls -n kk-ns                                                   # verify CHART = podinfo-6.11.2
```

## 7. Rollback

```bash
helm history kk-mock1 -n kk-ns
helm rollback kk-mock1 1 -n kk-ns       # to revision 1; no number = previous revision (creates a NEW revision)
```

## 8. Uninstall / remove

```bash
helm uninstall kk-mock1 -n kk-ns        # deletes release + its K8s resources
helm uninstall kk-mock1 -n kk-ns --keep-history   # keeps history (visible with helm ls -a)
helm repo remove kk-mock1               # removes the repo, NOT the releases
```

## Exam workflow: "update repo and upgrade release to X"

```bash
helm ls -A                                               # release name + namespace + current chart version
helm repo ls                                             # repo name
helm repo update
helm search repo podinfo --versions | grep 6.11.2        # target version exists?
helm upgrade kk-mock1 kk-mock1/podinfo -n kk-ns --version 6.11.2
helm ls -n kk-ns                                         # CHART = podinfo-6.11.2, STATUS deployed
```

## Pitfalls (mock exam 1, Q12)

- `helm install`/`upgrade` without `-n` → acted on a **duplicate release in `default`**, real one in `kk-ns` untouched
- `helm search repo` without `--versions` → shows only latest (6.17.0), target version seems missing
- `upgrade` without `--version` → jumps to latest
- `install` on an existing release name → error; the task says upgrade → `helm upgrade`
- `helm repo update -n kk-ns`: `-n` is meaningless for repos
- `helm install kk-mock1/podinfo:6.11.2` → no such syntax; it's `--version 6.11.2`

---

## To review

- [ ] repo/chart = global, release = `-n` every time
- [ ] `helm ls -A` first, `helm history` for previous versions
- [ ] `helm search repo <chart> --versions`
- [ ] `helm upgrade <release> <repo>/<chart> --version X -n ns`
- [ ] `helm rollback <release> [rev] -n ns`, `helm uninstall <release> -n ns`
- [ ] `source <(helm completion bash)`