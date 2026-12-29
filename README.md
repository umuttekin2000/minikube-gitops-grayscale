# Minikube GitOps Grayscale

A production-style local Kubernetes & GitOps learning platform built around the **StartBootstrap Grayscale** theme. The project runs on **Windows 11 + Docker Desktop + Minikube (Docker driver)** and combines multi-stage containerization, automated local testing, GitHub Actions CI/CD, ArgoCD GitOps synchronization, and Prometheus/Grafana observability — without hardcoding secrets in YAML manifests.

---

## Architecture & Workflow

```text
Developer Push (main)
  └─> GitHub Actions (.github/workflows/ci.yml)
        ├─> Build multi-stage Docker image (Node 22 -> Nginx 1.27)
        ├─> Push image to GitHub Container Registry (GHCR)
        └─> Update image tag in k8s/overlays/dev/kustomization.yaml ([skip ci])
              └─> ArgoCD detects Git drift and syncs to Minikube (auto-prune & self-heal)
                    └─> Prometheus scrapes metrics & evaluates alerts -> Grafana visualizes dashboards
```

---

## Project Structure

```text
minikube-gitops-grayscale/
├── .github/
│   └── workflows/
│       └── ci.yml                        # Builds/pushes GHCR image & bumps Kustomize tag on push
├── app/
│   ├── Dockerfile                        # Multi-stage build: Node 22 builder -> Nginx 1.27 runtime
│   ├── nginx.conf                        # Listens on 8080, serves /healthz & SPA fallback
│   └── src/                              # StartBootstrap Grayscale source (pug/scss/js/scripts)
├── argocd/
│   └── app-grayscale-dev.yaml            # ArgoCD Application (watches k8s/overlays/dev on main)
├── k8s/
│   ├── base/
│   │   ├── deployment.yaml               # Hardened pod spec (non-root, readOnlyRootFilesystem, probes)
│   │   ├── ingress.yaml                  # Ingress rule for grayscale.local
│   │   ├── kustomization.yaml            # Base Kustomize resources
│   │   ├── namespace.yaml                # web-grayscale namespace
│   │   └── service.yaml                  # ClusterIP service (80 -> 8080)
│   └── overlays/
│       └── dev/
│           └── kustomization.yaml        # Dev overlay with automated image tag updates
├── monitoring/
│   ├── alerts.yaml                       # PrometheusRule (OOMKilled & high pod restarts)
│   └── values-minikube.yaml              # RAM-tuned kube-prometheus-stack values (uses existingSecret)
├── .dockerignore                         # Keeps Docker build context clean and minimal
├── .env.example                          # Template for local configuration (safe to commit)
├── .gitignore                            # Prevents committing .env, node_modules, archives
├── docker-compose.test.yml               # Local build, healthcheck, smoke & blackbox tests
└── README.md                             # Project documentation
```

---

## Prerequisites (Windows 11)

* **Docker Desktop** (running with WSL 2 backend)
* **Minikube** (`minikube`)
* **kubectl**
* **Helm** (`helm`)
* **Git**

---

## 1. Environment Configuration (No Hardcoded Secrets)

Passwords and tokens are **never** committed to YAML manifests. Local values live in `.env`, and Kubernetes credentials are injected via `Secret` objects.

```powershell
Copy-Item .env.example .env
# Edit .env with your own local values (do NOT commit .env)
```

---

## 2. Local Testing with Docker Compose

Verify the multi-stage build, `/healthz` endpoint, HTML response, fallback route, and burst requests before pushing to Git or deploying to Kubernetes.

```powershell
# Build and start the web container
docker compose -f docker-compose.test.yml up -d --build web

# Check status (should become Up / healthy)
docker compose -f docker-compose.test.yml ps

# Verify health endpoint
curl.exe -fsS http://localhost:8080/healthz

# Run smoke test (health + headers + HTML check)
docker compose -f docker-compose.test.yml --profile test run --rm smoke

# Run blackbox test (SPA fallback + 50 sequential health requests)
docker compose -f docker-compose.test.yml --profile full run --rm blackbox

# Debug Nginx config if needed
docker compose -f docker-compose.test.yml run --rm --entrypoint nginx web -t

# Tear down test containers
docker compose -f docker-compose.test.yml down
```

---

## 3. Start Minikube (Docker Driver)

```powershell
# Start Minikube as a container inside Docker Desktop
minikube start --driver=docker --cpus=4 --memory=6144m

# Enable Ingress addon
minikube addons enable ingress

# Verify cluster health
minikube status
kubectl cluster-info
kubectl get nodes -o wide
kubectl get pods -A
```

---

