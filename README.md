## 🔄 CI/CD Pipeline Overview

This project implements a **fully automated CI/CD pipeline** using **GitLab CI/CD**, ensuring continuous integration, testing, and deployment for the full-stack FastAPI + PostgreSQL application.

### ⚙️ Pipeline Stages

1. **Build**
   - Builds Docker images for both `backend` and `frontend` services.
   - Uses multi-stage Docker builds for optimized image size.
   - Stores build artifacts for subsequent stages.

2. **Test**
   - Runs backend tests using `pytest` and frontend tests using `Playwright`.
   - Performs code linting and formatting checks.
   - Ensures application health before deployment.

3. **Deploy**
   - Automatically connects to the production server via SSH.
   - Pulls the latest Docker images from the GitLab Container Registry.
   - Runs `docker compose up -d` to redeploy updated services.
   - Environment variables and secrets are managed securely through **GitLab CI/CD Variables**.

---

### 🧰 Tools & Configuration

- **CI/CD Tool:** GitLab CI/CD  
- **Runner:** Self-hosted GitLab Runner on Ubuntu (VMware)  
- **Registry:** GitLab Container Registry  
- **Orchestration:** Docker Compose  
- **Infrastructure:** FastAPI (backend), PostgreSQL (database), Adminer (DB UI), React (frontend)  
- **Branch Strategy:** Main branch triggers pipeline automatically  

---

### ✅ Pipeline Summary

- Every push to the `main` branch triggers the full pipeline.  
- On success, the updated containers are deployed seamlessly to the server.  
- The pipeline has been tested successfully — all stages **passed** 🟢  

![Pipeline Status](https://img.shields.io/badge/GitLab%20CI%2FCD-Passed-brightgreen?logo=gitlab&style=flat-square)
---

> **Note:**  
> This repository currently contains two branches:
> - **main** — Documentation and project overview (this README file)  
> - **master** — Full project source code (backend, frontend, and CI/CD configurations)

To view the complete project files, switch to the **master** branch on GitHub.

