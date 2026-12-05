# Cloud Deployment Plan (GCP Free Tier) — Agentic Tracking System

This document is the phased reference roadmap for deploying the **Agentic Tracking System (ATS)** to **Google Cloud Platform (GCP)** using **Always Free quotas** (plus the optional 90-day / $300 trial credit for experimentation).

---

## Selected Architecture (GCP Cloud-Native Free Tier)

| Layer | GCP Service | Always Free Quota | Role in ATS |
| :--- | :--- | :--- | :--- |
| **Frontend (`dashboard/`)** | **Firebase Hosting** | 10 GB storage, 360 MB/day transfer, free HTTPS | Serves the built React + Vite SPA globally with SPA rewrites. |
| **Backend (`api/` + `agents/`)** | **Cloud Run** | 2M requests, 180k vCPU-sec, 360k GiB-sec / month | Runs the FastAPI + `smolagents` Docker container (1–2 GB RAM, up to 60-min timeout, scales to zero when idle). |
| **Data (`data/`)** | **Cloud Storage (GCS)** via **Cloud Run Volume Mount (GCS FUSE)** | 5 GB Standard storage (US regions) | Mounts a GCS bucket directly to `/app/data` so existing `JsonRepository` / `CsvRepository` / `IcsRepository` code persists across cold starts with zero rewrite. |
| **Scheduler** | **Cloud Scheduler** | 3 jobs / month free | Triggers the backend pipeline on a schedule (replaces the in-process `EventSchedulerService` loop when scaled to zero). |
| **Secrets** | **Secret Manager** | 6 active secret versions free | Injects `RENNES_API_KEY` / `GEMINI_API_KEY` into Cloud Run at runtime. |
| **Container Images** | **Artifact Registry** | 0.5 GB storage free | Stores backend Docker images (with cleanup policy keeping latest 1–2 tags). |

### GCP Free-Tier Guardrails (Stay at $0)
- **Region**: Use an Always-Free US region (`us-central1`, `us-east1`, or `us-west1`).
- **Billing Alert**: Create a GCP Billing Budget Alert at `$1`, `$5`, and `$10` before deploying.
- **Artifact Registry Cleanup**: Configure a cleanup policy to retain only the most recent 1–2 image versions so storage stays under `0.5 GB`.
- **Cloud Run Scaling**: Set `--min-instances=0` (scales to zero when idle) and `--max-instances=1` (prevents accidental cost spikes and avoids concurrent writes to the mounted GCS FUSE volume).

---

## Phase 1 — Make the Codebase Cloud-Ready

Remove hardcoded local assumptions so the app runs cleanly both locally and on GCP.

- [x] **Externalize Frontend API URL**
  - Update `dashboard/src/services/api.js` to use `import.meta.env.VITE_API_BASE_URL || 'http://localhost:8000'`.
  - Add `dashboard/.env.example`.
- [x] **Externalize Backend CORS Configuration**
  - Update `api/main.py` to read allowed origins from `CORS_ORIGINS` (comma-separated, defaulting to `http://localhost:5173,http://127.0.0.1:5173`).
- [x] **Add Health Check & Scheduler Toggle**
  - Add `GET /health` in `api/main.py` for Cloud Run startup/liveness probes.
  - Allow overriding `SCHEDULER.ENABLED` via an environment variable (`SCHEDULER_ENABLED=false` on Cloud Run, since Cloud Scheduler handles scheduled triggers).
- [x] **Audit Secrets & Env Templates**
  - Add root `.env.example` documenting `RENNES_API_KEY`, `GOOGLE_API_KEY`, `ICS_URL`, `CORS_ORIGINS`, `SCHEDULER_ENABLED`, `PORT`, and `UVICORN_RELOAD`.
- [ ] **Verify LLM Provider Connectivity from Cloud** *(during Phase 4 deploy)*
  - Verify whether the Ragarenn endpoint (`config.json`) is reachable from GCP public IPs; configure fallback (e.g., Gemini via `utils/src/utils/models/gemini.py`) if IP-restricted.

---

## Phase 2 — Containerization & Local Verification

Package the backend into a lean container that matches Cloud Run's contract (`$PORT`, `0.0.0.0`).

