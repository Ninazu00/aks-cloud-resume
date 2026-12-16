# Cloud Resume — AKS Deployment

A full-stack resume site deployed on Azure Kubernetes Service, built as a cloud/cloud security portfolio project. Live production hosting at [mohamedayman.work](https://mohamedayman.work) was later migrated to lightweight Azure Container Apps ([`aca-cloud-resume`](https://github.com/Ninazu00/aca-cloud-resume)), while this repository preserves the full AKS security architecture and manifests.

---

## Architecture

```
Internet → Azure Load Balancer → NGINX Ingress (TLS) → Backend Service (ClusterIP)
                                                               │
                                                    Node.js Deployment (3 pods)
                                                               │
                                                    PostgreSQL Service (Headless)
                                                               │
                                                    PostgreSQL StatefulSet
                                                               │
                                                    PersistentVolumeClaim (1Gi)
```

| Layer | Technology |
|---|---|
| Frontend | HTML, CSS, JavaScript |
| Backend | Node.js, Express |
| Database | PostgreSQL 16 (StatefulSet) |
| Orchestration | Kubernetes (AKS) |
| Ingress | NGINX Ingress Controller |
| TLS | cert-manager + Let's Encrypt |
| Registry | Azure Container Registry |
| CI/CD | GitHub Actions |
| Security Scanning | Trivy (image vulnerability scanning) |
| Network Security | Kubernetes NetworkPolicies (micro-segmentation) |
| Secrets Management | Azure Key Vault + Secrets Store CSI Driver (OIDC Workload Identity) |
| Observability | Prometheus + Grafana (kube-prometheus-stack) |

---

## Features

- **Visitor counter** — records each visit to PostgreSQL and displays a live count
- **Rate limiting** — per-IP rate limiting via NGINX ingress annotations (`limit-rps: "10"`, `limit-burst-multiplier: "5"`, `limit-connections: "10"` on `/`) and `express-rate-limit` (`1 req/min` per client IP on `POST /api/visit` with `trust proxy: 1`)
- **HTTPS** — TLS automatically provisioned and renewed by cert-manager
- **3 backend replicas** — load balanced behind the NGINX ingress
- **Readiness probes** — traffic only routed to pods that have responded healthy via PostgreSQL (`GET /api/visits`)
- **CI/CD pipeline** — automated test, Trivy scan, ACR push, and AKS rollout on `main`
- **Network micro-segmentation** — NetworkPolicies enforce default-deny with least-privilege pod-to-pod communication
- **Observability stack** — Prometheus scrapes metrics cluster-wide; Grafana exposed pre-built Kubernetes dashboards at `grafana.k8.mohamedayman.work` while the AKS cluster was live (before migrating production hosting to ACA)

---

## Key Design Decisions

**Self-managed PostgreSQL over a managed service** — deliberately chosen to demonstrate stateful workload management using StatefulSets and PersistentVolumeClaims rather than offloading to Azure Database or CosmosDB.

**Headless Service for PostgreSQL** — uses `clusterIP: None` to give each pod a stable DNS entry (`postgres-0.postgres.resume.svc.cluster.local`), which is the correct pattern for StatefulSets.

**Secrets managed by Azure Key Vault via direct `tmpfs` CSI mounts (no etcd Secrets)** — no static credentials are committed to Git or stored as Kubernetes `Secret` objects in etcd. Dedicated per-workload ServiceAccounts (`backend-sa` and `postgres-sa`) authenticate via Entra Workload Identity (OIDC), and separate `SecretProviderClass` resources (`azure-keyvault-backend` and `azure-keyvault-postgres`) mount only each workload's required secrets into an in-memory `tmpfs` volume at `/mnt/secrets` with `secretObjects` disabled. The Node.js backend reads `DATABASE_URL_FILE` (`/mnt/secrets/DATABASE-URL`), and PostgreSQL reads `POSTGRES_*_FILE` (`/mnt/secrets/POSTGRES-*`).

**Network micro-segmentation via NetworkPolicies** — a `deny-all` default policy blocks all pod-to-pod traffic in the `resume` namespace. Explicit allow policies then permit only the necessary paths: ingress controller → backend (ingress), backend → postgres on port 5432 (egress), and backend → kube-dns on UDP 53 for service discovery. This enforces least-privilege at the network layer — a compromised backend pod cannot reach anything beyond postgres. **Note that the network policy enforcer (Azure or Calico) must be explicitly enabled during cluster creation (`--network-plugin azure --network-policy calico`).**

**Defence-in-depth rate limiting** — NGINX ingress enforces cluster-edge limits across `/` (`limit-rps: "10"`, `limit-burst-multiplier: "5"`, `limit-connections: "10"`), while `backend/server.js` sets `app.set('trust proxy', 1)` so `express-rate-limit` enforces `1 req/min` on `POST /api/visit` against the forwarded client IP rather than the ingress controller pod IP.

---

## Project Structure

```
aks-cloud-resume/
├── .github/
│   └── workflows/
│       ├── CI.yaml
│       └── CD.yaml
├── backend/
│   ├── server.js                  # Express API + static file serving + DATABASE_URL_FILE loader
│   ├── package.json
│   └── tests/api.test.js
├── frontend/
│   ├── index.html
│   ├── css/styles.css
│   ├── images/favicon.png
│   └── js/main.js                 # Calls /api/visit, falls back to /api/visits if rate limited
├── db/
│   └── init.sql
├── k8s/
│   ├── namespace.yaml
│   ├── serviceaccount.yaml        # Workload Identity ServiceAccounts (backend-sa, postgres-sa)
│   ├── secretproviderclass.yaml   # Split SecretProviderClasses (backend & postgres, no secretObjects)
│   ├── secret.yaml                # Optional local Minikube override only (gitignored)
│   ├── configmap.yaml             # Generated from db/init.sql
│   ├── postgres-statefulset.yaml
│   ├── postgres-service.yaml
│   ├── backend-deployment.yaml
│   ├── backend-service.yaml
│   ├── clusterissuer.yaml
│   ├── ingress.yaml
│   ├── networkpolicy.yaml
│   └── monitoring-values.yaml     # Helm values for kube-prometheus-stack
├── Dockerfile
└── Docker-compose.yaml
```

---

## Local Development

Local development uses `Docker-compose.yaml` + `.env` via the `DATABASE_URL` environment variable fallback in `backend/server.js`:

```bash
cp .env.example .env
docker compose -f Docker-compose.yaml up --build
# Available at http://localhost:3001
```

## Minikube

Because the AKS `k8s/` manifests mount secrets directly from Azure Key Vault via the Secrets Store CSI Driver and Workload Identity, local Minikube validation requires overriding those mounts with a local `k8s/secret.yaml` (gitignored) or env-var configuration (`DATABASE_URL` / `POSTGRES_*`) instead of `secretproviderclass.yaml`:

```bash
minikube start
minikube addons enable ingress
minikube docker-env --shell powershell | Invoke-Expression
docker build -t resume-backend:latest .

kubectl apply -f k8s/namespace.yaml
kubectl apply -f k8s/secret.yaml   # local Minikube override only

kubectl create configmap postgres-init \
  --from-file=init.sql=./db/init.sql \
  --namespace=resume \
  --dry-run=client -o yaml > k8s/configmap.yaml
kubectl apply -f k8s/configmap.yaml

kubectl apply -f k8s/postgres-service.yaml
kubectl apply -f k8s/backend-service.yaml
# Apply locally adapted Deployment/StatefulSet using secret.yaml env vars, plus ingress.yaml
kubectl apply -f k8s/ingress.yaml

minikube tunnel
# Available at http://127.0.0.1
```

## AKS

Provision the cluster with OIDC issuer, Workload Identity, the Azure Key Vault Secrets Store CSI Driver add-on, and Calico network policy enforcement enabled:

```bash
az group create --name resume-rg --location <region>
az aks create --resource-group resume-rg --name resume-aks \
  --node-count 1 --node-vm-size Standard_B2s_v2 --generate-ssh-keys \
  --enable-oidc-issuer --enable-workload-identity \
  --enable-addons azure-keyvault-secrets-provider \
  --network-plugin azure --network-policy calico
az aks get-credentials --resource-group resume-rg --name resume-aks

# Retrieve the cluster OIDC issuer URL and bind federated identity credentials
OIDC_ISSUER=$(az aks show --resource-group resume-rg --name resume-aks --query "oidcIssuerProfile.issuerUrl" -o tsv)

az identity federated-credential create \
  --name backend-fed-id --identity-name <backend-uami-name> --resource-group resume-rg \
  --issuer "$OIDC_ISSUER" --subject "system:serviceaccount:resume:backend-sa" \
  --audience api://AzureADTokenExchange

az identity federated-credential create \
  --name postgres-fed-id --identity-name <postgres-uami-name> --resource-group resume-rg \
  --issuer "$OIDC_ISSUER" --subject "system:serviceaccount:resume:postgres-sa" \
  --audience api://AzureADTokenExchange

az acr create --resource-group resume-rg --name <registry-name> --sku Basic
az acr login --name <registry-name>
docker build -t <registry-name>.azurecr.io/resume-backend:latest .
docker push <registry-name>.azurecr.io/resume-backend:latest

kubectl apply -f https://github.com/cert-manager/cert-manager/releases/latest/download/cert-manager.yaml
kubectl apply -f k8s/
```

---

## Secrets Management

Secrets are stored in Azure Key Vault (`mohamedayman-kv`) and injected into pods at startup via the Secrets Store CSI Driver into an ephemeral `tmpfs` mount — **no credentials are stored in Git or persisted as Kubernetes `Secret` objects in etcd.**

**How it works (least privilege + no `secretObjects`):**
- Two dedicated ServiceAccounts (`backend-sa` and `postgres-sa` in `k8s/serviceaccount.yaml`) map to separate user-assigned managed identities annotated with `azure.workload.identity/client-id` and labeled `azure.workload.identity/use: "true"` on their pods.
- Two separate `SecretProviderClass` resources (`k8s/secretproviderclass.yaml`) enforce secret scoping without creating Kubernetes `Secret` objects:
  - `azure-keyvault-backend` → fetches **only** `DATABASE-URL` for `backend-sa`; `backend/server.js` reads it from `DATABASE_URL_FILE=/mnt/secrets/DATABASE-URL`.
  - `azure-keyvault-postgres` → fetches **only** `POSTGRES-USER`, `POSTGRES-PASSWORD`, and `POSTGRES-DB` for `postgres-sa`; `postgres:16` reads them natively via `POSTGRES_*_FILE` from `/mnt/secrets/`.

**Authentication — Entra Workload Identity (OIDC):** The managed identities never use client secrets or passwords. Kubelet injects a projected ServiceAccount OIDC token, and Azure AD / Entra ID validates it against each identity's federated credential (`system:serviceaccount:resume:backend-sa` and `system:serviceaccount:resume:postgres-sa`) before issuing short-lived Key Vault access tokens.

---

## Network Security

Three NetworkPolicies (`k8s/networkpolicy.yaml`) enforce micro-segmentation across the `resume` namespace:

**`deny-all`** — selects all pods with an empty `podSelector: {}` and declares both `Ingress` and `Egress` policy types with no rules. This is the default-deny baseline — nothing is permitted unless an explicit allow policy exists.

**`allow-backend`** — applied to `app: backend` pods:
- Ingress: permits traffic from the `ingress-nginx` namespace only (the NGINX ingress controller)
- Egress: permits TCP 5432 to `app: postgres` pods, and UDP 53 to `kube-system` for DNS resolution

**`allow-postgres`** — applied to `app: postgres` pods:
- Ingress: permits TCP 5432 from `app: backend` pods only
- No egress policy declared — response traffic is automatically permitted as it is stateful (connection tracking handles replies)

The result: a compromised backend pod can reach postgres and nothing else. A compromised postgres pod cannot initiate any connections at all.

---

## Observability

The monitoring stack is deployed via the `kube-prometheus-stack` Helm chart into a dedicated `monitoring` namespace, keeping it cleanly separated from application workloads.

**Components:**

- **Prometheus** — scrapes metrics from all pods, nodes, and Kubernetes components on a continuous schedule. Configured with a 7-day retention window and a 1Gi persistent volume so metrics survive pod restarts.
- **kube-state-metrics** — exposes Kubernetes object state as metrics (deployment replica counts, pod phases, resource requests/limits). This is what powers the "is my deployment healthy?" dashboards.
- **node-exporter** — runs as a DaemonSet (one pod per node) and exposes OS-level metrics: CPU, memory, disk I/O, and network throughput.
- **Grafana** — visualises all of the above via pre-built Kubernetes dashboards. Exposed at `grafana.k8.mohamedayman.work` with TLS provisioned by cert-manager while the AKS cluster was live (prior to the production migration to ACA).

**Deployment:**

```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update
kubectl create namespace monitoring

helm install monitoring prometheus-community/kube-prometheus-stack \
  --namespace monitoring \
  --values k8s/monitoring-values.yaml \
  --set grafana.adminPassword="<your-password>"
```

The `adminPassword` field is intentionally omitted from `k8s/monitoring-values.yaml` and passed at install time via `--set` so no credentials or placeholders are stored in the repository.

**Grafana ingress** is configured identically to the main site — NGINX ingress class, TLS via `letsencrypt-prod`, and an SSL redirect.

**Alertmanager is disabled** — alert routing (PagerDuty, Slack, email) is out of scope for this project and would add resource overhead without benefit.

---

## CI/CD Pipeline

Two GitHub Actions workflows handle the full delivery lifecycle:

**CI** (`.github/workflows/CI.yaml`) — runs on every push touching `backend/**`, `frontend/**`, or `Dockerfile`:
- `npm audit --audit-level=high` — fails on high/critical dependency vulnerabilities
- `npm ci` — deterministic dependency install
- `npm test` — runs the Jest test suite (`backend/tests/api.test.js`)

**CD** (`.github/workflows/CD.yaml`) — triggered manually via `workflow_dispatch` (switched from automatic deploys after migrating live hosting to ACA):
1. Logs into Azure via `secrets.AZURE_CREDENTIALS` (`azure/login@v1` — distinct from AKS Workload Identity OIDC used at cluster runtime) and authenticates to ACR
2. Builds the Docker image tagged with the commit SHA
3. **Trivy scan** — scans the image for `HIGH,CRITICAL` CVEs with `ignore-unfixed: true`, blocking the push if any **fixable** HIGH or CRITICAL vulnerabilities are found (ignoring unfixed upstream CVEs)
4. Pushes the image to ACR
5. Sets AKS context and updates the `backend` deployment with the new image tag
6. Verifies the rollout completes successfully

---

## Security

- Secrets sourced from Azure Key Vault via Secrets Store CSI Driver directly into `tmpfs` mounts (`/mnt/secrets`) with `secretObjects` disabled — zero static credentials in Git and zero Kubernetes `Secret` objects in etcd
- Per-workload Entra Workload Identity (OIDC) via `backend-sa` and `postgres-sa` ServiceAccounts + scoped `SecretProviderClass`es — no client secrets or passwords in the cluster
- Non-root container (`USER node` in Dockerfile) with `npm`/`npx`/`corepack` stripped from the runtime image
- `npm ci` for deterministic, locked dependency installs and `npm audit --audit-level=high` in CI
- Trivy image scan blocks deployment on fixable HIGH/CRITICAL CVEs (`ignore-unfixed: true`)
- Rate limiting at both network edge (NGINX ingress annotations) and application layer (`express-rate-limit` with `trust proxy: 1`)
- NetworkPolicies enforce default-deny with least-privilege allow rules per pod
- HTTP → HTTPS redirect enforced at ingress

---

## Roadmap

- [x] GitHub Actions CI/CD with security scanning (Trivy)
- [x] Azure Key Vault via Secrets Store CSI Driver (direct `tmpfs` mount, per-workload ServiceAccounts)
- [x] Kubernetes NetworkPolicies
- [x] Ingress + application rate limiting as defence-in-depth
- [x] Prometheus + Grafana observability stack (kube-prometheus-stack)
