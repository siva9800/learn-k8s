# Day 22 - Helm

> **Goal:** Understand Helm as the **package manager for Kubernetes** - and learn how charts, values, and releases let you install, upgrade, and roll back whole applications with one command.

> **Related deep dive:** Helm often installs **operators** (CRDs + a controller). To understand how Kubernetes is *extended* with custom resources, see [Custom Resources, CRDs, and Operators](crds-and-operators.md).

## Learning Objectives

By the end of this lesson you will be able to:

1. Explain the problem Helm solves ("YAML hell") and what a chart, release, and repository are.
2. Add repositories and install/upgrade/rollback/uninstall existing charts.
3. Describe the standard chart folder structure.
4. Read basic Go-template syntax (`{{ .Values.x }}`, `if`, `range`).
5. Preview changes safely with `helm template`, `--dry-run`, and `helm lint`.

## Real-World Analogy: Helm = An App Store for Kubernetes

Installing software the hard way means copying dozens of files into exactly the right folders, in the right order, by hand - and praying you didn't miss one. That's what raw `kubectl apply -f` on many YAML files feels like.

Helm is the **app store / package manager** that does it for you, just like the **App Store on your phone**, `apt` on Ubuntu, or `npm` for Node.js:

- **Chart** = the **app listing** in the store - a packaged, reusable template of all the Kubernetes YAML an app needs (a *recipe*).
- **Values** = the **settings you tweak before installing** - replicas, image tag, whether to enable Ingress (the *ingredient amounts* in the recipe).
- **Release** = the **installed copy** running on your cluster. You can install the same chart many times (dev, staging, prod) - each is a separate release (a *cooked meal*).
- **Repository** = the **store/shelf** where charts are published and shared (a *cookbook*).

The magic: because Helm remembers every install/upgrade as a numbered **revision**, you can `helm rollback` to a previous version in one command - like hitting "undo" on a whole application.

```mermaid
flowchart LR
    CHART[" Chart<br/>templates/*.yaml"] --> RENDER
    VALUES[" values.yaml<br/>(+ --set overrides)"] --> RENDER
    RENDER["Helm renders<br/>templates + values"] --> MANIFESTS["Final K8s manifests<br/>(plain YAML)"]
    MANIFESTS -->|"helm install / upgrade"| RELEASE[" Release<br/>(running instance,<br/>revision 1, 2, 3...)"]
    RELEASE -. "helm rollback" .-> RELEASE
```

## The Problem - YAML Hell

Imagine deploying a real application to Kubernetes. You need:

```
┌── Your Application Needs ─────────────────────────┐
│                                                     │
│   deployment.yaml     (app containers)              │
│   service.yaml        (networking)                  │
│   configmap.yaml      (configuration)               │
│   secret.yaml         (passwords)                   │
│   ingress.yaml        (external access)             │
│   hpa.yaml            (auto-scaling)                │
│   pdb.yaml            (disruption budget)           │
│   serviceaccount.yaml (RBAC)                        │
│   networkpolicy.yaml  (firewall)                    │
│                                                     │
│   = 9+ YAML files for ONE application!              │
└─────────────────────────────────────────────────────┘
```

Now multiply that by 3 environments (dev, staging, prod) where each has slightly different values (replicas, image tags, resource limits). You end up with **27+ nearly identical YAML files** to maintain.

**Problems:**
1. Too many YAML files to manage manually
2. No versioning - can't easily rollback a deployment
3. No templating - duplicate YAML everywhere
4. No dependency management - "install A before B"
5. Sharing configurations is painful

**Solution:** Helm - the package manager for Kubernetes.

---

## What Is Helm?

Helm is like `apt` for Ubuntu, `brew` for macOS, or `npm` for Node.js - but for Kubernetes.

```
┌──────────── Without Helm ──────────┐    ┌──────────── With Helm ─────────────┐
│                                     │    │                                     │
│  kubectl apply -f deployment.yaml   │    │  helm install my-app ./my-chart    │
│  kubectl apply -f service.yaml      │    │                                     │
│  kubectl apply -f configmap.yaml    │    │  (One command deploys everything!) │
│  kubectl apply -f secret.yaml       │    │                                     │
│  kubectl apply -f ingress.yaml      │    │  helm upgrade my-app ./my-chart    │
│  kubectl apply -f hpa.yaml          │    │  (One command updates everything!) │
│  ...                                │    │                                     │
│                                     │    │  helm rollback my-app 1            │
│  (Many commands, error-prone)       │    │  (One command rolls back!)         │
└─────────────────────────────────────┘    └─────────────────────────────────────┘
```

