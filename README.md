# Fleet Status API

Small Flask service built to practise **Docker** and **CI/CD with GitHub Actions**.
It serves a summary of a sample vehicle list (fake data) with health and Prometheus-style metrics endpoints.

## Endpoints
| Path | Purpose |
|---|---|
| `GET /health` | liveness check |
| `GET /api/summary` | totals by status and type |
| `GET /api/vehicles/<plate>` | one vehicle (spaces / case ignored) |
| `GET /metrics` | Prometheus text format |

## Run locally
```bash
docker compose up --build
curl http://localhost:8000/api/summary
```
Without Docker: `pip install -r requirements-dev.txt && pytest && flask --app app.main run`

## Docker design
- Multi-stage build: dependencies in a build stage, small `python:3.12-slim` runtime.
- Runs as a non-root user (uid 10001), read-only root filesystem in compose.
- `HEALTHCHECK` calls `/health`; gunicorn serves the app.

## CI/CD (`.github/workflows/ci.yml`)
1. **test** - ruff lint + pytest on Python 3.11 and 3.12.
2. **docker** - builds the image with Buildx (cache), runs it and curls `/health` and `/api/summary`.
3. On push to `main` the image is pushed to GitHub Container Registry (`ghcr.io/<owner>/fleet-status-api`).

## Next steps
Add Terraform for the VPS, Prometheus + Grafana monitoring, then deploy to a local Kubernetes cluster.
