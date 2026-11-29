# Deployment & Container Architecture

## 1. Production Cloud Topology

The **AI Disaster Intelligence & Decision Support Platform** runs across three managed cloud layers:

```mermaid
graph TD
    subgraph ClientTier ["Vercel (Next.js 16 Frontend)"]
        UI["Admin EOC & Public Portal<br/>NEXT_PUBLIC_API_URL / NEXT_PUBLIC_WS_URL"]
    end

    subgraph ComputeTier ["Render (Docker Containers)"]
        API["Core FastAPI Backend + WebSockets<br/>(backend/Dockerfile)"]
        ML["ML Inference Microservice<br/>(ml_service/Dockerfile + .joblib Registry)"]
    end

    subgraph DataTier ["MongoDB Atlas (External Managed Cluster)"]
        DB[("disaster_db<br/>16,789 EM-DAT Records + Operational Collections")]
    end

    UI -->|"HTTPS REST + WSS Telemetry"| API
    API -->|"HTTP /predict & /similarity"| ML
    API -->|"Motor Async TLS (MONGO_URI)"| DB
```

| Layer | Host / Runtime | Responsibility |
| :--- | :--- | :--- |
| **Frontend** | Vercel (`frontend/`) | Serves Next.js 16 (App Router) static & dynamic routes; connects directly to the public backend URL via `NEXT_PUBLIC_API_URL` and `NEXT_PUBLIC_WS_URL`. |
| **Core Backend** | Render (`backend/Dockerfile`) | FastAPI + Uvicorn ASGI service handling JWT auth, RBAC, MongoDB Atlas queries, cascading simulations, WebSocket streaming, and `reportlab` PDF exports. |
| **ML Service** | Render (`ml_service/Dockerfile`) | Dedicated FastAPI inference service serving pre-trained XGBoost, LightGBM, and Cosine KNN `.joblib` models without startup retraining. |
| **Database** | MongoDB Atlas | External managed document store with `2dsphere` geospatial indexes and `country`/`startDate` operational indexes. |

---

## 2. Docker Containerization

Every runtime tier has a dedicated production `Dockerfile` and `.dockerignore` (excluding `.env`, virtual environments, `node_modules`, `.next`, and local caches):

### A. Core Backend ([backend/Dockerfile](file:///d:/Projects/Personal/AI-Disaster-Orchastrator/backend/Dockerfile))
- **Base Image:** `python:3.10-slim`
- **Build & Caching:** Copies `requirements.txt` first and installs with `pip install --no-cache-dir` before copying `app/`.
- **Security & Runtime:** Runs as non-root user `appuser`, honors Render's dynamic `${PORT:-8000}` environment variable, and exposes `GET /health` (`{"status": "healthy", "service": "backend"}`) for container `HEALTHCHECK`.

### B. ML Inference Service ([ml_service/Dockerfile](file:///d:/Projects/Personal/AI-Disaster-Orchastrator/ml_service/Dockerfile))
- **Base Image:** `python:3.10-slim` + `libgomp1` (OpenMP runtime required by XGBoost and LightGBM).
- **Model Registry:** Bundles `models/registry/*.joblib` and `country_centroids.json` directly into `/app`, configured via `MODEL_REGISTRY_PATH=/app/models/registry`. Models are loaded lazily/cached in memory — **never retrained on startup**.
- **Security & Runtime:** Runs as non-root user `mluser`, listens on `${PORT:-8001}`, and exposes `GET /health`.

