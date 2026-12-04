# ☁️ CloudOps Dashboard

> A cloud-native DevOps showcase demonstrating containerization, Kubernetes orchestration, CI/CD automation, security scanning, and production-style deployment practices.

[![CI/CD](https://img.shields.io/badge/CI%2FCD-GitHub%20Actions-blue)](../../actions)
[![Kubernetes](https://img.shields.io/badge/Kubernetes-k3s-326CE5)](https://kubernetes.io/)
[![Security](https://img.shields.io/badge/Security-Trivy%20%7C%20Gitleaks-red)](https://github.com/n00shy/cloudops-dashboard)

## 🎯 What this project demonstrates

This project goes beyond building an application: it focuses on how an application is **packaged, secured, automated, deployed, and operated**.

- Containerized frontend, backend, and database
- Docker Compose for local development
- Kubernetes deployment on Civo k3s
- Traefik Ingress for application routing
- GitHub Actions CI/CD automation
- Docker image publishing
- Gitleaks secret detection
- Trivy container vulnerability reports (non-blocking)
- Kubernetes configuration with ConfigMaps and Secrets
- Persistent storage for PostgreSQL
- Rollout and deployment verification

## 🏗️ Architecture

```text
GitHub → GitHub Actions (Gitleaks → Build → Push → Trivy) → Docker Hub
                                                              │
                                                              ▼
                                                      Civo k3s Cluster
                                                       Traefik Ingress
                                                      │               │
                                               React + Nginx    Spring Boot API → PostgreSQL
```

> **Current limitations:** `/api/metrics` returns sample values. The Users page has no backend endpoint yet. The pipeline runs no tests.

## 🧰 Tech Stack

| Area | Technologies |
|---|---|
| Frontend | React, Vite, Tailwind CSS, Nginx |
| Backend | Java, Spring Boot, Spring Data JPA, Maven |
| Database | PostgreSQL |
| Containers | Docker, Docker Compose |
| Orchestration | Kubernetes, k3s |
| Ingress | Traefik |
| CI/CD | GitHub Actions |
| Registry | Docker Hub |
| Security | Gitleaks, Trivy |
| Cloud | Civo Cloud |

## 📂 Repository Structure

```text
cloudops-dashboard/
├── backend/
├── frontend/
├── k8s/
├── .github/
│   └── workflows/
│       └── docker-image.yml
├── docker-compose.yml
└── README.md
```

## 🚀 Run locally

```bash
git clone https://github.com/n00shy/cloudops-dashboard.git
cd cloudops-dashboard
# create .env first (see below)
docker compose up --build
```

Create a local `.env` (never commit it) with: `POSTGRES_DB`, `POSTGRES_USER`, `POSTGRES_PASSWORD`, `APP_PORT`, `FRONTEND_PORT`, `SPRING_DATASOURCE_URL` (`jdbc:postgresql://postgres:5432/<db>`), `SPRING_DATASOURCE_USERNAME`, `SPRING_DATASOURCE_PASSWORD`.

The Compose frontend does not proxy `/api`, so dashboard API calls only work behind the Kubernetes Ingress.

## ☸️ Kubernetes deployment

The Kubernetes manifests are under `k8s/`.

```bash
kubectl apply -f k8s/namespace.yml
# Secret is not in the repository; use your own password for both keys
kubectl create secret generic cloudops-secret -n cloudops \
  --from-literal=POSTGRES_PASSWORD='<password>' \
  --from-literal=SPRING_DATASOURCE_PASSWORD='<password>'
kubectl apply -f k8s/
kubectl get pods -n cloudops
kubectl get svc -n cloudops
kubectl get ingress -n cloudops
```

The deployment uses Kubernetes Services, ConfigMaps, Secrets, PersistentVolumeClaims, Deployments, and Traefik Ingress routing.

## 🔄 CI/CD flow

A push to `main` is designed to move through the following flow:

```text
Commit → Checkout → Gitleaks → Docker Build → Push Images → Trivy Report → Deploy → Rollout Verification
```

The manifests start from `n00shy/cloudops-*:v1`; the pipeline then switches the Deployments to the images it pushes under `abdullahahmed1101076/`.

## 🔐 Security

Security is treated as part of the delivery pipeline rather than an afterthought:

- **Gitleaks** detects accidentally committed secrets.
- **Trivy** scans container images for known vulnerabilities (report only; it does not block the pipeline).
- Kubernetes Secrets are used for sensitive runtime configuration.
- Secrets and local environment files should remain outside source control.

## 📌 DevOps concepts demonstrated

- CI/CD pipeline design
- Container image lifecycle
- Kubernetes workload management
- Service discovery and ingress routing
- Configuration and secret management
- Persistent storage
- Deployment and rollout verification
- Container security scanning
- Cloud-based Kubernetes deployment

## 🔭 Roadmap

Planned improvements include:

- Helm charts
- Argo CD / GitOps
- Prometheus and Grafana observability
- Horizontal Pod Autoscaling
- HTTPS with Let's Encrypt
- Terraform infrastructure as code
- Automated deployment environments

## 👨‍💻 Author

**Abdullah Ahmed — Junior DevOps Engineer**

- GitHub: https://github.com/n00shy
- LinkedIn: https://linkedin.com/in/n00shy
- Portfolio: https://n00shy.github.io/

---

*Built as a hands-on DevOps portfolio project to demonstrate practical cloud-native engineering skills.*
