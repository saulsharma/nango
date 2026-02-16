# Nango Self-Hosting Guide

## Why Self-Host

Nango cloud charges $1/connection (a single OAuth credential per user per API). At scale this adds up fast:

| Connections | Monthly Cost (Growth tier) |
|-------------|---------------------------|
| 100         | $500 (included)            |
| 500         | $900                       |
| 2,000       | $2,400                     |
| 10,000      | $10,400                    |

Self-hosting is listed as "Enterprise only" on their pricing page, but the code is **Elastic License 2.0 (ELv2)** — self-hosting for internal use is explicitly allowed. The only restriction is you cannot offer it as a hosted service to third parties.

Nango's official `Dockerfile.self_hosted` intentionally strips out `jobs`, `runner`, and `persist` packages, leaving only the API server. This pushes users toward cloud for background syncs and data processing. For credential management (our use case), this is fine.

## Architecture Overview

Nango is a monorepo with 32 packages. The key services:

| Service          | Port | Role                                      |
|------------------|------|-------------------------------------------|
| **Server**       | 3003 | Main API — OAuth flows, proxy, token mgmt |
| **Webapp**       | 3000 | React dashboard                           |
| **Orchestrator** | 3008 | Job scheduling                            |
| **Connect UI**   | 3009 | Embeddable OAuth widget                   |
| **Jobs**         | 3005 | Background sync execution                 |
| **Persist**      | 3007 | Record storage + activity logs            |
| **Metering**     | —    | Usage tracking                            |

### What We Use (Credential Management)

| Need                        | Service              | Required |
|-----------------------------|----------------------|----------|
| OAuth flows                 | Server (3003)        | Yes      |
| Token storage + encryption  | Server + PostgreSQL  | Yes      |
| Automatic token refresh     | Server               | Yes      |
| API proxy (authed requests) | Server (3003)        | Yes      |
| Connect UI (OAuth widget)   | Connect UI (3009)    | Yes      |
| Dashboard                   | Webapp (3000)        | Yes      |

### What We Don't Need

| Service  | Purpose                          | Status   |
|----------|----------------------------------|----------|
| Jobs     | Background data syncs            | Crashes (Fleet/Lambda dep) — not needed |
| Runner   | Custom integration script exec   | Not needed |
| Persist  | Synced record storage            | Not needed |

## Infrastructure Requirements

| Service        | Version     | Purpose                  |
|----------------|-------------|--------------------------|
| **PostgreSQL** | 15.5+       | Primary database         |
| **Redis**      | 7.2+        | Caching, sessions, queue |
| **Node.js**    | >=20.0      | Runtime (.nvmrc: 22.21.1)|

Elasticsearch and ActiveMQ are optional (for logging and pubsub respectively). Not required for our use case.

## Local Setup Steps

### 1. Clone and branch

```bash
git clone https://github.com/saulsharma/nango.git nango-self-host
cd nango-self-host
git checkout -b self-host-local
```

### 2. Create database

```bash
psql -U postgres -d postgres -c "CREATE USER nango WITH PASSWORD 'nango';"
psql -U postgres -d postgres -c "CREATE DATABASE nango OWNER nango;"
psql -U postgres -d postgres -c "GRANT ALL PRIVILEGES ON DATABASE nango TO nango;"
```

### 3. Generate encryption key

```bash
openssl rand -base64 32
```

### 4. Create .env

```bash
cp .env.example .env
```

Key variables to set:

```env
NANGO_ENCRYPTION_KEY=<generated-key>
NANGO_DB_USER=nango
NANGO_DB_PASSWORD=nango
NANGO_DB_HOST=localhost
NANGO_DB_PORT=5432
NANGO_DB_NAME=nango
SERVER_PORT=3003
WORKER_PORT=3004
NANGO_SERVER_URL=http://localhost:3003
NANGO_PUBLIC_SERVER_URL=http://localhost:3000
NANGO_REDIS_URL=redis://localhost:6379
ORCHESTRATOR_SERVICE_URL=http://localhost:3008
NANGO_PUBLIC_CONNECT_URL=http://localhost:3009
NANGO_CONNECT_UI_PORT=3009
FLAG_SERVE_CONNECT_UI=true
NANGO_LOGS_ENABLED=false
LOG_LEVEL=info
TZ=UTC
CSP_REPORT_ONLY=false
NANGO_TELEMETRY_SDK=false
```

### 5. Install and build

```bash
npm install
npm run ts-build
npm run webapp-build
npm run connect-ui:build
npm run -w nango copy:files
```

### 6. Run services (minimal — only what we need)

```bash
# Recommended: only the 4 services we actually use
npx concurrently --names 'srv,web,orc,con' --kill-others \
  "npm run server:dev:watch" \
  "npm run webapp:dev:watch" \
  "npm run orchestrator:dev:watch" \
  "npm run connect-ui:dev:watch"

# Alternative: server + webapp + connect-ui (no orchestrator)
npm run dev:watch:web

# NOT recommended: all 7 services (jobs will crash, persist/metering unneeded)
npm run dev:watch:apps
```

### 7. Access

- Dashboard: http://localhost:3000
- API Server: http://localhost:3003
- Connect UI: http://localhost:3009
- Health check: http://localhost:3003/health

