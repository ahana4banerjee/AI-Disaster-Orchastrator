# Environment Variables Reference

Templates are provided in:
- Root: [.env.example](file:///d:/Projects/Personal/AI-Disaster-Orchastrator/.env.example)
- Backend: [backend/.env.example](file:///d:/Projects/Personal/AI-Disaster-Orchastrator/backend/.env.example)
- ML Service: [ml_service/.env.example](file:///d:/Projects/Personal/AI-Disaster-Orchastrator/ml_service/.env.example)
- Frontend: [frontend/.env.example](file:///d:/Projects/Personal/AI-Disaster-Orchastrator/frontend/.env.example)

> **Security Rule:** Never commit `.env` files, never expose `MONGO_URI` or `JWT_SECRET_KEY` via `NEXT_PUBLIC_*`, and never log secrets.

---

## Backend (`backend/app/core/config.py`)

| Variable | Required | Default | Description |
| :--- | :--- | :--- | :--- |
| `PORT` | No | `8000` | HTTP/WebSocket bind port (automatically injected by Render). |
| `ENVIRONMENT` | No | `development` | Set to `production` on Render to enable `Secure` + `SameSite=None` cookies. |
| `MONGO_URI` | **Yes** | — | MongoDB Atlas SRV connection string. |
| `DATABASE_NAME` | No | `disaster_db` | Fallback database name if omitted from `MONGO_URI`. |
| `JWT_SECRET_KEY` | **Yes** | — | Secret key for signing JWT access/refresh tokens (`SECRET_KEY` also accepted). |
| `JWT_ALGORITHM` | No | `HS256` | JWT signing algorithm (`ALGORITHM` also accepted). |
| `ACCESS_TOKEN_EXPIRE_MINUTES` | No | `15` | Access token lifetime in minutes. |
| `REFRESH_TOKEN_EXPIRE_DAYS` | No | `7` | Refresh token cookie lifetime in days. |
| `FRONTEND_ORIGIN` | No | `http://localhost:3000` | Comma-separated allowed CORS origins (e.g. Vercel production URL). |
| `FRONTEND_ORIGIN_REGEX` | No | `None` | Optional regex for dynamic origins (e.g. `^https://.*\.vercel\.app$`). |
| `ML_SERVICE_URL` | No | `http://localhost:8001` | Base URL for backend-to-ML HTTP requests (`http://ml_service:8001` in Docker). |
| `COOKIE_SECURE` | No | Auto (`true` in prod) | Explicit override for refresh cookie `Secure` flag. |
| `COOKIE_SAMESITE` | No | Auto (`none` in prod) | Explicit override for refresh cookie `SameSite` policy. |

## ML Service (`ml_service/`)

| Variable | Required | Default | Description |
| :--- | :--- | :--- | :--- |
| `PORT` | No | `8001` | FastAPI listen port inside container / Render. |
| `MODEL_REGISTRY_PATH` | No | `models/registry` | Directory containing serialized `.joblib` model artifacts. |

## Frontend (`frontend/src/lib/api.ts`)

| Variable | Required | Default | Description |
| :--- | :--- | :--- | :--- |
| `NEXT_PUBLIC_API_URL` | No | `http://localhost:8000` | Public backend HTTP/HTTPS base URL. |
| `NEXT_PUBLIC_WS_URL` | No | Derived from `NEXT_PUBLIC_API_URL` | Public WebSocket base URL (`ws://` or `wss://`). |
