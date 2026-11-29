# Vercel Deployment Guide (Frontend)

## Architecture

The Next.js 16 frontend (`frontend/`) is hosted on **Vercel** and communicates directly with the public **Render** backend URL over HTTPS (`NEXT_PUBLIC_API_URL`) and WSS (`NEXT_PUBLIC_WS_URL`).

- **Internal ML Service URLs are never exposed to the browser.**
- `frontend/next.config.ts` enables `output: "standalone"` only when `DOCKER_BUILD=true`, preserving Vercel's native build pipeline.

---

## Vercel Project Configuration

1. Import the GitHub repository in the **Vercel Dashboard**.
2. Set **Root Directory** to `frontend`.
3. Keep the default **Framework Preset**: `Next.js`.
4. Build & Install commands (defaults):
   - Install Command: `npm ci`
   - Build Command: `npm run build`

---

## Required Environment Variables (Vercel)

Configure these in **Project Settings -> Environment Variables** for **Production** and **Preview**:

| Variable | Example Value | Notes |
| :--- | :--- | :--- |
| `NEXT_PUBLIC_API_URL` | `https://disaster-backend.onrender.com` | Public HTTPS URL of your Render backend (no trailing slash). |
| `NEXT_PUBLIC_WS_URL` | `wss://disaster-backend.onrender.com` | Optional; if omitted, `frontend/src/lib/api.ts` derives `wss://` from `NEXT_PUBLIC_API_URL`. |

> **Security:** Never add `MONGO_URI` or `JWT_SECRET_KEY` to Vercel environment variables.

---

## Cross-Origin Authentication & CORS

Because the frontend (`https://<your-app>.vercel.app`) and backend (`https://<your-backend>.onrender.com`) run on different origins:

1. On the Render backend, set:
   - `ENVIRONMENT=production` (enables `Secure` and `SameSite=None` on the HTTPOnly `refresh_token` cookie).
   - `FRONTEND_ORIGIN=https://<your-app>.vercel.app` (comma-separated if multiple domains).
   - `FRONTEND_ORIGIN_REGEX=^https://.*\.vercel\.app$` (optional, to allow Vercel Preview deployments).

---

## Continuous Deployment

Vercel's native GitHub integration automatically handles deployments:
- **Pull Requests / feature branches** -> **Preview Deployment**
- **Merges to `main`** -> **Production Deployment**
