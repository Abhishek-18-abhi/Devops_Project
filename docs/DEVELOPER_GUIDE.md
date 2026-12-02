# Event Operations Command Center — Complete Developer Guide

> **Single-Reference Developer Handbook** covering product scope, architecture, database schema, security/RBAC, backend & frontend structure, AI forecasting, Docker deployment, local development, testing, and operational workflows.
>
> **Product-level source of truth:** [PRD.md](PRD.md) | **API contract:** [api/API_CONTRACT.md](api/API_CONTRACT.md) | **UI rules:** [design/DESIGN_SYSTEM.md](design/DESIGN_SYSTEM.md)

---

## 1. Project Overview & Release Scope

**Real-Time Event Operations Command Center** is a web-based platform for operating live events with participant registration, opaque QR identity, gate scanning/check-in, real-time occupancy monitoring, advisory crowd forecasting, certificate issuance/delivery, volunteer task tracking, and auditable operations.

### Current Status (Slices 1–12)
- **Slices 1–11:** Implemented core platform features across `frontend`, `backend`, `ai-service`, and `database`.
- **Slice 12:** Cross-cutting single-instance HTTPS Docker Compose deployment, telemetry, backup/restore, and release verification harnesses.

### Explicitly Out of Scope (Do Not Invent)
- Payment processing, ticket marketplaces, refunds, or dynamic pricing.
- Check-out/re-entry UI flows beyond schema groundwork, attendance correction workflows, or in-product alert channels beyond the bounded operational specification.
- Biometrics/facial recognition, offline QR validation, manual gate overrides, Kafka event streaming, or multi-region scaling.
- Forecasts are **advisory persistence baselines only** — staff remain responsible for all operational decisions.

---

## 2. System Architecture & Request Flow

```text
Participant / Staff Browsers
          │
          │ HTTPS (Port 8443 in Docker)
          ▼
┌───────────────────────────────┐
│ Caddy Edge (frontend service) │  Serves React/Vite static bundle (/srv)
│   - /api/v1/*                 │  Proxies API + Socket.IO (/api/v1/realtime/socket.io)
│   - /health/live, /ready      │  Blocks /internal/* with 404
└──────────────┬────────────────┘
               │ HTTP (api:3000)
               ▼
┌───────────────────────────────┐      127.0.0.1:8000 (shared netns)    ┌──────────────────────────┐
│ Node.js / Express + Socket.IO │ ────────────────────────────────────► │ Python / FastAPI         │
│   (backend / api service)     │   Bearer FORECAST_SERVICE_KEY         │  (forecast / ai-service) │
│   - Auth, RBAC, CSRF, Audit   │                                       │  270-min baseline model  │
│   - QR issue, scan, occupancy │                                       └──────────────────────────┘
│   - PDF certs & email worker  │
└──────────────┬────────────────┘
               │ TCP 5432 (internal `data` network)
               ▼
┌───────────────────────────────┐
│ PostgreSQL 16 (postgres)      │  Authoritative state + append-only ledgers
│   - eoc_migrator (DDL)        │  Managed by Prisma 7 + 13 SQL migrations
│   - eoc_app (DML runtime)     │
└───────────────────────────────┘
```

### Key Architectural Principles
- **PostgreSQL is authoritative:** Attendance, occupancy, registrations, and audit evidence share ACID transactions.
- **Degraded isolation:** Core registration and gate check-in never fail if forecasting, Socket.IO, or SMTP email is unavailable.
- **REST + Socket.IO reconciliation:** Socket.IO (`path: /api/v1/realtime/socket.io`) pushes revision notifications (`occupancy.updated`), while REST snapshots remain the source of truth on connect, reconnect, or revision gaps.
- **No direct browser access to internal services:** PostgreSQL, FastAPI forecasting, and `/internal/metrics` are private and unreachable through Caddy.

---

## 3. Monorepo Directory Map

