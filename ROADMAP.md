# Project Implementation Roadmap
## AI Disaster Intelligence & Decision Support Platform

This document outlines the step-by-step engineering roadmap for building the platform from scratch. The phases are structured to establish data integrity first, compile core ML estimators, develop API services, deploy user dashboards, and establish hosting templates.

Each phase contains specific goals, dependencies, deliverables, risks, and criteria. Use this roadmap to trigger phases sequentially (e.g., *"Start Phase 1"*).

---

## Roadmap Overview

```
[Phase 0: Research] ---> [Phase 1: Pipeline] ---> [Phase 2: ML Base]
                                                        |
[Phase 5: Scenarios] <-- [Phase 4: Public] <--- [Phase 3: Admin]
         |
         v
[Phase 6: Simulation] ---> [Phase 7: Reports] ---> [Phase 8: Deploy]
```

---

## Phase 0: Research & Data Understanding

### Goals
* Analyze the EM-DAT database schema to identify data skewness, coordinate distributions, and cardinality levels.
* Formulate baseline target-scaling thresholds for severity calculations.
* Perform Exploratory Data Analysis (EDA) on magnitude ranges across various disaster subgroups (Geophysical vs. Meteorological).

### Deliverables
* **EDA Notebook**: `notebooks/01_eda_emdat.ipynb` containing distribution plots, correlation tables, and missing value ratios.
* **Feature Catalog**: Document mapping raw CSV columns to engineered model feature candidates.

### Dependencies
* Access to raw custom EM-DAT request CSV: `data/raw/public_emdat_custom_request_2026-06-16_b4cec7bb-ec36-4c87-9762-f7cc13e97076.csv`.

### Metrics & Complexity
* **Estimated Complexity**: Low (1-2 days)
* **Risks**: Magnitudes are missing or scale-incompatible across subgroups, requiring segmented normalizations.
* **Success Criteria**: Clear definition of the composite `Severity Class` labeling rule (Equation detailed in `ML_DESIGN.md`).

---

## Phase 1: Data Ingestion & Pipeline

### Goals
* Setup the local MongoDB Atlas credentials and write asynchronous ingestion engines.
* Implement data cleaning layers (missing coordinates resolved, zero-imputations for deaths).
* Establish a modular Python pipeline that reads the raw CSV and writes clean JSON documents to the database.

### Deliverables
* **Database Init Scripts**: Configuration files creating collections and building compound and 2dsphere indexes.
* **Ingestion Script**: `scripts/ingest_data.py` (asynchronous bulk write operations utilizing the Motor driver).
* **Validation Tests**: Pydantic schema validation tests confirming zero database pollution.

### Dependencies
* Successful completion of Phase 0.
* Active MongoDB Atlas connection string configuration.

### Metrics & Complexity
* **Estimated Complexity**: Medium (2-3 days)
* **Risks**: Bulk ingestion runs can exhaust local memory limits if records are not batched correctly.
* **Success Criteria**: 100% of EMDAT CSV records mapped, cleaned, and verified within the `disaster_records` collection.

---

## Phase 2: Machine Learning Foundation

### Goals
* Code and train the core supervised and unsupervised estimators:
  * Baseline Multiclass LightGBM Classifier (Severity Class benchmark).
  * Production Derived Severity Classifier (Derived severity from multi-output XGBoost Regressors: Deaths, Total Affected, Adjusted Damages).
  * Cosine Similarity KNN model (Analog Searches).
* Export pretrained scaling pipelines, leakage-free K-Fold target encoders, and model wrappers.

### Deliverables
* **Training Script**: `ml_service/train.py` which runs time-series splits validation.
* **Model Registry Binaries**: Serialized models (`.joblib` format) written to `ml_service/models/registry/`.
* **Evaluation Report**: Text log showing macro-F1 scores, confusion matrices, and feature importances.

### Dependencies
* Successful completion of Phase 1.

### Metrics & Complexity
* **Estimated Complexity**: High (4-5 days)
* **Risks**: Target variables (casualties/economic loss) are heavily right-skewed and missingness in physical magnitudes is high in recent periods, which can lead to overfitting or prediction collapse if target leakage and time-series gaps are not handled.
* **Success Criteria**: Production Derived XGBoost model achieves a Test F1-macro score $\ge 0.43$ (outperforming the baseline LightGBM multiclass classifier F1-macro of $\sim 0.38$) on chronological splits while maintaining balanced precision and recall on the Extreme class.

---

## Phase 3: Core API & Admin Portal Basics

