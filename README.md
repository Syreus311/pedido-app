# Pedido App — GitOps Deployment with Helm + ArgoCD

Order management system deployed on Kubernetes using Helm charts and ArgoCD for continuous delivery.

---

## Project Structure

```
k8s test/
├── backend/                          # Spring Boot REST API (Java 17)
├── frontend/                         # React + Vite frontend (nginx)
├── charts/
│   └── pedido-app/                   # Root Helm chart
│       ├── Chart.yaml
│       ├── values.yaml               # Default values
│       ├── values-dev.yaml           # Dev environment overrides
│       ├── values-prod.yaml          # Prod environment overrides
│       └── charts/
│           ├── backend/              # Backend subchart
│           ├── frontend/             # Frontend subchart
│           └── db/                   # PostgreSQL (Bitnami dependency)
└── environments/
    ├── dev/application.yaml          # ArgoCD Application for dev
    └── prod/application.yaml         # ArgoCD Application for prod
```

---

## Application

| Component | Technology | Port |
|---|---|---|
| Backend | Spring Boot 3 + JPA | 8080 |
| Frontend | React/Vite + nginx | 80 |
| Database | PostgreSQL 18 (Bitnami) | 5432 |

### API Endpoints
- `GET  /api/pedidos` — list all orders
- `POST /api/pedidos` — create an order
- `GET  /api/pedidos/{id}` — get order by id
- `PUT  /api/pedidos/{id}` — update order
- `DELETE /api/pedidos/{id}` — delete order

---

## Prerequisites

- [Docker](https://docs.docker.com/get-docker/)
- [minikube](https://minikube.sigs.k8s.io/docs/start/)
- [kubectl](https://kubernetes.io/docs/tasks/tools/)
- [Helm](https://helm.sh/docs/intro/install/)
- [ArgoCD CLI](https://argo-cd.readthedocs.io/en/stable/cli_installation/)

---

## Local Setup

### 1. Start the cluster

```bash
# Start minikube (requires Docker running)
minikube start --driver=docker --cpus=2 --memory=3500

# Enable required addons
minikube addons enable ingress
minikube addons enable metrics-server
```

### 2. Build Docker images inside minikube

```bash
# Point Docker CLI to minikube's daemon
eval $(minikube docker-env)

# Build images
docker build -t pedido-backend:1.0 ./backend
docker build -t pedido-frontend:1.0 ./frontend
```

### 3. Add Bitnami Helm repository

```bash
helm repo add bitnami https://charts.bitnami.com/bitnami
helm repo update
```

### 4. Update chart dependencies

```bash
cd charts/pedido-app/charts/db
helm dependency update
```

---

## Manual Deploy with Helm

```bash
# Create namespace
kubectl create namespace pedido-dev

# Install
helm install pedido-app ./charts/pedido-app \
  -f ./charts/pedido-app/values.yaml \
  -f ./charts/pedido-app/values-dev.yaml \
  -n pedido-dev

# Upgrade after changes
helm upgrade pedido-app ./charts/pedido-app \
  -f ./charts/pedido-app/values.yaml \
  -f ./charts/pedido-app/values-dev.yaml \
  -n pedido-dev

# Uninstall
helm uninstall pedido-app -n pedido-dev
```

---

## ArgoCD Setup

### 1. Install ArgoCD

```bash
kubectl create namespace argocd
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml

# Wait for pods to be ready
kubectl wait --for=condition=Ready pods --all -n argocd --timeout=120s
```

### 2. Log in via CLI

```bash
# Get initial admin password
kubectl -n argocd get secret argocd-initial-admin-secret \
  -o jsonpath="{.data.password}" | base64 -d && echo

# Port-forward ArgoCD server
kubectl port-forward svc/argocd-server -n argocd 8080:443 &

# Login
argocd login localhost:8080 --username admin --insecure
```

### 3. Expose your Git repository

ArgoCD needs a reachable Git URL. For local testing, use `git daemon`:

```bash
# Create a bare repo
mkdir -p /tmp/gitrepos/pedido-app
git init --bare /tmp/gitrepos/pedido-app

# Push to it
git remote add local /tmp/gitrepos/pedido-app
git push local master

# Serve it
touch /tmp/gitrepos/pedido-app/git-daemon-export-ok
git daemon --reuseaddr --base-path=/tmp/gitrepos --export-all --port=9418 &
```

For a real environment, replace the `repoURL` in the `application.yaml` files with your GitHub repository URL.

### 4. Apply ArgoCD Applications

```bash
kubectl apply -f environments/dev/application.yaml
kubectl apply -f environments/prod/application.yaml
```

### 5. Check sync status

```bash
argocd app list
argocd app get pedido-app-dev
```

### How auto-sync works

Once applied, ArgoCD polls the Git repository every 3 minutes. Any change pushed to the repo is automatically applied to the cluster — no manual `helm upgrade` needed.

To trigger an immediate sync:
```bash
argocd app sync pedido-app-dev
```

---

## Horizontal Pod Autoscaler (HPA)

The backend Deployment is configured with an HPA that automatically scales pods based on CPU usage.

| Setting | Dev | Prod |
|---|---|---|
| Min replicas | 1 | 2 |
| Max replicas | 3 | 6 |
| CPU threshold | 70% | 60% |

### How it works

1. The metrics-server addon collects CPU usage from each pod
2. When average CPU across all backend pods exceeds the threshold, HPA adds more replicas
3. When load decreases, HPA scales back down after a ~5 minute cooldown

### Verify HPA is active

```bash
kubectl get hpa -n pedido-dev
```

### Simulate load to trigger scaling

```bash
kubectl run load-generator --image=busybox --restart=Never -n pedido-dev -- \
  /bin/sh -c "while true; do wget -q -O- http://pedido-app-backend:8080/api/pedidos; done"

# Watch HPA react in real time
kubectl get hpa pedido-app-backend-hpa -n pedido-dev -w

# Stop load
kubectl delete pod load-generator -n pedido-dev
```

---

## Access Endpoints

```bash
# Run minikube tunnel to expose ingress
minikube tunnel

# Then access:
# Frontend:  http://pedido-app-dev.local
# Backend:   http://pedido-app-dev.local/api/pedidos
```

Or use port-forward for quick testing:

```bash
kubectl port-forward svc/pedido-app-backend 8080:8080 -n pedido-dev
curl http://localhost:8080/api/pedidos
```

---

## Environment Configuration

Values are layered: `values.yaml` provides defaults, environment files override them.

| File | Purpose |
|---|---|
| `values.yaml` | Base defaults (image, ports, DB credentials) |
| `values-dev.yaml` | Dev overrides (lower resources, dev host) |
| `values-prod.yaml` | Prod overrides (more replicas, higher resources) |

To change the backend image tag across all environments, edit `values.yaml`:
```yaml
backend:
  image:
    tag: "2.0"
```
Commit and push — ArgoCD will roll out the new version automatically.
