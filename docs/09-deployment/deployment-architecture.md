# Deployment Architecture

**Document ID:** DEP-003

## 1. Topology (single host or small cluster, Docker Compose baseline)

```text
Internet
  │ 443
  ▼
Reverse proxy (TLS, rate limit at edge optional)
  ├── /         → web (Next.js, port 3000)
  ├── /api/*    → api (FastAPI, port 8000)
  └── /storage* not exposed publicly; signed URLs go through API proxy or
                 storage public endpoint with short-lived signature
Internal network only:
  api, worker, beat, postgres:5432, redis:6379, minio:9000/9001
Volumes:
  pgdata, miniodata, redisdata (optional), app logs via stdout
```

The baseline is Docker Compose with services: `proxy`, `web`, `api`, `worker`,
`beat`, `postgres`, `redis`, `minio`. This is enough for the target scale.
Kubernetes or managed services can replace it later without code changes.

## 2. Services and Scaling

| Service | Replicas (prod) | Scales on | Notes |
|---|---|---|---|
| web | 1–2 | CPU/requests | Stateless |
| api | 2 | CPU/requests | Stateless; sessions in Redis |
| worker | 2–4 (default 4) | Queue length | `processing`, `ocr`, `ai`, `reports` queues |
| beat | 1 | — | Only one instance |
| postgres | 1 (+ standby optional) | — | Backed up |
| redis | 1 | — | Queue and sessions; persistence optional, sessions can be lost on restart (users re-login) |
| minio | 1 | — | Or external S3 |

## 3. Build and Release

1. CI builds images `web`, `api`, `worker` with the same backend image for api
   and worker (different commands), tagged `vX.Y.Z` and commit SHA.
2. Push to registry (private).
3. Deploy: pull images → run DB migrations (`alembic upgrade head`) as a
   one-shot job → restart api/worker/web with rolling restart → run health
   checks (`/health/ready`, web 200) → keep previous images for rollback.
4. Rollback: redeploy previous tag. Migrations must be backward compatible
   with one previous version (NFR-OPS-05).

## 4. Secrets and Config Injection

Per environment, secrets are injected as env vars from the platform secret
store. Images contain no `.env`.

## 5. Network Rules

| Component | Public | Ports |
|---|---|---|
| proxy | Yes | 80, 443 |
| web | No | 3000 |
| api | No | 8000 |
| worker/beat | No | — |
| postgres | No | 5432 |
| redis | No | 6379 |
| minio | No | 9000 (API), 9001 (console, restricted) |

## 6. Database Migrations

- Alembic; `alembic upgrade head` before app start.
- Migrations are forward-only. Rolling back = restore backup or previous image
  with backward-compatible schema.
- Seed script (`seed_roles_permissions_settings`) idempotent.

## 7. Static Assets and Frontend

- Next.js built image. Public config baked at build or injected runtime via
  `/config.js` (choose env at build per environment; simplest: separate build
  per environment, documented).

## 8. Worker Queues

| Queue | Tasks | Concurrency |
|---|---|---|
| processing | process_resume (text + extraction + match) | 4 per worker |
| ocr | run_ocr | 1–2 (CPU heavy) |
| ai | LLM calls | 2 |
| reports | build_report (optional) | 1 |

## 9. Health and Readiness

- API `/health` liveness; `/health/ready` checks DB, Redis, S3.
- Worker readiness: process alive and connected to Redis; monitoring via
  queue length (see `monitoring-and-logging.md`).

## 10. Local Development

`docker compose up` starts postgres, redis, minio; api and web can run locally
(`uvicorn`, `next dev`) or in containers. Provide `docker compose --profile full`.

## 11. Deployment Checklist (Phase 7 deliverable)

- [ ] Images built from CI, pinned tags
- [ ] Secrets injected, none in image
- [ ] Migrations run
- [ ] Health checks pass
- [ ] HTTPS and redirect
- [ ] Backup configured
- [ ] Monitoring and alerts active
- [ ] Restore drill passed
