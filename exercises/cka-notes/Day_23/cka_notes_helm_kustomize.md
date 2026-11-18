# Day 17 — Helm & Kustomize

## Helm

- Helm is a **package manager** for Kubernetes: it adds a layer of abstraction by managing objects through the app lens → install/uninstall all the objects of one app at once.
- Easy tweaking of the configuration through a single file (`values.yaml`) whose keys override the defaults.
- Keeps track of every deployment configuration → easy upgrade / rollback. Each **revision** = the app at one moment in time, like a snapshot.
- **Helm 2**: 2-way merge (old chart vs new chart) + **Tiller**, a server component in the cluster with wide rights. Manual changes on the layer below (`kubectl edit`, `scale`) were not detected → not undone by a rollback.
- **Helm 3**: Tiller removed, the CLI talks to the API with your kubeconfig (**your RBAC rights**). 3-way merge (old manifest + **live state** + new manifest) → manual changes are detected, a rollback/upgrade brings the objects back to the target revision.
- **Helm 4** (Nov 2025): server-side apply by default for new releases; releases created by Helm 3 keep client-side apply.
- **Rollback restores manifests, not data** (PV content, DB schema): if the WordPress upgrade migrated the database, rolling back doesn't revert it → backup before upgrading. Migrations are done by the app, often via a Helm **hook** (`pre-upgrade` Job).

### Helm components

| Component | What it is | Good to know |
|---|---|---|
| **Helm CLI** | Client binary, talks to the API with your kubeconfig | No server side since Helm 3 (Tiller removed) → acts with **your RBAC rights** |
| **Chart** | Package: `Chart.yaml`, `values.yaml`, `templates/`, `charts/` (deps) | Go templates rendered with values → plain K8s YAML |
| **Chart.yaml** | Chart metadata | `apiVersion: v1` = Helm 2, `v2` = Helm 3+ (deps declared here, no more `requirements.yaml`) · `version` (chart) ≠ `appVersion` (app) |
| **values.yaml** | Default config of the chart | Priority: chart `values.yaml` < `-f file` < `--set key=val` (last one wins) |
| **Repository** | HTTP server with an `index.yaml`, or an **OCI registry** | `helm repo add/update/list/remove` · OCI: `helm install x oci://…` with no `repo add` |
| **Artifact Hub** | artifacthub.io: catalog / search engine of public repos, not a repo itself | `helm search hub` (online) vs `helm search repo` (added repos) |
| **Release** | One installed instance of a chart, with a name | Same chart installed twice = 2 independently managed releases · namespaced → `helm list -A` |
| **Revision** | Snapshot of a release at each install/upgrade/rollback | **Rollback creates a new revision** · `helm history` |
| **Release storage** | Secret `sh.helm.release.v1.<rel>.v<N>` in the release namespace | Holds the manifest + values of each revision |
| **Hooks** | Jobs run at lifecycle steps (`pre-install`, `pre-upgrade`…) | Used for DB migrations — rollback doesn't revert data |

A Helm chart is a template of K8s YAML files (kinda like Ansible, but **Go templates**, not Jinja): `{{ .Values.image.repository }}` is overwritten by the actual value from `values.yaml`. Built-in objects too: `.Release.Name`, `.Chart.Name`.

### LAB — Use Helm

```bash
# must have a kube cluster running
curl -fsSL -o get_helm.sh https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-4
chmod 700 get_helm.sh
./get_helm.sh
```

To install a chart from the hub, the repo has to be added first, then the install is available:

```bash
helm repo add bitnami https://charts.bitnami.com/bitnami
helm repo update                                           # refresh the local index of all repos
helm install my-release bitnami/wordpress -f values.yaml
helm install bitnami/wordpress --generate-name -f values.yaml   # or let Helm pick the name — not both

helm pull --untar bitnami/wordpress                        # then modify wordpress/values.yaml
helm install my-release ./wordpress
helm show values bitnami/wordpress > values.yaml           # only the values, without downloading the chart

helm search hub consul | grep hashicorp                    # hub = Artifact Hub (online) · search repo = added repos
helm repo remove hashicorp
helm upgrade dazzling-web bitnami/nginx --version 18.3.6   # CHART version, not nginx · no -f / --reuse-values = values reset to chart defaults
helm rollback dazzling-web 3                               # creates a NEW revision with the content of revision 3
```

