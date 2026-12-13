# Final Delivery Part A — Product overview, setup, and live demonstrations

Campus Café Pre-order — Team **Est** (`vienggd/Food-order`), Section **131**. Author: **ninja** (`NinjoMUDA`), Issue **#259**. Rubric: `project_final_delivery_v1.pdf` (local copy `docs/final_project_delivery.pdf`) §3.1 (35 pts).

> **State of this part (13 Dec 2026).** Every feature F-01..F-12 is built, tested and released. The final release is tag **`v1.0.0`** on `main` `ab63b62` (release PR #261, Deploy demo run `48589835132`, Cloud Run revision `food-order-00020-8ss`). Its product code is the same as `v0.4.0-sprint3` (`17211cf`); only documents changed. The official run on `ab63b62` passed: build OK, server 201, client 9, Playwright 96 passed, 8 skipped, 0 failed (`evidence/final-run-v1.0.0.txt`). Done since: independent re-test by EN-009_P3 on 12 Dec (Accepted with findings, Part D), redeploy persistence check on 13 Dec (A.3, new revision `food-order-00021-9xr`), live screenshots (Demo 6) and the video (Part E).

## A.1 Final product summary and scope completion (`F-01`..`F-12`)

**Campus Café Pre-order** eliminates queue bottlenecks at a single campus café: students and staff sign in (`CUSTOMER`), browse live menu availability, assemble an itemized cart (`1–20` unique items, `1–10` per line, capped at `15` total items after Lab 7 `C-1`), select ASAP or a 15-minute Bangkok pickup window (`08:00–16:45`, 15-minute cut-off, capacity 10), pay (simulated), and track status changes (`PLACED -> ACCEPTED -> PREPARING -> READY -> PICKED_UP`), while café staff (`OPERATOR`) manage menu prices/availability, accept or reject orders (triggering automatic simulated refunds on paid orders), filter/search any of the 7 statuses, and track sales summaries.

### Feature completion table

How to read it: "Built in" lists the pull requests that added the contract and the code (all merged with a merge commit after the other student's review). "Tests" lists the test IDs and files; every ID was checked with `git grep` on `final`. "Result" is from the run on `sprint3` `a6c9645` (traceability v4) and the final Sprint 3 run on `0ec0cf7` (build OK, server 201, client 9, Playwright 96 passed / 8 skipped / 0 failed). Both commits have the same product code as the release `17211cf`.

| Feature | Sprint | Status | Released in | Built in (PRs) | Tests (IDs → files) | AC passing |
|---|---|---|---|---|---|---|
| F-01 Login, logout, who am I | 1 | Done | `v0.1.0-sprint1` (`12c1052`) | #22 code, #25 E2E | TEST-F01-01..11 → `auth.test.ts`; -12..14 → `auth.spec.ts` | 14/14 |
| F-02 Browse menu | 1 | Done | `v0.1.0-sprint1` (`12c1052`) | #23 | TEST-F02-01..06 → `menu.test.ts`; -07 → `money.test.ts`; -08, -09 → `menu.spec.ts` | 7/7 |
| F-03 Place order, my orders, detail | 1 | Done | `v0.1.0-sprint1` (`12c1052`) | #26 code, #27 E2E, #39 fixes, #48 tab order | TEST-F03-01..16, -21, -22 → `orders.test.ts`; -17, -18, -23 → `cart.test.ts`; -19, -20, -24 → `orders.spec.ts` | 13/13 |
| F-04 Operator queue + accept | 1 | Done | `v0.1.0-sprint1` (`12c1052`) | #24 code, #25 E2E | TEST-F04-01..09, -14 → `operator.test.ts`; -10 → `transitions.test.ts`; -11..13 → `queue.spec.ts` | 13/13 |
| Lab 7 C-1: at most 15 items per order (BR-01) | Lab 7 | Done | `main` `704a66b` (PR #216), in tag `v0.3.0-rc1` | #103 contract, #112 code | TEST-L7-1..3 → `orders.test.ts`; -4 → `cart.test.ts`; -5 → `orders.spec.ts` | 4/4 (AC-L7-01..04) |
| F-05 Menu management | 2 | Done | `v0.2.0-sprint2` (`df6db99`) | #95 contract, #113 code | TEST-5.1..5.14 → `menu-management.test.ts`; -5.15..5.17 → `menu-admin.spec.ts` | 17/17 |
| F-06 Cancel / reject with reason | 2 | Done | `v0.2.0-sprint2` (`df6db99`) | #102 contract, #120 server, #144 UI + E2E | TEST-F06-01..16 → `cancel-reject.test.ts`; -17..21 → `cancel-reject.spec.ts` | 21/21 |
| F-07 Fulfilment | 2 | Done | `v0.2.0-sprint2` (`df6db99`) | #102 contract, #144 code | TEST-F07-01..15 → `fulfilment.test.ts`; -16..19 → `fulfilment.spec.ts` | 19/19 |
| F-08 Simulated payment | 2 | Done | `v0.2.0-sprint2` (`df6db99`) | #95 contract, #115 pay, #136 BR-16 refund, #154 BR-15 | TEST-8.1..8.15 → `payments.test.ts`; -8.16..8.18 → `payment.spec.ts` | 18/18 |
| F-09 Pickup slots + cut-off | 3 | Done | server + picker `v0.2.0-sprint2`; E2E `v0.4.0-sprint3` | #118 contract, #147 code, #226 E2E | TEST-F09-01..14 → `pickup-slots.test.ts`; -15..17 → `pickup-slots.spec.ts` | 17/17 |
| F-10 Sales summary | 3 | Done | `v0.4.0-sprint3` (`17211cf`) | #106 contract, #221 code | TEST-10.1..10.8 → `sales.test.ts`; -10.9 → `sales.spec.ts` | 9/9 |
| F-11 Search / filter | 3 | Done | `v0.2.0-sprint2` (`df6db99`) | #118 contract, #151 filter, #158 search | TEST-F11-01..06 → `order-filter.test.ts`; -07..15 → `order-search.test.ts`; -16 → `order-filter.spec.ts`; -17 → `order-search.spec.ts` | 17/17 |
| F-12 Login rate limit | 3 | Done | `v0.4.0-sprint3` (`17211cf`) | #106 contract (v1.1 in #223), #223 code | TEST-12.1..12.7, -12.9 → `login-rate-limit.test.ts`; -12.8 → `login-rate-limit.spec.ts` | 9/9 |

Total: 174 AC in F-01..F-12, all with a passing automated test. Lab 6 defect fixes (#138, #174) are covered by TEST-L6-121 (`orders.test.ts`, `operator.test.ts`) and TEST-L6-122..126, -128, -129, -132 (`e2e/lab6-fixes.spec.ts`).

### Non-functional requirements

| NFR | Status | Evidence (tests or check) |
|---|---|---|
| NFR-01 passwords and sessions | Done | TEST-F01-01, -08, -09, -11; `seed.test.ts` (bcrypt) |
| NFR-02 server is the authority | Done | TEST-F01-04, -06; TEST-F03-10, -14; `app.test.ts` (no stack trace) |
| NFR-03 one error format | Done | every API test asserts `error.code`; `app.test.ts`; TEST-10.6, TEST-12.2 for the new error paths |
| NFR-04 data integrity | Done | TEST-F03-03..10 (nothing saved on reject), TEST-F04-07 (20 parallel accepts), TEST-12.9 (20 parallel logins) |
| NFR-05 automated tests, tests first | Done | 174/174 AC with a passing test; RED/GREEN files in `docs/sprint_1/evidence/tdd/`, `docs/sprint_2/evidence/tdd/` |
| NFR-06 states on phone and desktop | Done | every Playwright test runs on phone (375 px) and desktop (1280 px) |
| NFR-07 deployable, no secrets | Done (manual check) | one Docker image on Cloud Run; `git grep` for the seed password finds nothing |
| NFR-08 login rate limit | Done | TEST-12.1..12.9; live check S3, S4 on `17211cf` (5 × 401 then 429) |
| NFR-09 accessibility | Partly done | TEST-A11Y-01..08 in `e2e/a11y.spec.ts` (#227, #239): axe finds no critical or serious issue on 8 screens; keyboard checks for dialogs, cart and login. Not done: a full keyboard-only walk of every journey and a manual screen-reader pass |

### Release history on `main`

| Tag | Commit | Date | What it added |
|---|---|---|---|
| `v0.1.0-sprint1` | `12c1052` | 21 Nov 2026 | F-01..F-04 |
| (Lab 6 releases) | `163fdb7`, `39bda5e` | 26 Nov 2026 | 9 Sprint 1 defect fixes from the Lab 6 UAT |
| `v0.2.0-sprint2` | `df6db99` | 27 Nov 2026 | F-05..F-08, F-09 server + picker, F-11 |
| `v0.3.0-rc1` | `92dae6e` | 28 Nov 2026 | Lab 7 C-1 (15 items) and Lab 7 documents |
| `v0.4.0-sprint3` | `17211cf` | 28 Nov 2026 | F-10, F-12, F-09 E2E, NFR-09 |
| `v1.0.0` | `ab63b62` | 10 Dec 2026 | final delivery release from `final` (PR #261); revision `food-order-00020-8ss` |

## A.2 Local reproduction & environment configuration

```bash
git clone https://github.com/vienggd/Food-order.git && cd Food-order
npm ci
cp server/.env.example server/.env           # set DATABASE_URL, TEST_DATABASE_URL, SEED_PASSWORD
docker compose up -d                         # starts PostgreSQL 16 on localhost:5433
npm run db:migrate && npm run db:seed        # applies Prisma migrations & synthetic accounts/menu
npm run dev                                  # UI on :5173, API on :3000
npm run build && npm test && npx playwright test
```

Seeded accounts (synthetic local/demo credentials): `alice@cafe.test` and `bob@cafe.test` (`CUSTOMER`), `staff@cafe.test` (`OPERATOR`). Secrets never live in Git; `CLOUD` runtime secrets (`food-order-database-url`, `food-order-seed-password`, `food-order-smoke-password`) are injected via GCP Secret Manager.

## A.3 Deployed architecture & durable Cloud SQL persistence check

Production runs at **`https://food-order-d4jdyxqbca-as.a.run.app`** (`asia-southeast1`): one stateless Docker container (`Express 5` + static `client/dist`) connecting via Unix socket to **Cloud SQL PostgreSQL 16** (`food-order-pg`). GitHub Actions workflow `.github/workflows/deploy.yml` builds and tags every `main` image by SHA, executes Prisma migrations in Cloud Run Job `food-order-migrate`, deploys the digest, and runs `deploy/smoke_test.py`.

**Durable data across re-deployment (rubric requirement):**

| Step | Evidence to collect on `v1.0.0` release | Status |
|---|---|---|
| 1. Pre-redeploy record | Place & pay an order on live `https://food-order-d4jdyxqbca-as.a.run.app` before the final redeploy; capture Order ID, total, and `PAID` status screenshot | **Done** 12 Dec on revision `food-order-00020-8ss`, recorded by EN-009_P3 (`songt888/event-registration-system#280`): #24 ฿185.00 PICKED_UP/Paid, #25 ฿55.00 CANCELLED/Refunded, #26 ฿75.00 REJECTED/Refunded, #27 ฿825.00 PLACED, #28 ฿50.00 PLACED pickup 10:30; sales 12 Dec = 1 order, ฿185.00 |
| 2. Redeploy new Cloud Run revision | Trigger final release merge (`v1.0.0`) or revision rollout; record new Cloud Run revision name and `/api/ready` (`database: connected`) output | **Done** 13 Dec 12:50–12:55 UTC: Deploy demo run `49111642869` (manual, same `main` `ab63b62`) success, smoke test passed; new revision **`food-order-00021-9xr`**; `/api/ready` → `{"status":"ready","db":"connected"}` |
| 3. Post-redeploy read-back | Reload the live app, open **My orders** and **Operator queue** / **Sales summary**, confirm the exact pre-redeploy order & payment record persists identically | **PASS** 13 Dec 13:29 UTC on `food-order-00021-9xr`: all five orders read back with the same status, payment and total; sales 12 Dec still 1 order, ฿185.00 (Demo 6) |

## A.4 End-to-end demonstrations (all released flows; Demo 6 is the live `v1.0.0` app)

All screenshots below are real Chromium `@2x` captures (`deviceScaleFactor: 2`, `0 px` horizontal overflow).

### Demo 1 — Sprint 1 Auth, Menu, Order Placement + `F-09` Pickup Slot & `BR-03` Validation

1. Invalid login (`F-01`) rejects without revealing account existence (`Incorrect email or password.`); `alice` logs into `/menu` where sold-out `Croissant` cannot be added (`BR-03`).
2. `alice` adds `Latte ×2` + `Thai Milk Tea ×1`, selects today pickup slot `16:45` (`F-09`), and places the order -> server calculates `฿180.00` (`BR-04`) and saves `Pickup: 16:45`.

![Sprint 1 invalid login error handling](../sprint_1/evidence/screenshots/F01-login-wrong-password-phone.png)
![Menu + Cart continuity with F-09 pickup slot picker (@2x)](../sprint_2/evidence/screenshots/S1-menu-cart-phone.png)
![Customer order detail confirming server total and Pickup 16:45 (@2x)](../sprint_2/evidence/screenshots/F09-slot-order-detail-phone.png)

### Demo 2 — Sprint 2 Simulated Payment (`F-08`), Cancel/Reject + Refund (`F-06`, `BR-16`), and Fulfilment Table (`F-07`, `BR-15`)

1. **Payment (`F-08`):** Customer pays `฿130.00` via Simulated Payment (zero card inputs); `■ Paid` persists across reload.
2. **Rejection + automatic refund (`F-06` + `BR-16`):** Operator rejects a `PAID` order with reason `"Out of oat milk"` -> customer sees exact reason and `Refunded ฿65.00 ... (simulated)`.
3. **Fulfilment + Payment Guard (`F-07` + `BR-15`):** Desktop queue (`7` aligned columns) enables **Mark picked up** on PAID orders while disabling it on UNPAID orders with `"Waiting for payment. The customer pays in the app."`.

![Simulated payment card and Paid badge persisted after reload (@2x)](../sprint_2/evidence/screenshots/F08-payment-paid-phone.png)
![Rejected paid order with exact reason and automatic refund (@2x)](../sprint_2/evidence/screenshots/F06-rejected-refunded-desktop.png)
![Desktop operator queue Ready tab with BR-15 payment guard (@2x)](../sprint_2/evidence/screenshots/F07-queue-ready-table-desktop.png)

### Demo 3 — Operator Menu Management (`F-05`), `BR-08` Duplicate Rejection, & Sprint 3 Slot Capacity / Search (`F-09 BR-24`, `F-11`)

![F-05 duplicate menu item name rejection preserving user input (@2x)](../sprint_2/evidence/screenshots/F05-duplicate-rejection-phone.png)
![F-09 real 409 slot-full rejection preserving cart contents (@2x)](../sprint_2/evidence/screenshots/F09-slot-full-rejection-phone.png)
![F-11 operator combined name and status search on 7-column table (@2x)](../sprint_2/evidence/screenshots/F11-operator-search-desktop.png)

### Demo 4 — Unauthorized Access Prevention (`FR-04`, `NFR-02`)

Customer `alice` attempting to open `/operator/menu` in the UI is redirected to `/menu` (`"You don't have access to that page."`); direct API probes enforce `401 UNAUTHENTICATED` (anonymous), `403 FORBIDDEN` (customer on `/api/operator/*`), and `404 NOT_FOUND` (customer on another customer's order). See **Part B** & **Deliverable 2 Part B** for full probe logs.

![Unauthorized route redirect to /menu with warning banner (@2x)](../sprint_2/evidence/screenshots/S2-forbidden-redirect-phone.png)

### Demo 5 — Final Sprint 3 Features on Live `v1.0.0` (`F-10` Sales Summary, `F-12` Rate Limit & A11y, Lab 7 `15-item` Cap Live Check)

| Demo item | Contract & verification target | Status |
|---|---|---|
| `F-10` Sales Summary (`/operator/sales`) | Daily order count + `PAID & PICKED_UP` revenue total (Asia/Bangkok) + Top 3 items (`AC-10.1..10.9`) | Built and released in `v0.4.0-sprint3`. Live check on `17211cf`: S5, S6 PASS (empty state, no order was both PAID and PICKED_UP). Final: **PASS** on `v1.0.0` — EN-009_P3 RT-07 (12 Dec): 1 order, ฿185.00, Latte ×2, Americano ×1; same after the redeploy (Demo 6); shown in the video at 1:57 |
| `F-12` Login Rate Limit (`POST /api/auth/login`) | 6th consecutive failed login for one email returns `429 RATE_LIMITED` + lockout banner (`BR-20`, `BR-21`, `NFR-08`) | Built and released in `v0.4.0-sprint3`. Live check on `17211cf`: S3 PASS (tries 1–5 → 401, 6–7 → 429, `Retry-After: 900`), S4 PASS (20 parallel → 5 × 401, 15 × 429). Live on `v1.0.0` (`food-order-00020-8ss`, 10 Dec): tries 1–5 → 401, 6–7 → 429, `Retry-After: 900` — **PASS** (`evidence/live-checks-v1.0.0.txt`); EN-009_P3 RT-09 PASS with minor UI finding #266. Video at 2:14 |
| Lab 7 `C-1` Max 15 Items on Live URL | Live Cloud Run UI & `400 VALIDATION_ERROR` rejection at 16 total items | Live checks L1–L8 PASS on `v0.3.0-rc1` (PR #229); same code in `v1.0.0`. EN-009_P3 RT-04 PASS on `v1.0.0` (order #27, 15 items, ฿825.00); video at 2:14 |
| Live `v1.0.0` Cloud Run E2E Walkthrough | Updated screenshots on `https://food-order-d4jdyxqbca-as.a.run.app` replacing staging screenshots above | **Done** 13 Dec: Demo 6 below (revision `food-order-00021-9xr`) |

### Demo 6 — Live `v1.0.0` after the redeploy (13 Dec 2026, revision `food-order-00021-9xr`)

Version: `v1.0.0` `ab63b62` on https://food-order-d4jdyxqbca-as.a.run.app. Steps: EN-009_P3 created orders #24–#28 on 12 Dec (revision `food-order-00020-8ss`) → we re-ran the Deploy demo workflow (run `49111642869`, new revision) → vieng logged in by hand as Alice, then as staff, and read everything back (13 Dec, 13:29 UTC). Full-size PNGs; no password on screen.

1. **Customer data survives (NFR-04, FR-07, FR-08).** Alice, **My orders**: expected #27 PLACED/Unpaid ฿825.00, #25 CANCELLED/Refunded ฿55.00, #24 PICKED_UP/Paid ฿185.00. Actual: the same.

![Alice's My orders on the new revision: #27, #25, #24 unchanged](evidence/redeploy-13dec/P1-alice-my-orders-after-redeploy.png)

2. **Payment record survives (F-08, BR-14, BR-15).** Order #24: Latte ×2 + Americano ×1 = ฿185.00, "Picked up. Enjoy!", Paid ฿185.00 (simulated). Actual: as expected.

![Order #24 detail: PICKED_UP, Paid ฿185.00, simulated payment](evidence/redeploy-13dec/P2-alice-order24-after-redeploy.png)

3. **Sales survive (F-10, BR-17..19).** Staff, **Sales**: 12 Dec = 1 order, ฿185.00 (same as EN-009_P3 RT-07); 11 Dec = 1 order, ฿185.00 from their first run; top items Latte ×4, Americano ×2. Actual: as expected.

![Sales summary on the new revision: 12 Dec 1 order ฿185.00](evidence/redeploy-13dec/P6-staff-sales-after-redeploy.png)

4. **Operator data survives (F-06, F-11).** Staff searches `bob`: #26 REJECTED/Refunded ฿75.00 and #28 PLACED/Unpaid ฿50.00 (plus Bob's 11 Dec orders #21, #23). Actual: as expected.

![Operator queue search "bob" on the new revision: #26 rejected and refunded, #28 placed](evidence/redeploy-13dec/P7-staff-queue-search-bob-after-redeploy.png)

5. **Access rules on the new revision (FR-04, NFR-02, NFR-03).** Alice `GET /api/operator/sales` → 403 FORBIDDEN; Alice `GET /api/orders/26` (Bob's order) → 404 "Order not found."; logged out `GET /api/orders` → 401 UNAUTHENTICATED. Actual: as expected, each in the one error format.

![403 FORBIDDEN for a customer on the sales API](evidence/redeploy-13dec/P3-alice-api-sales-403.png)
![404 NOT_FOUND for another customer's order](evidence/redeploy-13dec/P4-alice-api-order26-404.png)
![401 UNAUTHENTICATED when logged out](evidence/redeploy-13dec/P5-loggedout-api-orders-401.png)

6. **Rule rejection on the new revision (F-12, BR-20, BR-21, NFR-08).** Logged out, made-up email `final-lock-2041@cafe.test` (no real account), 6 wrong passwords. Expected: tries 1–5 "Incorrect email or password.", try 6 locked. Actual: tries 1–5 "Incorrect email or password."; try 6 "Too many failed logins. Try again in 15 minutes." and **Log in** disabled; the API then answered `429 RATE_LIMITED` with `Retry-After: 886` (13 Dec, 13:41 UTC).

![Login lock after 5 failed logins on the new revision: 429 RATE_LIMITED](evidence/redeploy-13dec/P8-login-lock-429-after-redeploy.png)
