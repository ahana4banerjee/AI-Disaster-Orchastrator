# Docker Setup & Local Container Orchestration Guide

## Overview

The platform is containerized into three decoupled services orchestrated by [docker-compose.yml](file:///d:/Projects/Personal/AI-Disaster-Orchastrator/docker-compose.yml):

1. **`ml_service`** (`ml_service/Dockerfile`) — FastAPI ML inference microservice serving pre-trained `.joblib` models on internal port `8001` (not published to the host by default).
2. **`backend`** (`backend/Dockerfile`) — Core FastAPI API and WebSocket gateway on port `8000`, communicating with `ml_service` over the internal `disaster_net` bridge network (`http://ml_service:8001`) and connecting externally to **MongoDB Atlas**.
3. **`frontend`** (`frontend/Dockerfile`) — Multi-stage Next.js 16 standalone production server on port `3000`, calling the browser-facing backend URL (`NEXT_PUBLIC_API_URL` / `NEXT_PUBLIC_WS_URL`).

> **Note:** MongoDB remains external (MongoDB Atlas), and Redis is not included because the current runtime does not require Redis.

---

## Prerequisites

1. **Docker Desktop** (or Docker Engine + Docker Compose v2) installed and **running**.
2. Root `.env` file created from `.env.example`:
   ```bash
   cp .env.example .env
   ```
3. Populate `MONGO_URI` and `JWT_SECRET_KEY` in `.env` with your MongoDB Atlas connection string and a strong random secret.

---

## Running Locally with Docker Compose

Validate the Compose configuration:

```bash
docker compose config -q
```

Build and start all containers:

```bash
docker compose up --build
```

Run in detached mode:

```bash
docker compose up --build -d
```

Check container health and logs:

```bash
docker compose ps
docker compose logs -f backend ml_service frontend
```

Stop and remove containers:

```bash
docker compose down
```

---

## Startup Order & Health Checks

1. `ml_service` starts first and exposes `GET /health` on `127.0.0.1:8001`.
2. `backend` waits for `ml_service` (`condition: service_healthy`), connects to MongoDB Atlas, and exposes `GET /health` on `0.0.0.0:8000`.
3. `frontend` waits for `backend` (`condition: service_healthy`) and serves the Next.js production app on `0.0.0.0:3000`.

All three images run as **non-root users** (`mluser`, `appuser`, `nextjs`) and exclude `.env` files via `.dockerignore`.