Other commands to know:

```bash
helm list -A                                               # releases are namespaced: no -n = default only
helm history <rel>
helm status <rel>
helm get values <rel>                                      # user-supplied values (--all: everything)
helm get manifest <rel>                                    # rendered YAML actually applied
helm uninstall <rel>
helm template <rel> <chart>                                # render locally, no install
helm upgrade --install <rel> <chart>                       # install if missing, upgrade otherwise
helm install <rel> <chart> -n <ns> --create-namespace
```

> Bitnami (real life): since 2025 Bitnami restricted its free catalog → check the source and licence before pinning a Bitnami chart in the project.

---

## Kustomize

- Answers the same issue Terragrunt fixes, in a simpler way: different config per env (dev, stage, prod) → `base/` + `overlays/<env>/`, each overlay with a `kustomization.yaml` that references the base (`resources: [../../base]`) and applies patches. **No variables, no templating.**
- Built into kubectl since 1.14 (`kubectl kustomize`, `-k`) — careful with the version: the embedded one lags behind the standalone binary (shown by `kubectl version`).
- Simpler syntax and mechanism, but also less capable.
- `kustomize build` / `kubectl kustomize <dir>` only renders the final YAML (preview), doesn't apply it → apply with `k apply -k <dir>`.
- With the `resources` block, a kustomization can retrieve YAML objects (or even other kustomizations) from multiple folders → makes deployment reconstruction easier (kinda like a Helm chart).
- Careful: it's so simple it can be weird / confusing (`images` for example).

### Common transformations

| Field | Effect |
|---|---|
| `commonLabels` (deprecated → `labels`) | adds a label to all resources |
| `namePrefix` / `nameSuffix` | adds a common prefix / suffix to all resource names |
| `namespace` | sets a common namespace on all resources |
| `commonAnnotations` | adds an annotation to all resources |
| `images` | swaps an image: `name` (existing image to match) → `newName`, `newTag`, `digest` (or both) |
| `configMapGenerator` / `secretGenerator` | generates a ConfigMap / Secret with a **hash suffix** → content change = rolling update of the pods |

> `commonLabels` pitfall: it also changes the **selectors** → adding it on an existing Deployment fails (selector is immutable). `labels` without `includeSelectors` avoids it.

### Patches

- **Strategic merge patch**: basically the same as the object declaration, with values updated, added or deleted (`key: null`). Merged with the original declaration, the patch overwrites every specified value. Remove a list item: `$patch: delete`.
- **JSON 6902**: `op: replace/add/remove` + `path:`.
- Single field **`patches:`** with `path:` (file) or `patch:` (inline) + `target:` (`kind`, `name`, `labelSelector`) for more complex modifications, see docs. `patchesStrategicMerge` / `patchesJson6902` are deprecated.

> List pitfall: named lists (`containers`) are merged by `name`, plain lists (`args`, `command`) are **replaced entirely**.

### LAB — Use Kustomize

See various kustomize files.

```bash
kubectl kustomize k8s/                                     # preview the rendered YAML
k apply -k k8s/                                            # takes a directory containing kustomization.yaml (or a URL) — -f kustomization.yaml doesn't work
k delete -k k8s/
```

---

## To review

- [ ] Helm lifecycle without notes: `repo add/update` → `search repo` → `show values` → `install -f` → `upgrade` → `history` → `rollback` → `uninstall`
- [ ] Override priority: `values.yaml` < `-f` < `--set`; `upgrade` without `--reuse-values`
- [ ] Rollback creates a new revision; find the release Secrets (`k get secrets -l owner=helm`)
- [ ] `version` vs `appVersion`, `helm upgrade --version`
- [ ] `helm template` / `helm get manifest` to see the rendered YAML
- [ ] Kustomize: base + overlay from scratch, `kubectl kustomize` preview, `apply -k`
- [ ] `images`, `namePrefix`, `namespace`, `labels` vs `commonLabels` (selector pitfall)
- [ ] Strategic merge patch vs JSON 6902 with `target`
- [ ] `configMapGenerator`: change the content, watch the pods roll
