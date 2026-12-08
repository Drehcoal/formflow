# FormFlow

## 1. What the Application Does & Three-Tier Design
FormFlow is a three-tier containerized web application that lets users create, submit, and manage forms online, deployed automatically to an Azure Virtual Machine through a GitHub Actions CI/CD pipeline.

The system is separated into three tiers for security and clean separation of duties:
* **Tier 1 — Frontend & Reverse Proxy (`frontend`):** Serves the web user interface and routes `/api` requests to the backend. **This is the only public tier**, exposed on port `80` so users can reach the application.
* **Tier 2 — Backend API (`backend`):** Handles application logic, validation, and database queries. **This tier is hidden** from the public internet so external users cannot bypass the reverse proxy or access internal API ports directly.
* **Tier 3 — Database (`db`):** PostgreSQL database storing all persistent application records. **This tier is hidden** on a private internal network so only the backend container can read or write data.

---

## 2. System Architecture
![FormFlow Architecture](docs/architecture.png)

* **Three Tiers:** Frontend/Proxy (`frontend`), Backend API (`backend`), and Database (`db`).
* **Two Networks:** A frontend network (`frontend-net`) connecting the reverse proxy and backend API, and an isolated internal network (`backend-net`) connecting only the backend API and database.
* **One Public Port:** Only **port 80** is open to the public internet. All internal container ports stay closed externally.

---

## 3. Repository Structure & Configuration

### Folder Guide
* `frontend/` — Frontend web application source code, Dockerfile, and Nginx reverse proxy configuration.
* `backend/` — Backend API source code, Dockerfile, and database connection logic.
* `deploy/` — Deployment scripts and server configuration files used on the Azure VM.
* `infra/` — Infrastructure setup templates and scripts for provisioning cloud resources.
* `.github/workflows/` — GitHub Actions CI/CD workflow files that build, tag, push, and deploy images.
* `docs/` — Architecture diagram (`architecture.png`), Phase 0/5 design worksheet (`design-worksheet.md`), incident report (`incident-report.pdf`), and proof screenshots (`Screenshots/`).

### Environment Variables & Secrets (Names Only — Never Values)
**Local `.env` variables (configured from `.env.example`):**
* `POSTGRES_USER`
* `POSTGRES_PASSWORD`
* `POSTGRES_DB`
* `DATABASE_URL`
* `IMAGE_TAG`

**GitHub Actions Repository Secrets:**
* `DOCKERHUB_USERNAME`
* `DOCKERHUB_TOKEN`
* `AZURE_VM_HOST`
* `AZURE_VM_USER`
* `AZURE_SSH_KEY`

---

## 4. How to Run Locally & Deploy to Azure

### Run Locally (Mac & Windows)
*(On Windows, run these commands in **Git Bash** with Docker Desktop running. On Mac, use **Terminal**.)*

1. Clone the repository and enter the project folder:
   ```bash
   git clone https://github.com/Drehcoal/formflow.git
   cd formflow
   ```
2. Create your local `.env` file from `.env.example` and add your local settings:
   ```bash
   cp .env.example .env
   ```
3. Build and start all containers in the background:
   ```bash
   docker compose up --build -d
   ```
4. Check that all three containers are running/healthy and test the API health endpoint:
   ```bash
   docker compose ps
   curl http://localhost/api/health
   ```
5. Stop the application when finished:
   ```bash
   docker compose down
   ```

### Deploy to Azure (Command by Command)
1. Connect to the Azure VM over SSH:
   ```bash
   ssh -i ~/.ssh/[YOUR_SSH_KEY] [AZURE_VM_USER]@[AZURE_VM_IP]
   ```
2. Navigate to the project directory on the VM and pull the latest deployment files:
   ```bash
   cd ~/formflow
   git pull origin main
   ```
3. Pull the tagged production images from Docker Hub (`realidnoble`) and start the production stack:
   ```bash
   export IMAGE_TAG=[COMMIT_SHA_TAG]
   docker compose -f docker-compose.prod.yml pull
   docker compose -f docker-compose.prod.yml up -d
   ```
4. Verify the live deployment health:
   ```bash
   curl http://localhost/api/health
   ```

---

## 5. Tagging Strategy, CI/CD Pipeline & Rollback

### Tagging Strategy
Every production build pushed to Docker Hub (`realidnoble/formflow-frontend` and `realidnoble/formflow-backend`) is tagged with the **short Git commit SHA** alongside `latest`. Using unique commit SHA tags makes every release traceable to an exact commit and prevents overwriting older working images.

### How the Pipeline Works & How to Set It Up
* **How it works:** Pushing to `main` triggers the GitHub Actions workflow in `.github/workflows/`. The pipeline builds the frontend and backend Docker images, tags them with the Git commit SHA, pushes them to Docker Hub, and connects to the Azure VM via SSH to pull the new images and restart the production containers.
* **How to set it up:** In GitHub, open **Settings > Secrets and variables > Actions** and add the repository secrets listed in Section 3 (`DOCKERHUB_USERNAME`, `DOCKERHUB_TOKEN`, `AZURE_VM_HOST`, `AZURE_VM_USER`, `AZURE_SSH_KEY`).

### How to Roll Back a Bad Release
If a new deployment introduces an issue, SSH into the Azure VM and redeploy the previous working commit SHA tag:
```bash
cd ~/formflow
export IMAGE_TAG=[PREVIOUS_WORKING_COMMIT_SHA]
docker compose -f docker-compose.prod.yml pull
docker compose -f docker-compose.prod.yml up -d
```

---

## 6. Challenges Solved, Clean Up & Proof Screenshots

### Challenges & Solutions
* **Nested Repository Directory Structure:** Initially, initializing Git inside nested folders prevented GitHub Actions from detecting `.github/workflows/`. I rebuilt the project as a clean standalone root folder (`formflow/`) and pushed it to a fresh repository so CI/CD workflows trigger reliably.
* **Isolated Container Networking:** Configuring separate networks (`frontend-net` and `backend-net`) ensured that only port `80` on the frontend reverse proxy is reachable publicly while the backend API and PostgreSQL database stay isolated.

### Clean Up & Cost Management
To avoid ongoing Azure billing charges after testing and grading, stop/deallocate the VM or delete the Azure resource group when the project is no longer running:
```bash
az group delete --name [YOUR_RESOURCE_GROUP_NAME] --yes --no-wait
```

### Proof Screenshots
* ![Clean Clone Test](docs/Screenshots/21.cleanclonetest.png)  
  *Caption: Fresh clone from GitHub building and starting all three containers (`db`, `backend`, `frontend`) healthy with `/api/health` returning status ok.*

