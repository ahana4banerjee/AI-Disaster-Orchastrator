# AI Disaster Intelligence & Decision Support Platform

### A Data-Driven Crisis Mitigation, Cascading Simulation & Citizen Preparedness System

[![Python 3.10+](https://img.shields.io/badge/Python-3.10%2B-blue.svg)](https://www.python.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.95%2B-009688.svg)](https://fastapi.tiangolo.com/)
[![Next.js 16](https://img.shields.io/badge/Next.js-16-black.svg)](https://nextjs.org/)
[![React 19](https://img.shields.io/badge/React-19-61DAFB.svg)](https://react.dev/)
[![MongoDB Atlas](https://img.shields.io/badge/MongoDB%20Atlas-Managed-47A248.svg)](https://www.mongodb.com/atlas)
[![ML Stack](https://img.shields.io/badge/ML-XGBoost%20%7C%20LightGBM%20%7C%20Scikit--Learn-orange.svg)](https://xgboost.readthedocs.io/)
[![Docker](https://img.shields.io/badge/Docker-Containerized-2496ED.svg)](https://www.docker.com/)

> **Live Application:** 
[https://ai-disaster-orchastrator.vercel.app](https://ai-disaster-orchastrator.vercel.app)
> **Backend API Docs:** 
[https://disaster-backend-ti81.onrender.com/docs](https://disaster-backend-ti81.onrender.com/docs)

---

## Problem Statement

Emergency Operations Centers (EOCs) and citizens often face two critical gaps during natural and technological disasters:

1. **Fragmented Historical Intelligence:** Global disaster datasets (such as EM-DAT) suffer from severe missingness (~89% missing coordinates, ~80% missing magnitudes and economic damages), skewed casualty distributions, and incompatible magnitude scales (Richter, km/h, km²), making naive modeling unreliable.
2. **Static Response Planning:** Traditional dashboards only show past counts rather than modeling **cascading infrastructure failures** (e.g., power outage → road blockade → hospital overload → resource deficits) or translating historical risk into actionable citizen preparedness plans.

## Project Solution

The **AI Disaster Intelligence & Decision Support Platform** unifies **16,789 validated EM-DAT disaster records (2000–2026)** with a decoupled microservice architecture to serve two dedicated portals:

- **Admin EOC Command Center:** Predicts multi-target casualties and derived severity (`Low`, `Medium`, `High`, `Extreme`), retrieves top-K historical analogies via Cosine KNN, maps regional vulnerability clusters, runs **Hour 0–48 cascading simulations** with real-time WebSocket telemetry and resource deficit analysis, and compiles immutable **PDF / Markdown / CSV Situation Reports**.
- **Public Citizen Preparedness Portal:** Translates localized historical risk into interactive hazard risk scores, geospatial disaster exploration (`2dsphere` radius queries), tailored preparedness checklists, family emergency action plans, household readiness scoring, and an interactive EOC safety assistant.

---

## Main Features

Full feature specifications are documented in [docs/FEATURE_CATALOG.md](docs/FEATURE_CATALOG.md), [docs/ADMIN_FEATURES.md](docs/ADMIN_FEATURES.md), and [docs/PUBLIC_FEATURES.md](docs/PUBLIC_FEATURES.md).

### 1. Admin EOC Portal ([docs/ADMIN_FEATURES.md](docs/ADMIN_FEATURES.md))
- **Disaster Analytics Dashboard:** Time-windowed KPIs, multi-year trends, and impact aggregations.
- **Disaster Records Explorer:** Server-side paginated, searchable, filterable (country/region, disaster type, severity), and sortable EM-DAT table.
- **Impact & Severity Predictor:** Multi-output XGBoost regression + dynamic percentile-derived severity classification.
- **Historical Similarity Finder:** Cosine KNN search returning the top matching historical events with distance scores and casualty context.
- **Regional Risk Intelligence:** K-Means vulnerability clustering with interactive Leaflet geospatial hotspot overlays and anomaly breakdowns.
- **Cascading Simulation Engine (Hour 0–48):** Asynchronous step-by-step progression (landfall → utility decay → road blockades → hospital triage → KNN recovery forecast) streamed over WebSockets.
- **Resource Planner & Deficit Analyzer:** Computes required ambulances, rescue teams, medical teams, relief camps, and food units against local inventory (`EMERALD` / `AMBER` / `CRIMSON` shortfall indicators).
- **Scenario Comparison Engine:** Side-by-side comparison of saved disaster scenarios and simulation outcomes.
- **AI Situation Reports & Exports:** Immutable versioned report snapshots (`ReportSnapshot`) with non-blocking `ReportLab` PDF, Markdown, and CSV downloads.
- **Admin Operations & Comms Drawer:** Live audit activity feed and coordinator handover notes.

### 2. Public Preparedness Portal ([docs/PUBLIC_FEATURES.md](docs/PUBLIC_FEATURES.md))
- **Personal Risk Checker:** Country/region hazard frequency breakdown and localized 0–100 risk score.
- **Nearby Disaster Explorer:** Geospatial `2dsphere` radius search (`longitude`, `latitude`, `radiusKm`) for historical events.
- **Hazard Awareness Guides:** Structured safety protocols across geophysical, hydrological, meteorological, and climatological hazards.
- **Preparedness Checklist & Family Emergency Planner:** Custom household evacuation & medical action plans with print-ready EOC formatting.
- **Readiness Score Engine & Safety Assistant:** Diagnostic preparedness scoring (0–100) and conversational preparedness guidance.

---

## Methodology

1. **Data Profiling & Idempotent Ingestion:** Profiled EM-DAT records ([docs/EMDAT_SCHEMA_ANALYSIS.md](docs/EMDAT_SCHEMA_ANALYSIS.md)), resolved missing coordinates via 252 ISO country centroids, preserved missingness indicators (`deaths_is_missing`), fixed inverted timelines, and bulk-loaded `16,789` records into MongoDB Atlas ([docs/DATABASE_DESIGN.md](docs/DATABASE_DESIGN.md)).
2. **Leakage-Free Preprocessing & Feature Engineering:** Built a scikit-learn `DisasterPreprocessor` ([docs/ML_DESIGN.md](docs/ML_DESIGN.md)) featuring **K-Fold Smoothed Target Encoding**, **Group-wise Magnitude Normalization** (per disaster type), **Cyclic Month Encoding** ($\sin/\cos$), and **Disaster Duration (`duration_days`)** under strict chronological train/test splits.
3. **Derived Severity & Similarity Modeling:** Trained multi-target **XGBoost** log-scale regressors ($z = \ln(y + 1)$) paired with dynamic percentile thresholds for severity classes, **Cosine KNN** for historical event analogy retrieval, and **K-Means ($K=4$)** for subregional vulnerability clustering.
4. **Decoupled Service Orchestration:** Separated the **Next.js 16** frontend, **FastAPI** core gateway/simulation backend, and **FastAPI** ML inference microservice ([ARCHITECTURE.md](ARCHITECTURE.md), [docs/API_SPEC.md](docs/API_SPEC.md)).
5. **Cascading Simulation & Reporting:** Implemented Hour 0–48 state transitions with dual-redundant REST + WebSocket updates, infrastructure-scaled `ResourceEngine` deficit formulas, and threadpool-offloaded `ReportLab` PDF rendering.
6. **Containerization & Cloud CI/CD:** Packaged all services into non-root Docker images with health checks, centralized environment-driven API/WS URLs, GitHub Actions CI, and production deployment across **Vercel**, **Render**, and **MongoDB Atlas** ([docs/DEPLOYMENT_ARCHITECTURE.md](docs/DEPLOYMENT_ARCHITECTURE.md)).

---

## Technical Stack & Key Terms

| Layer | Technologies & Concepts |
| :--- | :--- |
| **Frontend** | Next.js 16 (App Router, Standalone Build), React 19, TypeScript, Tailwind CSS v4, Leaflet / React-Leaflet, Recharts, Lucide Icons, WebSocket Client |
| **Core Backend** | FastAPI, Uvicorn (ASGI), Pydantic v2 & `pydantic-settings`, Motor (Async MongoDB Driver), `python-jose` (HS256 JWT), `passlib` (`bcrypt`), HTTPOnly Refresh Cookies (`SameSite=None; Secure`), `ReportLab` PDF Engine, `httpx` |
| **ML Microservice** | XGBoost, LightGBM, Scikit-Learn (Cosine KNN, K-Means, `StandardScaler`), `joblib` Model Registry, Pandas, NumPy, K-Fold Out-of-Fold Target Encoding |
| **Database** | MongoDB Atlas (14 collections, `2dsphere` geospatial indexes, compound query indexes) |
| **DevOps & Cloud** | Docker (Multi-stage builds, non-root users), Docker Compose, GitHub Actions CI, Render (Docker Web/Private Services), Vercel |

---

## System & Deployment Architecture

```mermaid
graph TD
    UI["Vercel: Next.js 16 Frontend"] -->|HTTPS / WSS| API["Render: FastAPI Core Backend"]
    API -->|Internal HTTP| ML["Render: ML Inference Service (.joblib)"]
    API -->|Motor Async TLS| DB[("MongoDB Atlas: disaster_db")]
```

- **Full System Architecture:** [ARCHITECTURE.md](ARCHITECTURE.md)
- **Container & Cloud Deployment Architecture:** [docs/DEPLOYMENT_ARCHITECTURE.md](docs/DEPLOYMENT_ARCHITECTURE.md)

---

## Setup & Installation

### Option 1: Run with Docker Compose (Recommended)

**Prerequisites:** Docker Desktop (or Docker Engine + Compose v2) and a MongoDB Atlas cluster.

1. **Clone the repository and create `.env`:**
   ```bash
   git clone https://github.com/ahana4banerjee/AI-Disaster-Orchastrator.git
   cd AI-Disaster-Orchastrator
   cp .env.example .env
   ```
2. **Configure `.env`:** Set `MONGO_URI` (your MongoDB Atlas URI) and `JWT_SECRET_KEY` (a strong random 64-char hex string).
3. **Validate and start all containers:**
   ```bash
   docker compose config -q
   docker compose up --build
   ```
4. **Access the containerized services:**
   - Frontend: `http://localhost:3000`
   - Backend API & Swagger: `http://localhost:8000/docs`
   - ML Service (internal `disaster_net` at `http://ml_service:8001`)

---

### Option 2: Run Locally Without Docker

**Prerequisites:** Python `3.10+`, Node.js `20+` & `npm`, and MongoDB Atlas URI.

1. **Clone and configure environment:**
   ```bash
   git clone https://github.com/ahana4banerjee/AI-Disaster-Orchastrator.git
   cd AI-Disaster-Orchastrator
   cp .env.example .env
   ```
   Populate `MONGO_URI` and `JWT_SECRET_KEY` in `.env`.

2. **Set up Python virtual environment & install dependencies:**
   ```bash
   python -m venv .venv
   # Windows:
   .venv\Scripts\activate
   # macOS / Linux:
   source .venv/bin/activate

   pip install -r backend/requirements.txt
   pip install -r ml_service/requirements.txt
   ```

3. **Initialize MongoDB indexes & seed data (first-time setup):**
   ```bash
   python scripts/db_init.py
   python scripts/ingest_data.py --csv data/raw/public_emdat_custom_request_2026-06-16_b4cec7bb-ec36-4c87-9762-f7cc13e97076.csv
   python scripts/run_clustering.py
   ```

4. **Start the ML Service (Terminal 1):**
   ```bash
   cd ml_service
   uvicorn main:app --reload --host 127.0.0.1 --port 8001
   ```

5. **Start the Core Backend (Terminal 2):**
   ```bash
   cd backend
   uvicorn app.main:app --reload --host 127.0.0.1 --port 8000
   ```

6. **Start the Frontend (Terminal 3):**
   ```bash
   cd frontend
   npm ci
   npm run dev
   ```

7. **Open in browser:**
   - Frontend: [http://localhost:3000](http://localhost:3000)
   - Backend Docs: [http://localhost:8000/docs](http://localhost:8000/docs)
   - ML Service Docs: [http://localhost:8001/docs](http://localhost:8001/docs)

---

## Documentation Index

| Document | Description |
| :--- | :--- |
| [ARCHITECTURE.md](ARCHITECTURE.md) | System topology, backend/ML/DB design, and simulation workflows |
| [docs/DEPLOYMENT_ARCHITECTURE.md](docs/DEPLOYMENT_ARCHITECTURE.md) | Dockerfiles, Docker Compose, Render, Vercel, Env Vars, and CI/CD |
| [ROADMAP.md](ROADMAP.md) | Phase 0–8 completed milestones and Phase 9+ roadmap |
| [CONTEXT.md](CONTEXT.md) | Technical decisions, dataset insights, and resolved engineering challenges |
| [docs/API_SPEC.md](docs/API_SPEC.md) | FastAPI REST & WebSocket endpoint specifications |
| [docs/DATABASE_DESIGN.md](docs/DATABASE_DESIGN.md) | MongoDB Atlas collections, schemas, and indexes |
| [docs/ML_DESIGN.md](docs/ML_DESIGN.md) | ML pipelines, feature engineering, metrics, and resource formulas |
| [docs/EMDAT_SCHEMA_ANALYSIS.md](docs/EMDAT_SCHEMA_ANALYSIS.md) | EM-DAT dataset profiling and missingness analysis |
| [docs/ADMIN_FEATURES.md](docs/ADMIN_FEATURES.md) | Admin EOC portal feature specifications |
| [docs/PUBLIC_FEATURES.md](docs/PUBLIC_FEATURES.md) | Public Citizen Preparedness portal specifications |
| [docs/FEATURE_CATALOG.md](docs/FEATURE_CATALOG.md) | Complete platform feature inventory |
| [docs/UI/DESIGN_SYSTEM.md](docs/UI/DESIGN_SYSTEM.md) | Design tokens, typography, and component primitives |
| [docs/UI/UI_UX_DESIGN.md](docs/UI/UI_UX_DESIGN.md) | Layout and user experience guidelines |

---

## Future Upgrades

- **Phase 9 — LLM & RAG Safety Ingestion Pipeline:** Vector database (ChromaDB/Milvus) indexing FEMA/NDMA manuals for dynamic RAG-powered safety checklists, family plans, and conversational EOC assistance.
- **Real-Time Hazard Feeds:** Webhook ingestion from **USGS** (earthquakes) and **WMO/NOAA** (cyclones/floods) to trigger automated risk alerts.
- **Redis Prediction Caching:** Query-hash caching for recurring prediction and dashboard aggregation requests.
- **Interactive SHAP Explainability:** Visual per-feature Shapley attribution charts on the Admin Predictor view.
- **ESLint Strictness Refactoring:** Clean up remaining pre-existing TypeScript `any` annotations and React 19 `set-state-in-effect` patterns across Phase 1–7 frontend pages.

---

## Author

**Ahana Banerjee**  
GitHub: [@ahana4banerjee](https://github.com/ahana4banerjee)
JNTUH, 4th year, ECE
