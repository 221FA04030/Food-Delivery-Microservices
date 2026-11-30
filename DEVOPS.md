# SkyDish DevOps: containers, Kubernetes, CI/CD and observability

The SkyDish application (five Node.js microservices and two React frontends) was built by the team listed in [members.md](members.md), originally at [R-Tharanka/Food-Delivery-Microservices](https://github.com/R-Tharanka/Food-Delivery-Microservices). **I built the DevOps layer on top of it**: everything this document describes, apart from the payment service's own Dockerfile and `backend/payment-service/k8s/`, which came from the team.

## Overview

```mermaid
flowchart LR
    Dev[git push to main] --> GA[GitHub Actions<br/>self-hosted runner]
    GA -->|paths-filter: only<br/>changed services| Build[docker build<br/>tag = commit SHA]
    Build --> Hub[(Docker Hub)]
    GA -->|helm upgrade| K8s
    subgraph K8s[Minikube, namespace skydash]
      Ing[NGINX Ingress] --> FE[frontend]
      Ing --> SVC[auth · restaurant · order<br/>delivery · payment]
      HPA[HPA: order, restaurant] -.-> SVC
    end
    Hub --> K8s
    SVC --> DB[(MongoDB Atlas)]
    subgraph Obs[Observability]
      Prom[Prometheus] --> Graf[Grafana]
      Alloy[Grafana Alloy] --> Loki[Loki] --> Graf
    end
    SVC -.->|/metrics via ServiceMonitor| Prom
    K8s -.->|pod logs| Alloy
```

## 1. Containers

- A **Dockerfile for each service**: auth, restaurant, order and delivery backends, the customer frontend and the delivery frontend.
- **[Docker-Compose.yaml](Docker-Compose.yaml)** runs all seven containers on one bridge network (`skydash-network`), each backend reading its own `.env` file.

## 2. Kubernetes manifests ([`k8s/`](k8s/))

A Deployment, Service and ConfigMap per microservice, Deployments and Services for both frontends, and an NGINX Ingress that routes `/` to the frontend and `/api/<service>/...` to each backend.

## 3. Helm chart ([`helm/skydash/`](helm/skydash/))

The manifests above, rewritten as one chart driven by [`values.yaml`](helm/skydash/values.yaml):

| Template | What it renders |
|---|---|
| `deployments.yaml`, `services.yaml`, `configmaps.yaml` | One of each per entry in `services:` (image, tag, replicas, port, ConfigMap and Secret names) |
| `secrets.yaml` | Per-service Secrets, with `MONGO_URI` and `JWT_SECRET` taken from `.Values.secrets`. The repo holds no values; CI supplies them at deploy time |
| `hpa.yaml` | HorizontalPodAutoscalers for `order-service` and `restaurant-service`: 2–5 replicas at 70% CPU |
| `ingress.yaml` | Path-based routing to every service |
| `servicemonitors.yaml` | Prometheus Operator `ServiceMonitor`s that scrape `/metrics` every 15 s |

## 4. CI/CD ([`.github/workflows/cicd.yml`](.github/workflows/cicd.yml))

Runs on every push to `main`, on a **self-hosted Windows runner** that has access to the Minikube cluster:

1. **Detect changes:** `dorny/paths-filter` works out which of the seven services changed.
2. **Build and push** (matrix, one service at a time, skipped if unchanged): `docker build`, image tagged with the **commit SHA**, pushed to Docker Hub.
3. **Inject secrets safely:** `MONGO_URI`, `JWT_SECRET` and `STRIPE_SECRET_KEY` come from **GitHub Actions secrets**. They're written to a temporary Helm values file, and an `if: always()` step deletes it whether the job passes or fails.
4. **Deploy:** `helm upgrade --reuse-values --set services.<svc>.image.tag=<sha>` updates only the service that changed.
5. **Verify:** `kubectl rollout status` fails the job if the new pods don't become ready.

## 5. Observability

- **Metrics:** Prometheus and Grafana come from the kube-prometheus-stack Helm release `monitoring` (`grafana-deployment.yaml` is an export of its Grafana Deployment). The chart's ServiceMonitors point Prometheus at each backend.
- **Logs:** Grafana Alloy ([`helm/loki/alloy-values.yaml`](helm/loki/alloy-values.yaml)) discovers pods through the Kubernetes API, labels log lines with namespace, pod, container and app, and ships them to Loki for querying in Grafana.

## Deploying it yourself

```bash
minikube start
minikube addons enable ingress
minikube addons enable metrics-server

helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm install monitoring prometheus-community/kube-prometheus-stack -n monitoring --create-namespace

# secrets.local.yaml is git-ignored; put real values only there:
#   secrets:
#     mongoUri: "..."
#     jwtSecret: "..."
#     stripeSecretKey: "..."
helm install skydash ./helm/skydash -n skydash --create-namespace -f secrets.local.yaml
kubectl get pods,svc,ingress,hpa -n skydash
```

## Known gaps

- **Only `auth-service` exposes `/metrics`** (via `prom-client`). The other four ServiceMonitors are ready, but those services need the same few lines added before Prometheus has anything to scrape.
- **The pipeline deploys only to local Minikube** through a self-hosted runner. There are no staging or production environments and no deployment approvals.
- **No tests run in CI.** The pipeline builds and deploys but doesn't run any test step first.
- **Several images still use `latest` tags in `values.yaml`.** CI overrides the tag on deploy, but a fresh `helm install` pulls whatever `latest` is.
- **Image names are inconsistent:** Compose uses `deliver-frontend-service`, while the chart and CI use `delivery-frontend-service`.