### C. Frontend ([frontend/Dockerfile](file:///d:/Projects/Personal/AI-Disaster-Orchastrator/frontend/Dockerfile))
- **Multi-Stage Build (`node:20-alpine`):**
  1. `deps`: Installs exact dependencies from `package-lock.json` via `npm ci`.
  2. `builder`: Compiles Next.js 16 with `DOCKER_BUILD=true` (enabling `output: "standalone"` in `next.config.ts` without affecting Vercel's native build) and build-time `NEXT_PUBLIC_API_URL` / `NEXT_PUBLIC_WS_URL`.
  3. `runner`: Copies only `.next/standalone`, `.next/static`, and `public/`, running `node server.js` as non-root user `nextjs` (`uid 1001`) on port `3000`.

---

## 3. Local Docker Compose Orchestration

[docker-compose.yml](file:///d:/Projects/Personal/AI-Disaster-Orchastrator/docker-compose.yml) orchestrates the full stack locally over an isolated bridge network (`disaster_net`):

```text
ml_service (internal :8001, healthy)
    └──> backend (published :8000, healthy, ML_SERVICE_URL=http://ml_service:8001)
            └──> frontend (published :3000, healthy)
```

- **External Database:** Connects to MongoDB Atlas via `${MONGO_URI}` in `.env` (no local MongoDB container).
- **No Unnecessary Infrastructure:** Redis is not provisioned in Compose because the current runtime does not require Redis caching.
- **Health-Gated Startup:** `depends_on` with `condition: service_healthy` prevents race conditions between `ml_service`, `backend`, and `frontend`.

---

## 4. Environment Variables & Cross-Origin Security

Templates are maintained in [.env.example](file:///d:/Projects/Personal/AI-Disaster-Orchastrator/.env.example), [backend/.env.example](file:///d:/Projects/Personal/AI-Disaster-Orchastrator/backend/.env.example), [ml_service/.env.example](file:///d:/Projects/Personal/AI-Disaster-Orchastrator/ml_service/.env.example), and [frontend/.env.example](file:///d:/Projects/Personal/AI-Disaster-Orchastrator/frontend/.env.example).

| Service | Variable | Purpose |
| :--- | :--- | :--- |
| **Backend** | `ENVIRONMENT` | `development` locally (`SameSite=Lax`, `Secure=False`); `production` on Render (`SameSite=None`, `Secure=True` for cross-origin Vercel ↔ Render refresh cookies). |
| **Backend** | `MONGO_URI`, `DATABASE_NAME` | MongoDB Atlas SRV connection string and target database (`disaster_db`). |
| **Backend** | `JWT_SECRET_KEY`, `JWT_ALGORITHM` | HS256 JWT signing key and algorithm (`ACCESS_TOKEN_EXPIRE_MINUTES=15`, `REFRESH_TOKEN_EXPIRE_DAYS=7`). |
| **Backend** | `FRONTEND_ORIGIN`, `FRONTEND_ORIGIN_REGEX` | Explicit CORS origin allowlist (plus optional regex such as `^https://.*\.vercel\.app$` for Vercel previews). |
| **Backend** | `ML_SERVICE_URL` | `http://localhost:8001` (local), `http://ml_service:8001` (Docker Compose), or Render ML service URL. |
| **ML Service** | `PORT`, `MODEL_REGISTRY_PATH` | Listen port (`8001`) and path to `.joblib` model artifacts. |
| **Frontend** | `NEXT_PUBLIC_API_URL`, `NEXT_PUBLIC_WS_URL` | Public backend HTTP/HTTPS and WS/WSS URLs consumed by [frontend/src/lib/api.ts](file:///d:/Projects/Personal/AI-Disaster-Orchastrator/frontend/src/lib/api.ts). |

---

## 5. Cloud Deployment & CI/CD

- **GitHub Actions ([.github/workflows/ci.yml](file:///d:/Projects/Personal/AI-Disaster-Orchastrator/.github/workflows/ci.yml)):** Runs on `push` (`main`, `develop`) and `pull_request` (`main`):
  1. `backend-test`: Validates FastAPI imports/settings and runs all **110** backend unit & API tests.
  2. `ml-test`: Verifies all serialized `.joblib` artifacts exist, runs **12** ML unit tests, and executes live `TestClient` smoke checks on `/health`, `/predict/`, and `/similarity/`.
  3. `frontend-check`: Runs `npm ci`, ESLint reporting, and `npm run build` (32 compiled routes).
  4. `docker-build`: Validates `docker compose config -q` and builds all three Docker images with Buildx GHA caching.
- **Vercel (Frontend):** Root directory `frontend`, native GitHub integration (`main` → Production, PRs → Preview).
- **Render (Backend & ML Service):** Blueprint defined in [render.yaml](file:///d:/Projects/Personal/AI-Disaster-Orchastrator/render.yaml) (for Starter+ Private Service networking) or two Docker Web Services on the Free tier (`Root Directory`: `ml_service` and `backend`, `Health Check Path`: `/health`), paired with MongoDB Atlas Network Access.