---

## Helm Core Concepts

```
┌──────────────────────────────────────────────────────────────┐
│                     Helm Concepts                             │
│                                                               │
│  ┌─────────┐    ┌──────────┐    ┌────────────┐              │
│  │  Chart  │    │ Release  │    │ Repository │              │
│  ├─────────┤    ├──────────┤    ├────────────┤              │
│  │ Package │    │ Running  │    │ Collection │              │
│  │ of K8s  │    │ instance │    │ of charts  │              │
│  │ YAML    │    │ of a     │    │ (like npm  │              │
│  │ templates│   │ chart    │    │  registry) │              │
│  └─────────┘    └──────────┘    └────────────┘              │
│                                                               │
│  Think of it as:                                              │
│  Chart    = Recipe (instructions + ingredients list)          │
│  Release  = A cooked meal (deployed instance)                 │
│  Repo     = Cookbook (collection of recipes)                   │
└──────────────────────────────────────────────────────────────┘
```

| Concept | Description | Analogy |
|---------|-------------|---------|
| **Chart** | A package containing all K8s YAML templates | A recipe |
| **Release** | A deployed instance of a chart | A cooked meal |
| **Repository** | A place to store and share charts | A cookbook |
| **Values** | Configuration that customizes a chart | Ingredient amounts |

---

## Installing Helm

```bash
# macOS
brew install helm

# Linux
curl https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-4 | bash

# Windows (with Chocolatey or winget)
choco install kubernetes-helm
winget install Helm.Helm

# Verify installation
helm version
HELM_VERSION_OUTPUT
```

### Helm 4 vs Helm 3 (which one should you learn?)

Helm 4.0.0 shipped on 12 November 2025, the first major release in six years. As of November 2026 the current line is **Helm 4.3.x**. Helm 3 got bug fixes until 8 July 2026 and gets **security fixes only until 11 November 2026**, after which it is end of life.

The good news for a learner: **everything on this page works the same in both.** Charts use the same `apiVersion: v2` format, and `install`, `upgrade`, `rollback`, `template`, `lint` and values files behave as before. What changed is mostly under the hood:

| Area | Helm 3 | Helm 4 |
|---|---|---|
| How objects are applied | Client-side three-way merge | **Server-side apply** available (the API server tracks field ownership, the same mechanism `kubectl apply --server-side` uses) |
| `--wait` | Polls a fixed list of resource kinds | Uses **kstatus**, so it understands readiness of more kinds, including custom resources |
| Plugins | Shell scripts / binaries | New plugin system with **WebAssembly** plugins; post-renderers are plugins now |
| Chart cache, logging | Basic | Content-based local cache, structured (`slog`) logs |

> **Rule:** install Helm 4 on new machines. If your CI still pins Helm 3, move it before November 2026 ends, because it stops getting security patches.

---

## Helm Basics - Working with Existing Charts

### Where charts come from in 2026: classic repos and OCI registries

Charts are published in two ways, and you will meet both:

| | Classic HTTP repository | OCI registry |
|---|---|---|
| What it is | A web server with an `index.yaml` listing every chart | The same registries that store container images (Docker Hub, GHCR, ECR, Quay) |
| How you use it | `helm repo add` once, `helm repo update`, then `repo/chart` | No `repo add`: point straight at `oci://registry/path/chart` |
| Who uses it | Older projects, many community charts | Most new projects (Envoy Gateway, cert-manager, Karpenter, podinfo) |

Throughout this page we use **podinfo**, a small, actively maintained Go web app built for demos (it is what the Flux and Flagger projects test with). It is published both ways, so you can practise each.

