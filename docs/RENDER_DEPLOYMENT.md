# Render Deployment Guide (Backend & ML Service)

## Architecture

Render hosts two Docker-based services defined in [render.yaml](file:///d:/Projects/Personal/AI-Disaster-Orchastrator/render.yaml):

```text
Frontend (Vercel) --HTTPS/WSS--> disaster-backend (Render Web Service)
                                        |
                                        +--> MongoDB Atlas (External)
                                        +--> disaster-ml-service (Render Private Service)
```

- **`disaster-backend`**: Public FastAPI web service (`backend/Dockerfile`) with WebSocket support and `/health` check.
- **`disaster-ml-service`**: Private FastAPI ML inference service (`ml_service/Dockerfile`) bundling the pre-trained `.joblib` model registry (`ml_service/models/registry/`). Models are **never** retrained at container startup.

---

## Option A: Blueprint Deployment (Recommended for Starter+ Plans)

1. In the **Render Dashboard**, click **New -> Blueprint** and connect your GitHub repository.
2. Render reads `render.yaml` and creates `disaster-ml-service` (`type: pserv`) and `disaster-backend` (`type: web`).
3. Populate the `sync: false` secrets when prompted:
   - `MONGO_URI`: Your MongoDB Atlas SRV connection string.
   - `FRONTEND_ORIGIN`: Your Vercel production URL (e.g., `https://your-app.vercel.app`).
   - `FRONTEND_ORIGIN_REGEX`: `^https://.*\.vercel\.app$` (optional, for Vercel previews).

---

## Option B: Render Free Plan Alternative

Render Private Services (`type: pserv`) require a paid plan. If deploying on the **Render Free** tier:

1. Change `disaster-ml-service` in `render.yaml` (or create it manually in the Render Dashboard) with `type: web` instead of `type: pserv`.
2. Set `ML_SERVICE_URL` on `disaster-backend` to the `https://disaster-ml-service.onrender.com` URL assigned by Render.
3. Note that Free tier web services spin down after inactivity, which can add cold-start latency on the first prediction or simulation request.

---

## Continuous Deployment After CI

`render.yaml` sets `autoDeploy: false` so broken commits do not deploy automatically:
- **Recommended:** In each Render service's **Settings -> Build & Deploy**, enable **Auto-Deploy: After CI Checks Pass**.
- **Alternative:** Create a Render **Deploy Hook** URL, store it as a GitHub Actions repository secret (`RENDER_DEPLOY_HOOK_BACKEND` / `RENDER_DEPLOY_HOOK_ML`), and trigger it only on `main` after `docker-build` succeeds. Never hardcode deploy hook URLs in the repository.
