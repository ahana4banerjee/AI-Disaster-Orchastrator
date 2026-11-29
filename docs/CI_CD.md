# CI/CD Pipeline Documentation

## Overview

The GitHub Actions workflow is defined in [.github/workflows/ci.yml](file:///d:/Projects/Personal/AI-Disaster-Orchastrator/.github/workflows/ci.yml) and runs automatically on:
- `push` to `main` and `develop`
- `pull_request` targeting `main`

---

## Pipeline Jobs

1. **`backend-test`**
   - Sets up Python 3.10 with pip caching for `backend/requirements.txt`.
   - Validates `app.main:app` imports and Pydantic `Settings` initialization with CI-only non-production dummy variables.
   - Executes `python -m unittest discover -s tests -v` (110 backend unit & API tests).

2. **`ml-test`**
   - Sets up Python 3.10 with pip caching for `ml_service/requirements.txt`.
   - Verifies all required serialized `.joblib` model artifacts exist in `ml_service/models/registry/`.
   - Executes `python -m unittest discover -s tests -v` (12 ML unit tests).
   - Runs a live FastAPI `TestClient` smoke check against `/health`, `/predict/`, and `/similarity/` without retraining models.

3. **`frontend-check`**
   - Sets up Node.js 20 with npm caching for `frontend/package-lock.json`.
   - Installs dependencies with `npm ci`.
   - Runs `npm run lint` (ESLint) and `npm run build` (`next build`).

4. **`docker-build`** (runs after `backend-test`, `ml-test`, and `frontend-check`)
   - Validates `docker compose config -q`.
   - Builds the `backend`, `ml_service`, and `frontend` Docker images using GitHub Actions Buildx cache (`type=gha`).

---

## Continuous Deployment Strategy

- **Frontend (Vercel):** Uses Vercel's native GitHub integration (PRs -> Preview Deployments, `main` -> Production Deployment).
- **Backend & ML Service (Render):** Configured with `autoDeploy: false` in `render.yaml`. Enable **Auto-Deploy: After CI Checks Pass** in the Render Dashboard (or trigger a GitHub secret Deploy Hook on `main` pushes).