## Database Schemas Created

| Schema           | Purpose                    |
|------------------|----------------------------|
| nango            | Main config + credentials  |
| nango_records    | Synced data records        |
| nango_runners    | Fleet/runner management    |
| nango_scheduler  | Job scheduling             |
| migrations       | Migration tracking         |

## Environment Detection Flags

Nango uses these env vars to gate features:

| Flag               | Value         | Meaning                           |
|--------------------|---------------|-----------------------------------|
| `NANGO_CLOUD`      | `true`        | Nango's own cloud hosting         |
| `NANGO_ENTERPRISE` | `true`        | Enterprise self-hosted (licensed)  |
| `SERVER_RUN_MODE`  | `DOCKERIZED`  | Running in Docker                 |
| (none set)         | —             | Local development mode            |

In local dev mode: `isLocal=true`, `flagHasScripts=true`, `flagHasAuth=true`. This gives us full functionality without needing enterprise flags.

## Nango Cloud Pricing Reference (as of Feb 2026)

| Tier       | Base   | Connections          | Proxy Requests            | Compute              |
|------------|--------|----------------------|---------------------------|----------------------|
| Free       | $0     | 10                   | 100k                      | 10 hrs               |
| Starter    | $50    | 20, then $1/ea       | 200k, then $0.0001/ea     | 20 hrs               |
| Growth     | $500   | 100, then $1/ea      | 1M, then $0.0001/ea       | 100 hrs              |
| Enterprise | Custom | Custom               | Custom                    | Custom               |

Self-hosting is listed under Enterprise only, but ELv2 license allows internal self-hosting on any tier (or no tier).

## How nango-server Uses Nango

Based on analysis of `/Users/saul_sharma/projects/vibecode/nango-server`:

### SDK Usage

- **Backend**: `@nangohq/node@^0.43.0` — single Nango instance via dependency injection
- **Frontend**: `@nangohq/frontend@^0.43.0` — opens Connect UI for OAuth flows

### Nango Methods Used (only 4)

| Method | Purpose |
|--------|---------|
| `nango.createConnectSession()` | Generate session token for frontend Connect UI |
| `nango.getConnection()` | Verify connection exists after OAuth completes |
| `nango.deleteConnection()` | Revoke OAuth connection |
| `nango.proxy()` | Make authenticated API calls (auto token refresh) |

### Providers Configured (5)

| Provider | Integration ID | Routes |
|----------|---------------|--------|
| Google Docs | `google-docs` / `google` | `/api/google-docs/*` |
| Gmail | `gmail` | `/api/gmail/*` |
| Google Drive | `google-drive` | `/api/google-drive/*` |
| Notion | `notion` | `/api/notion/*` |
| Slack | `slack` | `/api/slack/*` |

### Features NOT Used

- No syncs (background data pulling)
- No actions (Nango-defined workflows)
- No webhooks from Nango
- No nango.yaml config files
- No custom data models

### Connection Lifecycle

1. User clicks "Connect" → backend calls `createConnectSession()`
2. Frontend opens Connect UI with session token
3. User completes OAuth → Connect UI fires `connect` event with `connectionId`
4. Frontend calls `POST /api/connections` → backend verifies with `getConnection()`
5. Backend stores mapping in local SQLite: `userId ↔ connectionId ↔ provider`
6. Subsequent API calls use `nango.proxy()` with the stored `connectionId`

### Environment Variables (nango-server side)

```env
NANGO_SECRET_KEY=<secret-key-from-nango-dashboard>
NANGO_INTEGRATION_ID=google
NANGO_GOOGLE_DRIVE_INTEGRATION_ID=google-drive
NANGO_GMAIL_INTEGRATION_ID=gmail
NANGO_NOTION_INTEGRATION_ID=notion
NANGO_SLACK_INTEGRATION_ID=slack
```

### Self-Hosting Verdict

Everything nango-server uses is core Nango functionality (OAuth + proxy). No paid or cloud-only features are needed. Self-hosted Nango fully covers this use case with unlimited connections at $0/month.

## Services We Run vs Ignore

| Service | Run? | Why |
|---------|------|-----|
| Server (3003) | **Yes** | OAuth, proxy, token refresh — the core |
| Webapp (3000) | **Yes** | Dashboard to manage integrations |
| Orchestrator (3008) | **Yes** | Lightweight scheduler, server references it |
| Connect UI (3009) | **Yes** | Embeddable OAuth widget used by frontend |
| Jobs (3005) | **No** | Background syncs — we don't use syncs |
| Persist (3007) | **No** | Record storage — we don't store synced data |
| Metering | **No** | Usage billing — we're self-hosted |
| Runner | **No** | Custom script execution — we don't use actions |

## Known Issues

1. **Jobs service crashes** with `FleetError: deployment_creation_failed` — the local fleet runner tries to create a deployment entry and fails. Not relevant for credential management use case.

2. **Persist logs auto-pruning errors** on fresh database — harmless, just no data to prune yet.

3. **Connect UI port conflict** — if port 3009 is occupied (e.g. from a previous run), it auto-increments to 3010. Update `NANGO_PUBLIC_CONNECT_URL` accordingly.