> **Why not Bitnami any more?** Older tutorials (including earlier versions of this course) used `bitnami/nginx`. On 28 August 2025 Bitnami cut its free catalogue to a small set of `latest`-only images, moved everything else to an unmaintained `docker.io/bitnamilegacy` archive, and stopped publishing chart updates. Old Bitnami charts still download, but the images they reference no longer exist or get no security fixes. If you inherit a cluster running Bitnami charts, plan a migration (for example, CloudNativePG for PostgreSQL, the project's official chart for Redis/Valkey). See the real failure in the [Helm demo](demo.md#demo-4---using-a-public-chart-podinfo).

### Adding Repositories

```bash
# Add a classic repo (podinfo's own chart repo)
helm repo add podinfo https://stefanprodan.github.io/podinfo

# Add the Prometheus community repo (you will use it on Day 21-style monitoring setups)
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts

# Update repos (like apt update)
helm repo update
HELM_REPO_UPDATE_OUTPUT

# List repos
helm repo list
HELM_REPO_LIST_OUTPUT
```

### Searching for Charts

```bash
# Search in your added repos
helm search repo podinfo
HELM_SEARCH_OUTPUT

# Search on Artifact Hub (the public index of thousands of charts)
helm search hub cert-manager
```

> `helm search` only sees classic repos. For OCI charts, read the project's docs or Artifact Hub, then use `helm show chart oci://...` to inspect one.

### Installing a Chart

```bash
# Basic install from a classic repo
helm install my-web podinfo/podinfo
#            ^^^^^^  ^^^^^^^^^^^^^^^
#            release chart
#            name    name (repo/chart)

# The same chart straight from an OCI registry (no repo add needed)
helm install my-web oci://ghcr.io/stefanprodan/charts/podinfo

# Pin the chart version (always do this outside a sandbox)
helm install my-web podinfo/podinfo --version PODINFO_CHART_VERSION

# Install in a specific namespace
helm install my-web podinfo/podinfo -n web --create-namespace

# Install with custom values
helm install my-web podinfo/podinfo --set replicaCount=3

# Install with a values file
helm install my-web podinfo/podinfo -f my-values.yaml

# See what would be installed (dry run)
helm install my-web podinfo/podinfo --dry-run
```

```bash
# Check the release
helm list
HELM_LIST_OUTPUT
```

### Upgrading a Release

```bash
# Change the number of replicas
helm upgrade my-web podinfo/podinfo --set replicaCount=3

# Upgrade with a values file
helm upgrade my-web podinfo/podinfo -f production-values.yaml

# Check revision history
helm history my-web
HELM_HISTORY2_OUTPUT
```

### Rolling Back

```bash
# Rollback to revision 1
helm rollback my-web 1
# Rollback was a success! Happy Helming!

helm history my-web
HELM_HISTORY3_OUTPUT
```

### Uninstalling a Release

```bash
helm uninstall my-web
# release "my-web" uninstalled
```

---

## Chart Structure - What's Inside?

```
my-chart/
├── Chart.yaml          # Metadata about the chart (name, version, description)
├── values.yaml         # Default configuration values
├── charts/             # Dependencies (sub-charts)
├── templates/          # The actual K8s YAML templates
│   ├── deployment.yaml
│   ├── service.yaml
│   ├── ingress.yaml
│   ├── configmap.yaml
│   ├── _helpers.tpl    # Template helper functions
│   ├── hpa.yaml
│   └── NOTES.txt       # Post-install instructions shown to user
└── .helmignore         # Files to ignore when packaging
```

---

## Creating Your Own Chart

### Step 1: Scaffold a New Chart

```bash
helm create my-webapp
# Creating my-webapp

# This generates the full structure:
ls my-webapp/
# Chart.yaml  charts/  templates/  values.yaml
```

### Step 2: Edit Chart.yaml

```yaml
# my-webapp/Chart.yaml
apiVersion: v2
name: my-webapp
description: A simple web application chart
type: application
version: 0.1.0          # Chart version (change when chart changes)
appVersion: "1.0.0"     # App version (change when your app changes)
```

### Step 3: Edit values.yaml (Default Configuration)

```yaml
# my-webapp/values.yaml
replicaCount: 2

image:
  repository: my-registry/my-webapp
  tag: "1.0.0"
  pullPolicy: IfNotPresent

service:
  type: ClusterIP
  port: 80

ingress:
  enabled: false
  hostname: myapp.example.com

resources:
  limits:
    cpu: 200m
    memory: 256Mi
  requests:
    cpu: 100m
    memory: 128Mi

autoscaling:
  enabled: false
  minReplicas: 2
  maxReplicas: 10
  targetCPUUtilization: 80
```

### Step 4: Create Templates with Go Templating

```yaml
# my-webapp/templates/deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: {{ .Release.Name }}-webapp          # Uses the release name
  labels:
    app: {{ .Release.Name }}
spec:
  replicas: {{ .Values.replicaCount }}       # From values.yaml
  selector:
    matchLabels:
      app: {{ .Release.Name }}
  template:
    metadata:
      labels:
        app: {{ .Release.Name }}
    spec:
      containers:
        - name: webapp
          image: "{{ .Values.image.repository }}:{{ .Values.image.tag }}"
          ports:
            - containerPort: 80
          resources:
            {{- toYaml .Values.resources | nindent 12 }}
```

```yaml
# my-webapp/templates/service.yaml
apiVersion: v1
kind: Service
metadata:
  name: {{ .Release.Name }}-svc
spec:
  type: {{ .Values.service.type }}
  ports:
    - port: {{ .Values.service.port }}
      targetPort: 80
  selector:
    app: {{ .Release.Name }}
```

### Step 5: Template Conditionals

```yaml
# my-webapp/templates/ingress.yaml
{{- if .Values.ingress.enabled }}            # Only create if ingress is enabled
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: {{ .Release.Name }}-ingress
spec:
  rules:
    - host: {{ .Values.ingress.hostname }}
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: {{ .Release.Name }}-svc
                port:
                  number: {{ .Values.service.port }}
{{- end }}
```

### Step 6: Install Your Chart

```bash
# Install with defaults
helm install my-release ./my-webapp

# Install with overrides for production
helm install my-release ./my-webapp \
  --set replicaCount=5 \
  --set image.tag="2.0.0" \
  --set ingress.enabled=true

# Or use a separate values file for each environment
helm install my-release ./my-webapp -f values-production.yaml
```

---

## Helm Templating Quick Reference

```
┌────────────────────── Helm Template Syntax ───────────────────────┐
│                                                                    │
│  {{ .Values.key }}          Access values.yaml                     │
│  {{ .Release.Name }}        Release name (helm install NAME)       │
│  {{ .Release.Namespace }}   Namespace it's installed in            │
│  {{ .Chart.Name }}          Chart name from Chart.yaml             │
│  {{ .Chart.Version }}       Chart version from Chart.yaml          │
│                                                                    │
│  {{- if .Values.ingress.enabled }}                                 │
│    ... create ingress ...                                          │
│  {{- end }}                                                        │
│                                                                    │
│  {{- range .Values.hosts }}                                        │
│    - host: {{ . }}           Loop over a list                      │
│  {{- end }}                                                        │
│                                                                    │
│  {{ .Values.x | default "fallback" }}   Default value              │
│  {{ .Values.x | quote }}                Wrap in quotes             │
│  {{ toYaml .Values.x | nindent 4 }}    Convert to YAML            │
└────────────────────────────────────────────────────────────────────┘
```

---

## Useful Helm Commands

```bash
# Validate your chart
helm lint ./my-webapp
# ==> Linting ./my-webapp
# [INFO] Chart.yaml: icon is recommended
# 1 chart(s) linted, 0 chart(s) failed

# See rendered templates (without installing)
helm template my-release ./my-webapp

# Dry run an install
helm install my-release ./my-webapp --dry-run --debug

# Get the values of a deployed release
helm get values my-release

# Get all info about a release
helm get all my-release

# Package chart for sharing
helm package ./my-webapp
# Successfully packaged chart and saved it to: my-webapp-0.1.0.tgz
```

---

## Popular Helm Charts

These are charts you will use in almost every production cluster:

```
┌──────────────────────────────────────────────────────────────┐
│                    Popular Helm Charts                         │
├─────────────────────┬────────────────────────────────────────┤
│ Chart               │ Purpose                                │
├─────────────────────┼────────────────────────────────────────┤
│ gateway-helm        │ Envoy Gateway (Gateway API, Day 23)    │
│ cert-manager        │ Automatic TLS certificates (Let's      │
│                     │ Encrypt)                                │
│ kube-prometheus-    │ Prometheus + Grafana + Alertmanager     │
│ stack               │ (monitoring & dashboards)               │
│ argo-cd             │ GitOps continuous delivery              │
│ external-dns        │ Automatic DNS record management         │
│ external-secrets    │ Sync secrets from AWS/Vault (Day 10)    │
│ sealed-secrets      │ Encrypted secrets in Git                │
│ metrics-server      │ Resource metrics for HPA                │
│ loki                │ Log aggregation                         │
│ cloudnative-pg      │ PostgreSQL operator (see CRDs page)     │
└─────────────────────┴────────────────────────────────────────┘
```

```bash
# Example: Install Envoy Gateway (a Gateway API implementation, see Day 23)
# Charts can also come from OCI registries - no 'helm repo add' needed
helm install eg oci://docker.io/envoyproxy/gateway-helm \
  --version v1.9.3 \
  --namespace envoy-gateway-system \
  --create-namespace

# Example: Install cert-manager (also published as an OCI chart)
helm install cert-manager oci://quay.io/jetstack/charts/cert-manager \
  --version CERT_MANAGER_VERSION \
  --namespace cert-manager \
  --create-namespace \
  --set crds.enabled=true      # older guides say installCRDs=true; that flag is deprecated
```

---

## Key Takeaways

```
┌─────────────────────────────────────────────────────────────┐
│                      Helm TL;DR                              │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  1. Helm = Package manager for Kubernetes                    │
│                                                              │
│  2. Chart = Package of templated K8s YAML files              │
│                                                              │
│  3. Release = A deployed instance of a chart                 │
│                                                              │
│  4. values.yaml = Configuration that customizes a chart      │
│                                                              │
│  5. Core commands:                                           │
│     helm install   - Deploy a chart                          │
│     helm upgrade   - Update a release                        │
│     helm rollback  - Revert to a previous revision           │
│     helm uninstall - Remove a release                        │
│                                                              │
│  6. Go templating: {{ .Values.key }} accesses values.yaml    │
│                                                              │
│  7. Use --dry-run and helm template to preview changes       │
│                                                              │
│  8. Use helm lint to validate your charts                    │
│                                                              │
│  9. Popular charts: envoy-gateway, cert-manager, prometheus  │
│                                                              │
│ 10. One chart + different values files = multiple envs       │
└─────────────────────────────────────────────────────────────┘
```

---

## Common Mistakes

1. **Confusing chart version with app version.** In `Chart.yaml`, `version` is the *chart's* version (bump it when you change templates); `appVersion` is the *application's* version (your image). They move independently.
2. **Forgetting `helm repo update`.** After `helm repo add`, your local cache may be stale. Run `helm repo update` (the equivalent of `apt update`) before searching or installing, or you'll get old chart versions.
3. **Editing live resources with `kubectl` instead of Helm.** If you `kubectl edit` something Helm manages, the next `helm upgrade` will overwrite your change. Change `values.yaml` (or `--set`) and upgrade instead.
4. **Whitespace/templating errors.** Go templates are picky. Use `{{-` to trim leading whitespace and always preview with `helm template` or `helm install --dry-run --debug` before applying for real.
5. **Hardcoding values into templates.** The whole point is reuse - put anything that differs between environments into `values.yaml` and reference it with `{{ .Values.x }}`, then use per-environment values files.
6. **Not pinning `--version`.** Without it you get whatever chart is newest today, so the same command installs something different next month. Pin chart versions in scripts, CI and GitOps.
7. **Trusting a chart without checking who maintains its images.** A chart is only as healthy as the images it pulls. The 2025 Bitnami change broke thousands of installs overnight: the charts still downloaded, but the images were gone or frozen. Before adopting a chart, check that the project is active and its images get security updates.

## Quick Self-Check

1. In Helm terms, what is the difference between a **chart** and a **release**?
2. Which file holds the default configuration that templates read with `{{ .Values.x }}`?
3. What single command reverts a release to a previous revision?
4. How do you preview the YAML a chart will produce *without* installing it?
5. You need to deploy the same chart to dev and prod with different replica counts. What's the Helm-idiomatic way?

<details>
<summary>Answers</summary>

1. A **chart** is the reusable package/template; a **release** is one deployed, running instance of that chart (you can have many releases from one chart).
2. `values.yaml` (overridable with `--set` or `-f another-values.yaml`).
3. `helm rollback <release> <revision>`.
4. `helm template <release> <chart>` (or `helm install ... --dry-run --debug`).
5. Use one chart with two values files - `helm install ... -f values-dev.yaml` and `-f values-prod.yaml`.

</details>

---

## Summary

- Helm is the **package manager / app store for Kubernetes** - it ends "YAML hell" by packaging templated manifests into reusable **charts**.
- **Chart** = recipe, **Values** = ingredient amounts, **Release** = the cooked meal, **Repository** = the cookbook.
- Core lifecycle: `helm install` -> `helm upgrade` -> `helm rollback` -> `helm uninstall`, with every step tracked as a numbered revision.
- Templates use Go syntax (`{{ .Values.x }}`, `if`, `range`); always preview with `helm template`, `--dry-run`, and validate with `helm lint`.
- One chart + multiple values files = one app, many environments.

**Next up ->** First put this into practice in the [Helm Demo - Build, Deploy, Upgrade, Rollback](demo.md). Then continue to [Day 23 - Gateway API](../day23-gateway-api/notes.md), where you install Envoy Gateway with exactly the OCI chart command shown above.

---

> **Hands-On Demo:** [Helm Demo - Build, Deploy, Upgrade, Rollback](demo.md)

**Previous:** [<-- Day 21 - Monitoring and Logging](../day21-monitoring-logging/notes.md) | **Next:** [Day 23 - Gateway API -->](../day23-gateway-api/notes.md)