| Directory / File | Purpose |
| :--- | :--- |
| [frontend/](file:///A:/Devops%20Project/frontend) | React 19 + TypeScript + Tailwind v4 SPA (`src/`), Vercel OTP gateway functions (`api/`), Vitest UI tests |
| [backend/](file:///A:/Devops%20Project/backend) | Express 5 + TypeScript + Prisma API (`src/`), domain modules (`src/modules/`), observability (`src/observability/`), CLI admin scripts (`bootstrap.ts`, `capability.ts`) |
| [ai-service/](file:///A:/Devops%20Project/ai-service) | Python 3.13 + FastAPI baseline forecasting service (`app/`), startup validator (`forecast-entry.py`), pytest suite (`tests/`) |
| [database/](file:///A:/Devops%20Project/database) | Prisma 7 config ([prisma7.config.ts](file:///A:/Devops%20Project/database/prisma7.config.ts)), [schema.prisma](file:///A:/Devops%20Project/database/prisma/schema.prisma), and 13 SQL migrations (`prisma/migrations/`) |
| [docker/](file:///A:/Devops%20Project/docker) | Dockerfiles (`backend`, `frontend`, `forecast`, `postgres`, `migration`), Caddyfiles, [migrate.mjs](file:///A:/Devops%20Project/docker/migrate.mjs), Compose overlays |
| [k8s/](file:///A:/Devops%20Project/k8s) | Kubernetes manifests (`Namespace`, `ConfigMap`, `postgres`, `api` + `forecast` pod, `frontend` pod, `Ingress`, `HPA`, `NetworkPolicy`, `eoc-migrate` `Job`) |
| [scripts/](file:///A:/Devops%20Project/scripts) | [demo-secrets.mjs](file:///A:/Devops%20Project/scripts/demo-secrets.mjs), [backup.ps1](file:///A:/Devops%20Project/scripts/backup.ps1), [restore.ps1](file:///A:/Devops%20Project/scripts/restore.ps1), [configure-brevo.ps1](file:///A:/Devops%20Project/scripts/configure-brevo.ps1), [validate-openapi.mjs](file:///A:/Devops%20Project/scripts/validate-openapi.mjs) |
| [tests/](file:///A:/Devops%20Project/tests) | Cross-system tests: deployment/migration, OpenAPI contracts, local forecast demo (`tests/demo/`), release harnesses (`tests/release/`), E2E fixtures |
| [monitoring/](file:///A:/Devops%20Project/monitoring) | Telemetry docs ([monitoring/README.md](file:///A:/Devops%20Project/monitoring/README.md)), Prometheus config/alerts ([prometheus.yml](file:///A:/Devops%20Project/monitoring/prometheus.yml), [alerts.yml](file:///A:/Devops%20Project/monitoring/alerts.yml)), Grafana dashboard ([grafana-dashboard.json](file:///A:/Devops%20Project/monitoring/grafana-dashboard.json)), Compose overlay |
| [docs/](file:///A:/Devops%20Project/docs) | PRD, requirements, architecture, OpenAPI JSON specs (`docs/api/SLICE_*_OPENAPI.json`), design system, security reviews, and runbooks |
| [AGENTS.md](file:///A:/Devops%20Project/AGENTS.md) | Repository working constraints (boundaries, PRD truth, security/test synchronization) |
| [docker-compose.yml](file:///A:/Devops%20Project/docker-compose.yml) | Single-instance local HTTPS demo stack (`postgres`, `migrate`, `api`, `forecast`, `frontend`) |

---

## 4. Tech Stack & Runtime Versions

- **Node.js / npm:** Targets Node `>=22.12.0 <23` and `npm@10.9.0` (used inside Docker `node:22-bookworm-slim` / `node:22-alpine`).
- **Backend:** TypeScript 5.9, Express 5.2, Prisma 7.10 + `@prisma/adapter-pg`, Socket.IO 4.8, `jose` (JWT), `pdf-lib` (certificates), `qrcode`, `nodemailer` (SMTP / Brevo HTTPS), `pino` (logging), `@opentelemetry/*`.
- **Frontend:** React 19.3, Vite 8.3, Tailwind CSS 4.3, `lucide-react`, `motion`, `@zxing/browser` / `@zxing/library` (QR camera scanning), `socket.io-client`.
- **AI Service:** Python 3.13, FastAPI, Uvicorn, NumPy/scikit-learn baseline.
- **Database & Edge:** PostgreSQL 16 (`postgres:16-alpine`), Caddy 2.11 (`caddy:2.11-alpine`).
- **Testing & Quality:** Vitest 5, Testing Library + jsdom, Supertest, Playwright, ESLint 9, Prettier 3, Pytest.

---

## 5. Database & Core Domain Invariants

Defined in [database/prisma/schema.prisma](file:///A:/Devops%20Project/database/prisma/schema.prisma) across 13 reviewed migrations:

### Core Models & State Machines
- **Identity & Auth:** `User`, `VerifiedContact`, `Session`, `OtpChallenge`, `OtpRateLimitBucket`, `GuestIdentity`.
  - Accounts are created for participants via OTP; signed-in participants can self-enable `Organizer` capability via `POST /api/v1/auth/account/organizer` (or operators can grant/revoke via `bootstrap.ts` / `capability.ts`).
  - Sessions use HttpOnly cookies with short-lived access + 256-bit rotating renewal secrets and session-bound CSRF tokens.
- **Events & Access:** `Event`, `Gate`, `EventRoleAssignment`, `PrivateAccessLink`.
  - **Lifecycle (`EventState`):** `DRAFT → PUBLISHED → LIVE → COMPLETED` (plus Organizer-only `CANCELLED`). Terminal states cannot reopen.
  - **Visibility (`EventVisibility`):** `PUBLIC` (catalog) vs `PRIVATE` (accessible only via opaque bearer link `/private#access=<proof>`, stored hashed in `PrivateAccessLink`).
- **Registrations & QR Identity:** `Registration`, `QRCredential`.
  - `RegistrationState`: `REGISTERED` (counts toward event `capacity`) or `CANCELLED`.
  - Once `firstAcceptedCheckInAt` is recorded, **no role** can cancel that registration.
  - `QRCredential` stores a non-reversible keyed HMAC verifier + AES-GCM encrypted owner payload (never plaintext PII in the QR token).
- **Gate Scanning & Occupancy:** `ScanDecision`, `AttendanceTransition`, `CommandReplay`.
  - Every scan carries a client-generated `scan_id` + `Idempotency-Key` stored in `CommandReplay` so network retries return the original decision without duplicating attendance.
  - `AttendanceTransition` is an **append-only** ledger; live occupancy and operations revision are derived directly from committed transitions.
- **Forecasting:** `ForecastRun` stores 30/60-minute horizon projections, uncertainty intervals, and retrospective evaluation metadata.
- **Certificates & Delivery:** `Certificate`, `CertificateRecipientName`, `CertificateIssueWork`, `CertificateBatch`, `CertificateBatchItem`, `CertificateDelivery`, `CertificateDeliveryAttempt`.
  - First accepted check-in makes a registration eligible; PDF generation requires explicit Organizer/Admin issuance (`NOT_ELIGIBLE → ELIGIBLE → ISSUED → REVOKED`).
  - Email delivery (`PENDING → SENT / FAILED`) is tracked independently; failed email never un-issues a certificate.
- **Volunteers & Audit:** `VolunteerTask` (`ASSIGNED → IN_PROGRESS → COMPLETED` or staff `CANCELLED`) and append-oriented `AuditEvent`.

### Database Role Separation (Docker/Production)
[docker/migrate.mjs](file:///A:/Devops%20Project/docker/migrate.mjs) runs migrations as `eoc_migrator` (DDL owner) and provisions a restricted `eoc_app` runtime role (`NOSUPERUSER NOCREATEDB NOCREATEROLE`, no `_prisma_migrations` access) used by the `api` container.

---

## 6. Roles & Authorization Rules (RBAC)

Authorization is enforced server-side inside database transactions on every API call and Socket.IO subscription:

| Role | Allowed Scope | Key Restrictions |
| :--- | :--- | :--- |
| **Organizer** | Owns event; lifecycle transitions (`PUBLISHED`, `LIVE`, `COMPLETED`, `CANCELLED`), capacity, visibility, `PrivateAccessLink`, `EventAdmin` grants, manual reg close/open, operations, forecasts, certificates, tasks, audit reads | Cannot cancel a registration after first check-in |
| **Event Admin** | Assigned-event `DRAFT`/`PUBLISHED` public metadata edits, gate config, staff/volunteer assignments, pre-check-in reg cancellation, operations, forecasts, certificate issue/revoke/retry, task management, scoped audit | Cannot transfer ownership, promote Admins, change lifecycle/capacity/visibility/schedule/cutoff, or manage private links |
| **Gate / Security** | Assigned event + assigned gate QR scanning (`POST /api/v1/scan-decisions`), gate scope check, minimal participant identity response on scan | Cannot access other gates, full participant contacts, occupancy command center, or certificates |
| **Volunteer** | Read own `VolunteerTask` and advance status `ASSIGNED → IN_PROGRESS → COMPLETED` | Cannot edit/cancel tasks, scan gates, or view staff/participant data |
| **Participant / Guest** | Public/private event discovery, self-registration (`REGISTERED`/`CANCELLED` before cutoff & check-in), view own QR credential & issued certificate PDF | Guests require 15-min `GUEST_OWNERSHIP` OTP proof; no staff permissions |

---

## 7. Backend Structure & API Routes

Entry point: [backend/src/server.ts](file:///A:/Devops%20Project/backend/src/server.ts) -> [backend/src/app.ts](file:///A:/Devops%20Project/backend/src/app.ts).

### Backend Modules (`backend/src/modules/`)
- `auth/` — OTP challenges, rate limiting (`otp-abuse.ts`), source verification (`otp-source.ts`), session rotation, profile, provisioning.
- `events/` & `discovery/` — Event CRUD, readiness checks, lifecycle transitions, gates, private links, public/private catalogs.
- `staff/` — Role assignments and gate authorization scopes.
- `registrations/` & `scanning/` — Capacity-locked registration, QR credential issuance/encryption, idempotent gate scanning.
- `occupancy/` — Authoritative occupancy snapshot reads + Socket.IO real-time gateway (`realtime.ts`).
- `forecasting/` — Minute-bucket aggregation and authenticated HTTP client to `ai-service`.
- `certificates/` & `certificate-delivery/` — Isolated worker-thread PDF renderer (`renderer.ts` / `pdf-worker.ts`), durable batch/delivery recovery loops, SMTP & Brevo senders.
- `volunteers/`, `event-results/`, `audit-search/` — Task workflows, factual post-event summaries, audited log search.

### Route Mounts
- **Health:** `GET /health/live` (process liveness), `GET /health/ready` (database `SELECT 1`)
- **Internal (blocked at Caddy edge):** `GET /internal/metrics` (requires `Bearer <METRICS_TOKEN>`)
- **Auth (`/api/v1/auth`):** `/account/session`, `/account/refresh`, `/account/challenge`, `/account/verify`, `/account/profile`, `/account/organizer`, `/guest/challenge`, `/guest/verify`, `/guest/self`, `/me`, `/logout`
- **Discovery (`/api/v1/discovery`):** `GET /events`, `GET /events/:eventId`, `GET /private` (`Authorization: PrivateLink <proof>`)
- **Events & Staff (`/api/v1/events`):** CRUD, `/:eventId/gates`, `/:eventId/private-link/*`, `/:eventId/transitions`, `/:eventId/assignments`, `/:eventId/gates/:gateId/scope`, `/:eventId/operations`, `/:eventId/forecasts*`, `/:eventId/volunteer-tasks*`, `/:eventId/results`, `/:eventId/audit-events`
- **Registrations & Scanning (`/api/v1`):** `/events/:eventId/registrations`, `/registrations/:registrationId`, `/registrations/:registrationId/cancel`, `/registrations/:registrationId/credential`, `/scan-decisions`
- **Certificates (`/api/v1`):** `/events/:eventId/certificate-templates`, `/registrations/:registrationId/certificate*`, `/events/:eventId/certificates*`, `/events/:eventId/certificate-batches*`, `/events/:eventId/certificate-deliveries*`
- **Realtime:** Socket.IO WebSocket at `/api/v1/realtime/socket.io`

---

## 8. Frontend Structure & UI Rules

Entry point: [frontend/src/main.tsx](file:///A:/Devops%20Project/frontend/src/main.tsx) -> [frontend/src/app/App.tsx](file:///A:/Devops%20Project/frontend/src/app/App.tsx).

- **Lazy-loaded staff routes:** `GateScanner`, `OccupancyPage`, `CertificatesPage`, `TasksPage`, `ResultsPage`, and `AuditPage` load on demand to keep participant loads fast.
- **Role-specific flows:**
  - Public / Private Discovery & Registration (`PublicCatalog`, `PublicEventDetail`, `PrivateEventDetail`, `RegistrationPanel`, `EntryCode`).
  - Organizer / Admin Workspace (`Workspace`, `CreateDraftForm`, `EditEventForm`, `GatePanel`, `TeamPanel`, `PrivateLinkPanel`, `LifecyclePanel`).
  - Operations & Delivery (`OccupancyPage`, `BigScreen`, `VenueView`, `ForecastPanel`, `CertificatesPage`, `TasksPage`, `AuditPage`, `ResultsPage`).
- **Vercel OTP Gateway (`frontend/api/v1/`):** Used only in Vercel-to-Railway deployments to sign client IPs (`X-EOC-OTP-Source`) for `/api/v1/auth/*/challenge`.
- **Design rules ([DESIGN_SYSTEM.md](file:///A:/Devops%20Project/docs/design/DESIGN_SYSTEM.md)):**
  - Uses Light / Dark / System semantic CSS tokens (`public/theme-init.js` prevents theme flash).
  - Never rely on color alone for scan decisions or alerts; distinguish policy rejection vs technical failure; keep target WCAG 2.2 AA compliance.
  - **Security rule:** Only `VITE_API_ORIGIN` (and `VITE_FORECAST_DEMO` in demo mode) are browser-exposed. Never put secrets in `VITE_*` variables.

---

## 9. AI Forecasting Service (`ai-service/`)

- Pure internal FastAPI service (`app/main.py`, `app/forecast.py`) sharing `api`'s network namespace in Docker on `127.0.0.1:8000`.
- Secured by constant-time `Authorization: Bearer <FORECAST_SERVICE_KEY>` check (`64` hex chars).
- Endpoints: `GET /internal/health` and `POST /internal/v1/forecasts` (max 64 KiB body).
- Requires **270 full one-minute observations** from Node to compute 30- and 60-minute persistence baseline projections with 90th-percentile validation residual intervals; otherwise returns `INSUFFICIENT_DATA`.

---

## 10. Environment & Secrets Configuration

There are **two distinct runtime modes** — do not mix their configs:

### A. Docker Compose Mode (Recommended Full Stack)
- **Root [.env](file:///A:/Devops%20Project/.env):** Compose interpolation only (`PUBLIC_ORIGIN=https://127.0.0.1:8443`, `PUBLIC_HOST=127.0.0.1`, `RELEASE_TAG=slice12`, `SMTP_FROM=certificates@example.invalid`).
- **[.secrets/](file:///A:/Devops%20Project/.secrets):** 10 ignored secret files generated by `node scripts/demo-secrets.mjs`:
  `db_password`, `app_password`, `migration_url`, `database_url`, `jwt_secret`, `contact_key`, `otp_key`, `forecast_key`, `metrics_token`, `smtp_url`.
- Compose mounts these as `/run/secrets/*` via `*_FILE` env vars. Never configure both `VAR` and `VAR_FILE` simultaneously.

### B. Native Local Development Mode
- **[backend/.env](file:///A:/Devops%20Project/backend/.env):** Loaded by `npm run dev:backend` (`PORT`, `FRONTEND_ORIGIN`, `DATABASE_URL`, three distinct 64-hex keys `JWT_SECRET`, `CONTACT_KEY`, `OTP_KEY`, `OTP_SOURCE_MODE=direct`, `EMAIL_TRANSPORT=smtp`).
- **[frontend/.env](file:///A:/Devops%20Project/frontend/.env):** `VITE_API_ORIGIN=http://127.0.0.1:3000`.
- *(Root `npm run db:*` commands do **not** read `backend/.env` automatically — export `DATABASE_URL` in your shell first.)*

---

## 11. Developer Workflows: Build, Run, Test & Ops

### Run with Docker Compose (Full 5-Service HTTPS Stack)
*Prerequisite on Windows Home: WSL 2 enabled (`wsl --install` + reboot) and Docker Desktop set to **"Use the WSL 2 based engine"**.*

```powershell
# 1. Generate secrets (safe: never overwrites existing files)
node scripts/demo-secrets.mjs

# 2. Build & start postgres, migrate, api, forecast, frontend
docker compose -p slice12-demo up --build -d --wait
docker compose -p slice12-demo ps

# 3. Copy Caddy local root CA to trust HTTPS locally
New-Item -ItemType Directory -Force .artifacts\release | Out-Null
docker compose -p slice12-demo cp frontend:/data/caddy/pki/authorities/local/root.crt .artifacts/release/demo-ca.crt
$env:NODE_EXTRA_CA_CERTS = (Resolve-Path .artifacts/release/demo-ca.crt).Path

# 4. Stop (WITHOUT --volumes to keep DB & CA!)
docker compose -p slice12-demo down
```
Access the app at **[https://127.0.0.1:8443](https://127.0.0.1:8443)**.

### Run Natively (Without Docker)
```powershell
# Terminal 1 (set DATABASE_URL first for migrations)
$env:DATABASE_URL = "postgresql://postgres:<PASSWORD>@127.0.0.1:5432/<DB>"
npm.cmd run db:generate
npm.cmd run db:migrate
npm.cmd run dev:backend

# Terminal 2
npm.cmd run dev:frontend
```
Access at **[http://127.0.0.1:5173](http://127.0.0.1:5173)**.

### Provision an Organizer Account (Self-Serve UI or Admin CLI)
Signed-in participants can click **Become an organizer** on the signed-in home screen (`POST /api/v1/auth/account/organizer`), or operators can grant capability directly:
```powershell
$env:BOOTSTRAP_APPROVED = "yes"
$env:BOOTSTRAP_CONTACT_TYPE = "EMAIL"
$env:BOOTSTRAP_CONTACT_VALUE = "organizer@example.test"
$env:BOOTSTRAP_ORGANIZER = "yes"
npm.cmd run bootstrap --workspace=backend -- --confirm
```
*(Requires direct `DATABASE_URL`, `JWT_SECRET`, `CONTACT_KEY`, `OTP_KEY` in the shell environment.)*

### Quality Gates & Tests
```powershell
npm.cmd run lint
npm.cmd run typecheck
npm.cmd run build
node scripts/validate-openapi.mjs
node --test tests/deployment/migration.test.mjs

# Sequential runs prevent Windows jsdom/worker timeout contention
npm.cmd run test --workspace=backend -- --maxWorkers=1 --no-file-parallelism
npm.cmd run test --workspace=frontend -- --maxWorkers=1 --no-file-parallelism
```
- **PostgreSQL integration suites:** Set `$env:TEST_DATABASE_URL` to a disposable migrated PostgreSQL database before running backend tests (otherwise those 30 integration files skip).
- **Python tests:** From `ai-service`, run `pytest tests -q` with `PYTHONPATH=ai-service`.
- **Monitoring stack (optional Prometheus + Grafana):**
  `docker compose -f docker-compose.yml -f monitoring/docker-compose.monitoring.yml up -d` (exposes Prometheus on `127.0.0.1:9090` and Grafana on `127.0.0.1:3001`).
- **Kubernetes & GHCR:** Apply base resources with `kubectl apply -k k8s/` (after creating `eoc-secrets` from `.secrets/*`) and run `kubectl apply -f k8s/migration-job.yaml`; CI images publish via [.github/workflows/docker-publish.yml](file:///A:/Devops%20Project/.github/workflows/docker-publish.yml).
- **Backup & isolated restore:** Use [scripts/backup.ps1](file:///A:/Devops%20Project/scripts/backup.ps1) and [scripts/restore.ps1](file:///A:/Devops%20Project/scripts/restore.ps1) (`eoc_restore_*` target only).

---

## 12. Common Gotchas & Working Rules

1. **Windows PowerShell `npm` script error (`PSSecurityException`):** Either run `Set-ExecutionPolicy -Scope CurrentUser -ExecutionPolicy RemoteSigned` once, or invoke `npm.cmd` / `npx.cmd`.
2. **Missing `@prisma/client` exports (`AuditActorKind` error):** Always run `npm.cmd run db:generate` after `npm ci` or schema changes.
3. **Docker Desktop on Windows Home (`vsock:4099` dead network):** `docker-vmm` fails when `vmcompute` / WSL 2 is absent; install WSL 2 and switch Docker Desktop to the WSL 2 engine.
4. **Never mount missing `.secrets/*` files in Docker:** Running `docker compose up` before `node scripts/demo-secrets.mjs` causes Docker to create empty directories under `.secrets/`.
5. **Working rules ([AGENTS.md](file:///A:/Devops%20Project/AGENTS.md)):** Keep monorepo boundaries intact, treat [PRD.md](file:///A:/Devops%20Project/docs/PRD.md) and [API_CONTRACT.md](file:///A:/Devops%20Project/docs/api/API_CONTRACT.md) as authoritative, never put secrets in `VITE_*` or Git, and validate builds/tests before claiming changes work.