### Goals
* Initialize the Next.js frontend repository using Tailwind CSS.
* Initialize the FastAPI backend structure (Routers, OAuth2 security layers, Pydantic schemas).
* Create the Admin Portal landing dashboard layout, building KPIs and paginated disaster record grids.

### Deliverables
* **Next.js Base Repository**: Structure containing global themes, routing layouts, and Tailwind primitives.
* **FastAPI Core App**: API Gateway running with uvicorn workers, serving `/api/v1/auth` and `/api/v1/admin/records`.
* **Admin Dashboard UI**: Responsive view containing high-level analytics cards and record filter forms.

### Dependencies
* Successful completion of Phase 2 (ML model targets finalized).

### Metrics & Complexity
* **Estimated Complexity**: High (5-6 days)
* **Risks**: CORS configurations or token storage details can create connection issues between Next.js and FastAPI.
* **Success Criteria**: Stable JWT login workflow; Admin dashboard loads paginated EM-DAT records in $< 100\text{ms}$.

---

## Phase 4: Public Portal & Readiness Checker

### Goals
* Build the citizen-facing public portal components.
* Implement the Personal Risk Checker (regional hazard index cards).
* Build the Preparedness Checklist and questionnaire components, calculating user readiness scores (0-100).

### Deliverables
* **Public Dashboard UI**: Maps and trend views built using Recharts libraries.
* **Readiness Components**: Interactive questionnaires saving answers to MongoDB `readiness_profiles`.
* **Emergency Planner UI**: Family configuration forms producing printable checklist PDFs.

### Dependencies
* Successful completion of Phase 3.

### Metrics & Complexity
* **Estimated Complexity**: Medium (3-4 days)
* **Risks**: Unauthenticated public queries could overload aggregation pipelines if caching is not implemented.
* **Success Criteria**: Public users can input coordinates or country names and receive localized hazard insights in $< 50\text{ms}$.

---

## Phase 5: Scenario Template Engine

### Goals
* Implement the administrative Scenario Creator, allowing operators to construct and save hypothetical disaster parameters.
* Code the side-by-side scenario comparison utility, showing forecasted casualties and required logistics.

### Deliverables
* **Scenario Router**: FastAPI endpoints `/api/v1/scenarios` (POST/GET).
* **Comparison UI**: Grid view displaying side-by-side impact cards, highlight-color matching predicted risk severity.
* **Database Collection**: Active write pathways to the `scenarios` collection.

### Dependencies
* Successful completion of Phase 4.

### Metrics & Complexity
* **Estimated Complexity**: Medium (2-3 days)
* **Risks**: User interface layout breaks when comparing more than 3 scenarios on smaller monitor screens.
* **Success Criteria**: Admin operators can create, save, and compare up to 4 scenarios side-by-side.

---

## Phase 6: Asynchronous Simulation Engine (Completed)

### Goals
* Implement the step-by-step cascading simulator executing temporal progression logic (Hour 0 to Hour 48). [DONE]
* Establish FastAPI WebSocket endpoints to stream step executions dynamically. [DONE]
* Build transit SVG map overlays, health stress trackers, and KNN restoration forecasting. [DONE]
* Connect predicted outputs to the Resource Recommendation Engine, calculating vehicle and supply deficits. [DONE]

### Deliverables
* **Simulation Core Runner**: `backend/app/services/timeline_engine.py` and `simulation_manager.py` processing cascading multipliers. [DONE]
* **Resource Recommendation & Deficit Engine**: `backend/app/services/resource_engine.py`, `backend/app/api/v1/endpoints/resources.py`, and `resource_plans` persistence. [DONE]
* **WebSocket Router**: `/api/v1/simulations/{id}/ws` serving step and resource deficit updates. [DONE]
* **Resource UI Dashboard**: `/admin/resources` progress tracking screens showing status bars (Emerald, Amber, Crimson) for logistics shortfalls and timeline evolution. [DONE]

### Dependencies
* Successful completion of Phase 5.

### Metrics & Complexity
* **Estimated Complexity**: High (5-6 days)
* **Risks**: WebSocket channels are vulnerable to connection dropouts, necessitating clean client reconnect mechanisms.
* **Success Criteria**: WebSocket streams 4 temporal steps consecutively, rendering log outputs and deficits dynamically on client panels.

---

## Phase 7: AI Situation Report & Exports (Completed)