## 4. Monitoring Setup (Prometheus & Grafana via Helm)

Grafana credentials are supplied through a Kubernetes `Secret` (`grafana-admin-secret`), referenced by `existingSecret` in `monitoring/values-minikube.yaml`.

```powershell
# Create monitoring namespace
kubectl create namespace monitoring --dry-run=client -o yaml | kubectl apply -f -

# Create Grafana admin secret (replace with your own strong password)
kubectl create secret generic grafana-admin-secret `
  -n monitoring `
  --from-literal=admin-user=admin `
  --from-literal=admin-password="YourStrongPasswordHere!" `
  --dry-run=client -o yaml | kubectl apply -f -

# Add Helm repo and install kube-prometheus-stack
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update

helm upgrade --install kube-prometheus-stack prometheus-community/kube-prometheus-stack `
  -n monitoring `
  -f .\monitoring\values-minikube.yaml

# Apply custom alert rules (OOMKilled & high pod restarts)
kubectl apply -f .\monitoring\alerts.yaml

# Verify monitoring pods and rules
kubectl get pods -n monitoring
kubectl get prometheusrules -n monitoring
```

### Access Grafana

```powershell
kubectl port-forward -n monitoring svc/kube-prometheus-stack-grafana 3000:80
```

Open `http://localhost:3000` and log in with `admin` and the password stored in `grafana-admin-secret`.

### Useful PromQL Queries (Grafana Explore)

* **Pod restarts (15m):**

  ```promql
  increase(kube_pod_container_status_restarts_total{namespace="web-grayscale"}[15m])
  ```
* **OOMKilled events:**

  ```promql
  kube_pod_container_status_last_terminated_reason{namespace="web-grayscale",reason="OOMKilled"}
  ```
* **Memory working set:**

  ```promql
  container_memory_working_set_bytes{namespace="web-grayscale",container="web"}
  ```

---

## 5. GitOps Setup (ArgoCD)

ArgoCD treats the Git repository (`main` branch, `k8s/overlays/dev`) as the single source of truth. With `prune: true` and `selfHeal: true`, any manual drift in the cluster is automatically reverted to match Git.

```powershell
# Install ArgoCD
kubectl create namespace argocd --dry-run=client -o yaml | kubectl apply -f -
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
kubectl wait --for=condition=available --timeout=300s deployment/argocd-server -n argocd

# Register the Grayscale application
kubectl apply -f .\argocd\app-grayscale-dev.yaml

# Check sync status
kubectl get applications -n argocd
```

### Access ArgoCD UI

```powershell
kubectl port-forward -n argocd svc/argocd-server 8081:443
```

Open `https://localhost:8081`.

---

## 6. Pushing Changes & CI/CD Flow

Once the GitHub repository is created and connected as `origin`, every push to `main` triggers `.github/workflows/ci.yml`:

```powershell
# Double-check that .env and secrets are NOT staged
git status

git add .
git commit -m "feat: configure gitops, security hardening, and monitoring"
git push origin main
```

1. GitHub Actions builds and pushes the new Docker image to GHCR.
2. It commits the updated image tag to `k8s/overlays/dev/kustomization.yaml` with `[skip ci]`.
3. ArgoCD detects the new commit and rolls out the updated pods in Minikube.

---

## 7. Resiliency Test (Pod Self-Healing) & Site Access

```powershell
# Watch pods in real time (Terminal 1)
kubectl get pods -n web-grayscale -w

# Delete a running pod to confirm immediate replacement (Terminal 2)
kubectl get pods -n web-grayscale
kubectl delete pod -n web-grayscale <pod-name>
kubectl get events -n web-grayscale --sort-by=.lastTimestamp | Select-Object -Last 10
```

Because `deployment.yaml` maintains `replicas: 2`, Kubernetes immediately creates a replacement pod whenever one is deleted or crashes.

### Access the Deployed Site Locally

```powershell
kubectl port-forward -n web-grayscale svc/grayscale-web 8080:80
```

Open `http://localhost:8080` or check `http://localhost:8080/healthz`.

---

## Security Highlights

* **No plaintext secrets in Git:** `.env` is ignored; Grafana uses `existingSecret`.
* **Hardened Kubernetes Deployment:** Runs as non-root (`runAsNonRoot: true`), `readOnlyRootFilesystem: true`, `allowPrivilegeEscalation: false`, `capabilities.drop: ["ALL"]`, `seccompProfile: RuntimeDefault`, with writable `emptyDir` mounts only for `/var/cache/nginx` and `/var/run`.
* **Minimal runtime image:** Node.js and build tooling stay in the builder stage; only Nginx and compiled static assets ship in the final image.