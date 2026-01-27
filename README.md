# 🚀 End-to-End CI/CD & GitOps Project (Jira Automation Dashboard)

This repository demonstrates a **complete automated software delivery pipeline** built as a **monorepo**, covering **more than 10 SDLC & DevOps topics** required by the course assignment.

The project is designed for a **12–15 minute live demo**, with clear separation between **high-level design**, **low-level design**, **deep dive**, and **future improvements**.

---

## 🧭 High-Level Overview (1–2 min)

**Flow:**

```
Git push → CI (Security + Quality) → Docker Build → Image Scan → GitOps Update → ArgoCD → Kubernetes → UI + Metrics
```

**Core idea:**

* Everything is **as code**
* Git is the **single source of truth**
* Deployments are **immutable** and **GitOps-driven**

---

## 📦 Repository Structure

```
.
├── app/                     # FastAPI Jira automation dashboard
├── tests/                   # Pytest unit tests
├── Dockerfile               # Container build definition
├── requirements.txt
├── .github/workflows/       # GitHub Actions CI/CD pipeline
│   └── pipeline.yml
├── ops/
│   ├── k8s/                 # Kubernetes manifests (Kustomize)
│   │   ├── deployment.yaml
│   │   ├── service.yaml
│   │   ├── ingress.yaml
│   │   ├── servicemonitor.yaml
│   │   └── kustomization.yaml
│   └── argocd/
│       └── application.yaml # ArgoCD Application (GitOps)
└── README.md
```

---

## 🧩 Topics Covered (Exam Mapping)

### 1️⃣ Phases of SDLC

**How covered:**

* Code → Build → Test → Scan → Deploy → Observe

**Short answer:**

> The pipeline models the full SDLC lifecycle from development to production deployment and monitoring.

---

### 2️⃣ Collaboration & Source Control

**How covered:**

* GitHub repository
* Pull Requests
* Commit history with clear intent

**Short answer:**

> GitHub is used as the collaboration and source control platform with commit-based traceability.

---

### 3️⃣ Branching Strategy

**How covered:**

* `main` branch = deployable
* PRs trigger validation only

**Short answer:**

> A simple trunk-based strategy is used for fast feedback and reduced merge complexity.

---

### 4️⃣ Building Pipelines

**How covered:**

* GitHub Actions pipeline defined fully as code

**Short answer:**

> CI/CD is implemented as YAML pipelines executed on every push or PR.

---

### 5️⃣ Continuous Integration (CI)

**How covered:**

* Gitleaks (secrets scan)
* Flake8 (lint)
* Pytest (tests)
* Bandit (SAST)
* SonarCloud (code quality)

**Short answer:**

> CI validates security, quality, and correctness before any deployment is allowed.

---

### 6️⃣ Continuous Delivery (CD)

**How covered:**

* Docker image build & push
* GitOps-based deployment

**Short answer:**

> Every successful pipeline run produces a deployable artifact and updates the desired state.

---

### 7️⃣ Security

**How covered:**

* Gitleaks – secrets detection
* Bandit – SAST
* Trivy – container vulnerability scanning
* Secrets stored in GitHub Secrets

**Short answer:**

> Security is embedded early in the pipeline (shift-left security).

---

### 8️⃣ Docker & Immutable Infrastructure

**How covered:**

* Dockerfile builds immutable images
* Images tagged by commit SHA

**Short answer:**

> Each deployment uses a new immutable image; no in-place changes are performed.

---

### 9️⃣ Kubernetes

**How covered:**

* Application deployed as Kubernetes Deployment + Service
* Namespaces used for isolation

**Short answer:**

> Kubernetes provides the runtime platform for containerized workloads.

---

### 🔟 GitOps (Deep Dive Topic) ⭐

**How covered:**

* ArgoCD Application watches Git repository
* Git is the source of truth
* Auto-sync & self-heal enabled

**Short answer:**

> ArgoCD continuously reconciles cluster state with Git-defined desired state.

**Why GitOps deep dive:**

* Declarative deployments
* Auditable history
* Easy rollback

---

### 1️⃣1️⃣ Observability

**How covered:**

* `/metrics` endpoint exposed
* Prometheus ServiceMonitor
* Grafana dashboards

**Short answer:**

> Application metrics are scraped by Prometheus and visualized in Grafana.

---

### 1️⃣2️⃣ Secrets Management

**How covered:**

* GitHub Secrets for credentials
* No secrets in code (enforced by Gitleaks)

**Short answer:**

> Secrets are centrally managed and never committed to Git.

---

### 1️⃣3️⃣ Infrastructure as Code

**How covered:**

* Kubernetes manifests
* ArgoCD Application
* GitHub Actions pipelines

**Short answer:**

> The entire system is defined declaratively as code.

---

## 🎯 Demo Flow (12–15 minutes)

1. **Show GitHub repo & pipeline YAML**
2. **Trigger pipeline (push/commit)**
3. **Explain CI steps quickly**
4. **Show Docker image in registry**
5. **Show ArgoCD UI (Synced/Healthy)**
6. **Show Kubernetes pods & services**
7. **Open Jira Dashboard UI in browser**
8. **Open Grafana dashboard**

---

## 🔮 Future Improvements

* Helm charts instead of raw manifests
* Canary deployments
* Chaos engineering (pod failure demo)
* Jira Cloud bidirectional automation
* Alerts via Alertmanager

---

## 🏁 Summary (Final Exam Sentence)

> This project demonstrates a complete automated software delivery process using CI/CD, GitOps, Kubernetes, security scanning, and observability, fully implemented as code.

---

✅ **Covers more than 10 required topics**
✅ **Includes a clear deep dive (GitOps)**
✅ **Optimized for live demo**

---

Happy reviewing 🚀