- [ ] **Backend `Dockerfile` & `.dockerignore`**
  - Base image: `python:3.11-slim`.
  - Install all 6 local packages (`utils`, `orchestrator`, `data_pipeline`, `data_validation`, `group_identification`, `knowledge_insight`).
  - Start command: `uvicorn api.main:app --host 0.0.0.0 --port ${PORT:-8000}` (no `--reload`).
- [ ] **`docker-compose.yml` for Local Testing**
  - Run backend container locally with `./data` bind-mounted to `/app/data` and `.env` loaded.
  - Smoke-test `/health`, `/attendance/`, `/alerts/*`, `/groups/`, and `/agent/run`.

---

## Phase 3 — GCP Project & Infrastructure Setup

Set up the GCP project and free-tier resources in `us-central1`.

- [ ] **GCP Project & Billing Guardrails**
  - Create GCP project, enable APIs (`run.googleapis.com`, `artifactregistry.googleapis.com`, `storage.googleapis.com`, `secretmanager.googleapis.com`, `cloudscheduler.googleapis.com`).
  - Configure Billing Budget Alert (`$1`).
- [ ] **Storage & Secrets**
  - Create a GCS bucket in `us-central1` (e.g., `ats-data-<project-id>`) for `/app/data`.
  - Store `RENNES_API_KEY` (and/or `GEMINI_API_KEY`) in **Secret Manager**.
- [ ] **Artifact Registry**
  - Create a Docker repository in `us-central1` with a cleanup policy keeping the latest 2 images.

---

## Phase 4 — Deploy to GCP (Cloud Run + Firebase Hosting)

- [ ] **Deploy Backend to Cloud Run**
  - Build and push Docker image to Artifact Registry.
  - Deploy to Cloud Run (`us-central1`, `min-instances=0`, `max-instances=1`, `memory=2Gi`, `timeout=600s`).
  - Mount GCS bucket at `/app/data` via Cloud Run GCS FUSE volume mount.
  - Inject secrets from Secret Manager and set `SCHEDULER_ENABLED=false` + `CORS_ORIGINS`.
  - Verify `GET /health` and `/docs` over HTTPS.
- [ ] **Deploy Frontend to Firebase Hosting**
  - Add `firebase.json` (public dir: `dashboard/dist`, SPA rewrite `** -> /index.html`).
  - Build `dashboard/` with `VITE_API_BASE_URL` pointing to the Cloud Run HTTPS URL.
  - Deploy with `firebase deploy --only hosting`.
- [ ] **Configure Cloud Scheduler**
  - Create a Cloud Scheduler job to trigger the backend pipeline endpoint on schedule (replacing the in-process polling loop).
- [ ] **End-to-End Production Verification**
  - Verify Overview, Attendance, Alerts, Groups, and Agent Chat in the live Firebase URL.
  - Confirm `data/` persists in the GCS bucket across Cloud Run cold starts.

---

## Phase 5 — CI/CD, Observability & Hardening

- [ ] **CI/CD Pipeline (GitHub Actions)**
  - On PR: lint & build `dashboard/`, build backend Docker image.
  - On merge to `main`: authenticate via Workload Identity Federation (keyless), push image to Artifact Registry, deploy Cloud Run, and deploy Firebase Hosting.
- [ ] **Observability**
  - Inspect Cloud Run logs in **Cloud Logging** and set up basic error/latency alerts in **Cloud Monitoring**.
- [ ] **Security Hardening**
  - Lock `CORS_ORIGINS` strictly to the Firebase Hosting domain.
  - Protect any scheduler trigger endpoint with an auth token or Cloud Run IAM (`OIDC` token from Cloud Scheduler).
  - Verify no `.env` or sensitive `data/` files are tracked in Git.

---

## Progress Log

- **Branch**: `feat/cloud-deployment`
- **Selected Track**: GCP Always Free (**Cloud Run + GCS FUSE + Firebase Hosting + Cloud Scheduler + Secret Manager**)
- **Phase 1**: Completed cloud-ready code changes (`VITE_API_BASE_URL`, `CORS_ORIGINS`, `GET /health`, `SCHEDULER_ENABLED`, `.env.example` templates).
- **Next Step**: Execute **Phase 2** (Dockerize backend & verify locally with `docker-compose`).
