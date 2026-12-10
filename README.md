# Food-order — Campus Café Pre-order

CPE 334 group project, section 131, team **Est** (vieng `vienggd`, ninja `NinjoMUDA`). Theme 4: E-Commerce / Ordering.
Customers pre-order food from one campus café and pay with a simulated payment; café staff (operators) accept, prepare and hand over orders and see daily sales.

**Live app:** https://food-order-d4jdyxqbca-as.a.run.app (Google Cloud Run + Cloud SQL, deployed from `main`).

## Status

All three sprints are released on `main`. Final version: tag `v1.0.0` (final delivery, 13 Dec 2026).

| Feature | What | Sprint |
|---|---|---|
| F-01 | Log in, log out, "who am I"; roles from the server session | 1 |
| F-02 | Browse menu (sold-out items greyed) | 1 |
| F-03 | Place order, my orders, order detail (max 10 per item, max 15 items per order — Lab 7 change C-1) | 1 |
| F-04 | Operator queue, accept order | 1 |
| F-05 | Menu management, sold-out toggle | 2 |
| F-06 | Customer cancel, operator reject with reason | 2 |
| F-07 | Fulfilment: PREPARING → READY → PICKED_UP | 2 |
| F-08 | Simulated payment, automatic refund on cancel/reject, no pickup before payment | 2 |
| F-09 | Pickup time slots with cut-off and capacity | 3 |
| F-10 | Sales summary (paid + picked-up orders, Bangkok days, top 3 items) | 3 |
| F-11 | Order search and status filter | 3 |
| F-12 | Login rate limit (429), error states, accessibility (axe) | 3 |

Releases: `v0.1.0-sprint1`, `v0.2.0-sprint2`, `v0.3.0-rc1` (Lab 7), `v0.4.0-sprint3`, `v1.0.0` (final). Release notes per sprint are in `docs/sprint_*/`.

## Docs

| What | Where |
|---|---|
| Requirements (FR, BR, NFR), living | [`docs/srs.md`](docs/srs.md) |
| Feature inventory and status | [`docs/features.md`](docs/features.md) |
| System-level design (data, API, access, deployment) | [`docs/system-sds.md`](docs/system-sds.md) |
| Requirement → test traceability | [`docs/traceability.md`](docs/traceability.md) |
| Feature contracts (AC, STS) | `docs/sprint_1/`, `docs/sprint_2/`, `docs/sprint_3/` |
| UI screens and states | [`docs/sprint_2/ui/ui-spec.md`](docs/sprint_2/ui/ui-spec.md) (Sprint 1 copy: `docs/sprint_1/ui/`) |
| Final delivery report parts, UAT re-test | [`docs/final-delivery/`](docs/final-delivery/) |
| Labs 5–7 | `docs/labs/` |
| Team workflow rules | [`CLAUDE.md`](CLAUDE.md) |

## Stack

React + Vite + TypeScript (`client/`) · Node 24 + Express 5 + TypeScript + Zod (`server/`) · PostgreSQL 16 + Prisma · Vitest + Supertest on a real Postgres · Playwright (phone + desktop) with axe · Docker · GitHub Actions · Google Cloud Run + Cloud SQL.

| Folder | What |
|---|---|
| `client/` | React app |
| `server/` | Express API; `prisma/` schema, migrations, seed; `tests/` Vitest + Supertest |
| `e2e/` | Playwright end-to-end and accessibility tests |
| `deploy/` | Cloud setup (`deploy.sh`), release (`release.sh`), smoke test, teardown |
| `.github/workflows/` | `ci-docker.yml` (tests + Docker build on PRs), `deploy.yml` (deploy on push to `main`) |
| `docs/` | Requirements, design, contracts, evidence, reports |

## Configuration

All settings come from environment variables; nothing secret is in Git. Copy [`server/.env.example`](server/.env.example) to `server/.env` and fill it in.

| Variable | Needed | What |
|---|---|---|
| `DATABASE_URL` | yes | Postgres for the app. Local Docker: `postgresql://cafe:cafe@localhost:5433/cafe` |
| `TEST_DATABASE_URL` | for tests | Separate local database ending in `_test` (wiped by every test run) |
| `SEED_PASSWORD` | yes | Password for the seeded accounts. Choose your own; never commit it |
| `SMOKE_PASSWORD` | no | Creates the smoke-test customer `smoke@cafe.test` |
| `PORT` | no | Default `3000` (Cloud Run sets it) |
| `NODE_ENV` | no | `production` on Cloud Run (secure cookie) |
| `CLIENT_DIST` | no | Folder of the built React app. Default `../client/dist` |

## Run it locally

You need Node 24 and Docker Desktop (running).

```bash
npm ci                                   # 1. install packages (one lock file for client + server)
cp server/.env.example server/.env       # 2. then set SEED_PASSWORD in server/.env
npm run db:up                            # 3. start Postgres 16 in Docker (port 5433)
npm run db:migrate                       # 4. create the tables (Prisma migrations)
npm run db:seed                          # 5. add 3 accounts + the menu (safe to rerun)
npm run dev                              # 6. API on :3000, app on http://localhost:5173
```

Seeded accounts: `alice@cafe.test`, `bob@cafe.test` (customers), `staff@cafe.test` (operator). Their password is the `SEED_PASSWORD` you chose.

### Whole app in Docker (same image as Cloud Run)

```bash
SEED_PASSWORD=<your choice> docker compose --profile app up --build -d   # migrate + seed, then the app
# open http://localhost:3000
```

## Build and test

```bash
npm run build                            # server + client production build
npm test                                 # server (Vitest + Supertest, real Postgres cafe_test) + client unit tests
npx playwright install chromium          # once: browser for end-to-end tests
npm run test:e2e                         # Playwright, phone + desktop, incl. axe accessibility (own cafe_e2e database, ports 3100/5174)
```

Run one side only: `cd server; npx vitest run` or `cd client; npx vitest run`.

## Deploy

- **Every push to `main`** runs `.github/workflows/deploy.yml`: CI tests → build the image tagged with the commit SHA → `deploy/release.sh` (verify image → run migration job → update the Cloud Run service) → smoke test of the public URL (`deploy/smoke_test.py`). Google Cloud access uses Workload Identity Federation (no key files).
- **First-time cloud setup** (already done for this project): `./deploy/deploy.sh` creates Artifact Registry, Cloud SQL, secrets, service account, migration job and service. Safe to rerun; it never overwrites existing secrets.
- **Rollback:** run the Deploy demo workflow by hand with `image_tag` = the full commit SHA of an earlier image.
- **Health:** `GET /api/ready` answers when the app and the database are up.
- Data lives in Cloud SQL, so orders survive restarts and redeploys.

## How we work

- `main` is protected: changes arrive only by pull request with 1 approval from the partner.
- Flow: Issue → branch `feature/F-0x-...` or `docs/...` → staging branch (`sprint-1`, `sprint2`, `sprint3`, `lab-5`, `lab7`, `final`) → release PR into `main` → tag. Merge commits only, never squash.
- Tests first for rules and defects; every PR runs CI.
