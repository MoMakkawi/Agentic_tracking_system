# Cloud Deployment Plan (Free Tier) — Agentic Tracking System

This document serves as the phased reference roadmap for deploying the **Agentic Tracking System (ATS)** to the cloud using **free-tier resources only**, while gaining hands-on cloud engineering and DevOps experience.

---

## Architecture Overview & Free-Tier Options

The system consists of:
- **Frontend**: React + Vite SPA (`dashboard/`)
- **Backend**: FastAPI REST API + `smolagents` multi-agent system + `EventSchedulerService` (`api/`, `agents/`, `utils/`)
- **Data Layer**: File-based repositories in `data/` (`JSON`, `JSONL`, `CSV`, `ICS`)

### Target Platform Options (Free Tier)
| Track | Frontend | Backend | Pros | Cons |
| :--- | :--- | :--- | :--- | :--- |
| **Track A: Split PaaS (No Credit Card)** | Vercel or Cloudflare Pages | Hugging Face Spaces (Docker, 2 vCPU / 16GB RAM) or Render Free | Fast setup, Git auto-deploy, zero cost risk | Ephemeral disk on restarts; Render free tier has 512MB RAM & 15m idle sleep |
| **Track B: Cloud VM (DevOps Focus)** | Nginx on VM (or Vercel) | Oracle Cloud Always Free ARM VM (or AWS EC2 Free Tier) | Persistent disk for `data/`, 24/7 background scheduler, real Linux/Nginx/SSL experience | Requires card verification; manual server setup |
| **Track C: Serverless Containers** | Cloudflare Pages / Firebase Hosting | Google Cloud Run + GCS bucket + Cloud Scheduler | Modern cloud-native stack (IAM, Artifact Registry, serverless scaling) | Requires externalizing `data/` to object storage & moving scheduler out-of-process |

---

## Phase 1 — Make the Codebase Cloud-Ready

Prepare the application so it has zero hardcoded local assumptions and can run cleanly in any cloud environment.

- [ ] **Externalize Frontend API URL**
  - Update `dashboard/src/services/api.js` to use `import.meta.env.VITE_API_BASE_URL || 'http://localhost:8000'`.
  - Add `dashboard/.env.example`.
- [ ] **Externalize Backend CORS Configuration**
  - Update `api/main.py` to read allowed origins from a `CORS_ORIGINS` environment variable (comma-separated, defaulting to `http://localhost:5173,http://127.0.0.1:5173`).
- [ ] **Add Health Check Endpoint**
  - Add `GET /health` in `api/main.py` returning service & scheduler status for cloud readiness/liveness probes.
- [ ] **Audit Secrets & LLM Provider Connectivity**
  - Add a root `.env.example` documenting required variables (`RENNES_API_KEY`, `GEMINI_API_KEY`, `CORS_ORIGINS`, `PORT`).
  - Verify whether the Ragarenn endpoint (`config.json`) is reachable from public cloud IPs; configure fallback (e.g., Gemini or another free-tier OpenAI-compatible provider) if restricted.
- [ ] **Handle Long-Running Agent Requests**
  - Review `/agent/run` timeout behavior (currently 10 minutes in `api.js`) against free-tier reverse proxy timeouts (often 60–100s).

---

## Phase 2 — Containerization & Local Verification

Package the backend and frontend reproducibly using Docker so local and cloud environments match.

- [ ] **Backend `Dockerfile` & `.dockerignore`**
  - Base image: `python:3.11-slim`.
  - Install all 6 local packages (`utils`, `orchestrator`, `data_pipeline`, `data_validation`, `group_identification`, `knowledge_insight`).
  - Start command: `uvicorn api.main:app --host 0.0.0.0 --port ${PORT:-8000}` (no `--reload`).
- [ ] **Frontend `Dockerfile` (Optional for VM/Compose track)**
  - Multi-stage build: Node (`npm run build`) -> `nginx:alpine` serving static `dist/` with SPA fallback routing (`try_files $uri /index.html`).
- [ ] **`docker-compose.yml` for Local Testing**
  - Run both services together with a mounted volume for `./data` and `.env` injection.
  - Smoke-test `/health`, `/attendance/`, `/alerts/*`, `/groups/`, and `/agent/run`.

---

## Phase 3 — Data Persistence & Scheduler Strategy

Address the file-based storage (`data/`) and background `EventSchedulerService` before going live.

- [ ] **Data Initialization**
  - Ensure `data/` subdirectories (`fetched`, `preprocessed`, `alerted`, `grouped`, `scheduler`, `chats`) are created safely on startup if missing.
  - Decide persistence strategy based on chosen track:
    - **VM Track**: Docker named volume / host bind mount + periodic backup.
    - **PaaS / Cloud Run Track**: Sync `data/` with free-tier object storage (Cloudflare R2 / Supabase Storage / GCS) or re-seed on boot.
- [ ] **Scheduler Configuration**
  - Make `SCHEDULER.ENABLED` overridable via environment variable so it can be toggled easily on sleeping/serverless tiers.

---

## Phase 4 — Free-Tier Cloud Deployment

Deploy the frontend and backend to the selected free-tier platform(s).

- [ ] **Deploy Backend**
  - Configure environment secrets (`RENNES_API_KEY` / LLM key, `CORS_ORIGINS`) in the cloud provider's secret manager.
  - Deploy container and verify `GET /health` and `/docs` over HTTPS.
- [ ] **Deploy Frontend**
  - Set `VITE_API_BASE_URL` to the live backend HTTPS URL.
  - Deploy `dashboard/` and verify end-to-end API calls and CORS headers.
- [ ] **Verify Full Workflow in Production**
  - Confirm dashboard pages (Overview, Attendance, Alerts, Groups, Agent Chat) load cleanly.
  - Run a test query through the Orchestrator and verify memory isolation and sub-agent execution.

---

## Phase 5 — CI/CD, Observability & Hardening

Turn the deployment into a production-grade portfolio setup.

- [ ] **CI/CD Pipeline (GitHub Actions)**
  - Workflow on PR/push: lint frontend (`npm run lint`), build frontend (`npm run build`), build backend Docker image, and run basic API smoke tests.
  - Auto-deploy on merge to `main`.
- [ ] **Monitoring & Uptime**
  - Set up free uptime monitoring (e.g., UptimeRobot) pinging `/health`.
  - Inspect structured application logs in the cloud provider dashboard.
- [ ] **Security Hardening**
  - Restrict `CORS_ORIGINS` strictly to the deployed frontend domain.
  - Confirm no `.env`, API keys, or sensitive `data/` files are committed to Git.
  - Enforce HTTPS end-to-end.

---

## Progress Log

- **Branch created**: `feat/cloud-deployment`
- **Status**: Initial phased plan drafted as reference. Next step: choose deployment track (Track A, B, or C) and begin Phase 1.