### Goals
* Write the Markdown, CSV, and immutable snapshot report compiler summarizing active or completed simulation runs, resource plans, key operational warnings, and AI/ML data provenance. [DONE]
* Build the non-blocking threadpool PDF renderer (`reportlab`) streaming multi-page EOC PDFs to the client dashboard in `< 3 seconds`. [DONE]
* Admin Operations & Communication Side Portal displaying live multi-admin operations from `admin_audit_logs` and coordinator handover notes. [DONE]

### Deliverables
* **Report compiler & renderer service**: `backend/app/services/report_generator.py` compiling immutable `ReportSnapshot` payloads to Markdown, structured CSV, and multi-page EOC PDFs. [DONE]
* **FastAPI Endpoints**: `POST/GET /api/v1/reports/`, `GET /api/v1/reports/{id}`, `/pdf`, `/markdown`, `/csv`, and `DELETE /api/v1/reports/{id}` with `admin_audit_logs` tracking. [DONE]
* **UI Export & SitRep Portal**: `/admin/reports` live compiler, snapshot preview, and authenticated PDF/Markdown/CSV downloads + quick links from `/admin/simulation` and `/admin/resources`. [DONE]

### Dependencies
* Successful completion of Phase 6.

### Metrics & Complexity
* **Estimated Complexity**: Medium (2-3 days)
* **Risks**: HTML-to-PDF rendering engines (like Weasyprint or ReportLab) can block FastAPI event loops if not executed on threadpools.
* **Success Criteria**: Generation and download of a multi-page situation report PDF completes in $< 3\text{ seconds}$ from query trigger.

---

## Phase 8: Containerization, CI/CD & Deployment Preparation (Repository Ready)

### Goals
* Containerize the Next.js frontend, FastAPI backend, and ML inference service with non-root users and health checks. [DONE]
* Finalize `docker-compose.yml` for local orchestration (`ml_service`, `backend`, `frontend`) with external MongoDB Atlas. [DONE]
* Standardize frontend API/WebSocket URLs (`NEXT_PUBLIC_API_URL`, `NEXT_PUBLIC_WS_URL`) and backend cross-origin CORS/cookie settings. [DONE]
* Prepare `render.yaml`, Vercel deployment guide, and `.github/workflows/ci.yml` CI pipeline. [DONE]
* Execute manual cloud deployment to Render, Vercel, and MongoDB Atlas production. [MANUAL]

### Deliverables
* **Dockerfiles & Compose**: `backend/Dockerfile`, `ml_service/Dockerfile`, `frontend/Dockerfile`, `.dockerignore` files, and `docker-compose.yml`. [DONE]
* **Cloud & CI/CD Configs**: `render.yaml`, `.github/workflows/ci.yml`, `.env.example` templates, and `docs/{DOCKER_SETUP,VERCEL_DEPLOYMENT,RENDER_DEPLOYMENT,CI_CD,ENVIRONMENT_VARIABLES,PHASE_8_COMPLETION_REPORT}.md`. [DONE]

### Dependencies
* Successful completion of Phase 7.

### Metrics & Complexity
* **Estimated Complexity**: Medium (3-4 days)
* **Risks**: ML containers can exceed default Docker memory configurations due to heavy model binaries.
* **Success Criteria**: Entire system boots from a single command (`docker-compose up`); Cached prediction API latencies drop below $5\text{ms}$.

---

## Phase 9: LLM & RAG Safety Ingestion Pipeline

### Goals
* Integrate Retrieval-Augmented Generation (RAG) and external LLM orchestration layers to dynamically query, extract, and compile hazard safety checklists, readiness assessment questions, regional awareness guides, personalized family action plans, and conversational assistant query replies.
* Transition from deterministic dataset-derived rule templates to dynamic agentic planning modules.

### Deliverables
* **RAG Pipeline Orchestrator**: Local vector database (e.g., ChromaDB or Milvus) indexing global emergency response manuals, safety handbooks, and FEMA guidelines.
* **LLM Checklist & Plan Ingestion Routes**: 
  * `/api/v1/public/preparedness/checklist/rag` and `/api/v1/public/readiness/questions/rag` leveraging external LLMs for local checklists and quizzes.
  * `/api/v1/public/family-plan/generate/rag` utilizing LLMs to synthesize customized family response protocols based on user inputs (pets, medical requirements, route notes).
* **Conversational RAG Chatbot Endpoint**: Upgrade `/api/v1/public/ai-assistant/chat` to `/api/v1/public/ai-assistant/chat/rag` combining semantic vector search over safety handbooks with dynamic contextual responses.

### Dependencies
* Complete deployment of Phase 8.
* Configured LLM API keys (e.g., Gemini, OpenAI) and Vector Store configurations.




