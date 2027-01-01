```markdown
# ez_API

Production-ready Node.js REST API with real-time WebSocket sync,
dual storage (FS/S3), JWT auth, and Fly.io deploy.

## Quick Start

```bash
npm install
node --watch src/index.js
```

Or with Docker:

```bash
docker compose up --build
```

## Architecture

```
src/
├── app.js              # Express app (exported, no listen)
├── index.js            # Server entry + graceful shutdown
├── db.js               # SQLite schema (better-sqlite3)
├── storage.js          # FS/S3 adapter (driver-agnostic)
├── storage-s3.js       # S3 client (streaming, path-safe)
├── errors.js           # Custom error classes
├── webhooks.js         # HMAC-signed events + SSRF guard
├── ws.js               # WebSocket rooms + reauth + ping/pong
├── cleanup.js          # Orphan file sweeper
├── metrics.js          # Prometheus /api/metrics
├── routes/
│   ├── auth.js
│   ├── users.js
│   ├── templates.js
│   ├── projects.js
│   ├── assets.js
│   └── health.js
├── controllers/
│   ├── authController.js
│   ├── userController.js
│   ├── templateController.js
│   ├── projectController.js
│   └── assetController.js
└── middleware/
    ├── auth.js         # JWT verify
    ├── rateLimit.js    # Redis-backed (fallback: in-memory)
    ├── validate.js     # Zod schema per route
    ├── logger.js       # pino-http
    └── audit.js        # Append-only event log
```

## Endpoints

| Method | Path | Auth |
|--------|------|------|
| GET | `/api/health` | no |
| GET | `/api/metrics` | no |
| POST | `/api/auth/register` | no |
| POST | `/api/auth/login` | no |
| POST | `/api/auth/logout` | no |
| GET/PATCH | `/api/users/me` | yes |
| GET/PUT | `/api/users/me/preferences` | yes |
| GET | `/api/users/me/audit` | yes |
| GET | `/api/project-templates` | no |
| GET/POST | `/api/projects` | yes |
| GET/PATCH/DEL | `/api/projects/:id` | yes |
| POST/DEL | `/api/projects/:id/webhooks[/:wid]` | yes |
| GET/POST | `/api/projects/:id/assets` | yes |
| GET/PATCH/DEL | `/api/projects/:id/assets/:aid` | yes |
| GET/PUT | `/api/projects/:id/assets/:aid/text` | yes |
| PUT | `/api/projects/:id/assets/:aid/raw` | yes |
| GET | `/api/projects/:id/files` | yes |
| WS | `/api/ws?token=…&project=…` | JWT |

## Error Shape

```json
{ "code": "S3_NOT_FOUND", "message": "File not found" }
```

| Status | Meaning |
|--------|---------|
| 400 | Path traversal / invalid input |
| 401 | Missing/invalid JWT |
| 404 | Not found (or IDOR → 404) |
| 413 | Quota / text size exceeded |
| 422 | Validation failed |
| 502 | S3 / upstream failure |

## Environment

```env
PORT=8080
JWT_SECRET=change-me-32-chars-minimum!
JWT_ISSUER=OmegaApi
JWT_AUDIENCE=OmegaClient
JWT_TTL=604800
STORAGE_ROOT=./storage
TEMPLATES_ROOT=./templates/projects
STORAGE_DRIVER=fs          # fs | s3
MAX_PROJECT_BYTES=52428800
REDIS_URL=redis://localhost:6379
CLEANUP_INTERVAL_MS=3600000
LOG_LEVEL=info
NODE_ENV=development

# S3 (only when STORAGE_DRIVER=s3)
S3_BUCKET=omega-projects
S3_ENDPOINT=
S3_FORCE_PATH_STYLE=true
AWS_REGION=us-east-1
AWS_ACCESS_KEY_ID=
AWS_SECRET_ACCESS_KEY=
```

## Key Design Decisions

- **Storage adapter** — `STORAGE_DRIVER=fs|s3`; all controllers
  call `writeFile` / `readFileStream` / `deleteFile` / `renameFile`.
  S3 reads return a **stream** (no OOM).
- **Path safety** — `safePath()` does lexical + `realpathSync`
  (symlink) check on FS; `key()` normalizes + rejects `..` on S3.
- **Quota** — `size_bytes` column; replacement-aware
  (`total - existing + incoming > MAX`).
- **WebSocket** — per-project rooms, ping/pong 30 s,
  `bufferedAmount` backpressure cap 1 MiB, reauth at 80% TTL,
  close `4002` after 3 failed reauths.
- **Webhooks** — HMAC-SHA256 signature, SSRF guard (blocks
  private/loopback IPs), 3 retries w/ exponential backoff,
  auto-deactivate on persistent failure.
- **Graceful shutdown** — `wss.close()` (promisified + 5 s timeout)
  → HTTP drain → SQLite close → Redis quit.
- **Orphan cleanup** — hourly sweep reconciles S3/FS objects
  against DB rows.

## Tests

```bash
npx vitest run
```

- `test/projects.test.js` — CRUD, path traversal, 404 IDOR
- `test/s3-adapter.test.js` — s3rver mock, pagination,
  error classification, prefix traversal

Config: serial forks, ephemeral port, isolated `STORAGE_ROOT`.

## Load Test

```bash
BASE_URL=http://localhost:8080/api \
CONCURRENCY=20 DURATION_S=30 \
node scripts/loadtest.js
```

## Deploy (Fly.io)

```bash
fly launch --no-deploy
fly volumes create data -r iad
fly deploy
```

`fly.toml` mounts volume at `/data`, sets `STORAGE_ROOT=/data/storage`.

## Docker Compose (local)

```yaml
services:
  api:
    build: .
    ports: ["8080:8080"]
    env_file: .env
    depends_on:
      redis:
        condition: service_healthy
  redis:
    image: redis:7-alpine
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
  nginx:
    image: nginx:alpine
    ports: ["80:80"]
    depends_on: [api]
```

## CI

`.github/workflows/ci.yml` — runs `npm ci && npx vitest` on push/PR.

## Dependencies

| Package | Purpose |
|---------|---------|
| express 5 | HTTP |
| better-sqlite3 | DB |
| jsonwebtoken | Auth |
| bcryptjs | Passwords |
| multer | Multipart |
| express-rate-limit + rate-limit-redis | Throttle |
| helmet | Security headers |
| zod | Validation |
| ws | WebSocket |
| pino-http | Logging |
| @aws-sdk/client-s3 + lib-storage | S3 |

## Roadmap

| v1.4 (now) | v2 |
|-----------|-----|
| FS + S3 storage | Postgres |
| WebSocket sync | CDN for static |
| Orphan cleanup | LiteFS / multi-node |
| Audit log | CRDT collab |
| Prometheus metrics | i18n |
| Fly.io deploy | Git-backed versioning |

## License

MIT
```
