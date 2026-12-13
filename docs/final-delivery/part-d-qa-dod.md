# Final Delivery Part D — Quality assurance, UAT, defects and Definition of Done

Campus Café Pre-order — Team **Est** (`vienggd/Food-order`), Section **131**. Rubric: `project_final_delivery_v1.pdf` §3.4 (20 pts).

> **Rule (§2, §3.4):** final results must come from the final version. Every result below comes from runs on the exact `v1.0.0` commit (`ab63b62`) on `main`, after it was deployed. Earlier runs are kept only to show history; they are never used as the final result.

Assessed version: tag **`v1.0.0`**, commit `ab63b62` (release PR #261), Cloud Run revision `food-order-00020-8ss`, live URL https://food-order-d4jdyxqbca-as.a.run.app.

## D.1 Final build, tests and CI on `v1.0.0`

| Check | Command | Last checkpoint: `sprint3` `0ec0cf7` (28 Nov) | Final `v1.0.0` |
|---|---|---|---|
| Production build | `npm run build` | OK | **OK** (exit 0), `ab63b62` |
| Server API + integration tests (real Postgres) | `cd server; npx vitest run` | 17 files, 201 passed, 0 failed | **PASS: 17 files, 201 passed, 0 failed**, `ab63b62` |
| Client unit tests | `cd client; npx vitest run` | 4 files, 9 passed, 0 failed | **PASS: 4 files, 9 passed, 0 failed**, `ab63b62` |
| Playwright E2E, phone + desktop, incl. axe | `npx playwright test` | 96 passed, 8 skipped, 0 failed, 0 flaky | **PASS: 96 passed, 8 skipped, 0 failed** (3.5 min), `ab63b62` |
| CI on the release PR | `ci-docker.yml` job `test-and-docker` | PR #245 green | **PASS**: release PR #261, run `48589153563` (`test-and-docker`, 2 m 31 s) |
| Deploy to Cloud Run + smoke test | `deploy.yml` → `deploy/release.sh` → `deploy/smoke_test.py` | run `46151557649` on `17211cf`, revision `food-order-00019-gpq`, success | **PASS**: run `48589835132` on `ab63b62`, revision `food-order-00020-8ss`, smoke test passed |

Full output: [`evidence/final-run-v1.0.0.txt`](evidence/final-run-v1.0.0.txt). Commands run exactly as in the table on the tag `v1.0.0` after a clean `npm ci`.

**Skipped tests (8, by design, not hidden failures):** single-viewport tests that only make sense on one screen size — TEST-L6-122, 124, 125, 126, 132 run on desktop only; TEST-L6-123, 129 and TEST-A11Y-06 run on phone only. Each runs and passes in its own viewport. No required test is disabled and no assertion was weakened.

**Test excerpts** (one domain rule, one access restriction): real code from tag `v1.0.0` (`ab63b62`), with their lines from the `v1.0.0` run (`evidence/final-run-v1.0.0.txt`). Setup for both: Vitest + Supertest against a real PostgreSQL test database, emptied and seeded again before each test (`beforeEach`: `resetDb()` from `server/tests/helpers.ts`, then `seed()`).

*Excerpt 1 — business rule BR-15 "no pickup before payment"* (F-08; `server/tests/payments.test.ts`):

```ts
describe("F-08 BR-15 PICKED_UP requires PAID", () => {
  const advance = (id: number, from = "READY", cookie = staff) =>
    request(app).post(`/api/operator/orders/${id}/advance`).set("Cookie", cookie).send({ from });

  it("TEST-8.14 blocks READY -> PICKED_UP while UNPAID with 409 and leaves READY unchanged", async () => {
    const o = await makeOrder("alice@cafe.test", "READY", "UNPAID");
    const res = await advance(o.id);
    expect(res.status).toBe(409);
    expect(res.body.error).toMatchObject({
      code: "INVALID_STATE",
      message: `Order #${o.id} is not paid yet.`,
      details: { status: "READY", paymentStatus: "UNPAID" },
    });
    const r = await row(o.id);
    expect([r.status, r.paymentStatus, r.pickedUpAt]).toEqual(["READY", "UNPAID", null]);
  });
```

Result on `v1.0.0`:

```text
✓ tests/payments.test.ts > F-08 BR-15 PICKED_UP requires PAID > TEST-8.14 blocks READY -> PICKED_UP while UNPAID with 409 and leaves READY unchanged 660ms
✓ tests/payments.test.ts > F-08 BR-15 PICKED_UP requires PAID > TEST-8.15 allows READY -> PICKED_UP when PAID and sets pickedUpAt 538ms
```

*Excerpt 2 — access restriction NFR-02 / FR-04* (record ownership and role; `server/tests/orders.test.ts`, `server/tests/operator.test.ts`):

```ts
it("TEST-F03-14 another customer's order and a missing id both give the same 404", async () => {
  const bobs = await place(bob, { items: [{ menuItemId: menu["Latte"], quantity: 1 }] });
  const other = await get(alice, `/api/orders/${bobs.body.id}`);
  const missing = await get(alice, "/api/orders/99999");
  for (const res of [other, missing]) {
    expect(res.status).toBe(404);
    expect(res.body).toEqual({ error: { code: "NOT_FOUND", message: "Order not found.", details: null } });
  }
});

it("TEST-F04-09 customers get 403 and anonymous users 401 on both endpoints; order unchanged", async () => {
  const o = await makeOrder("alice@cafe.test", "PLACED");
  expect((await queue(alice)).status).toBe(403);
  expect((await accept(o.id, alice)).status).toBe(403);
  expect((await request(app).get("/api/operator/orders")).status).toBe(401);
  expect((await request(app).post(`/api/operator/orders/${o.id}/accept`)).status).toBe(401);
  expect(await statusOf(o.id)).toBe("PLACED");
});
```

Result on `v1.0.0`:

```text
✓ tests/orders.test.ts > F-03 GET /api/orders and /api/orders/:id > TEST-F03-14 another customer's order and a missing id both give the same 404 1447ms
✓ tests/operator.test.ts > F-04 accept > TEST-F04-09 customers get 403 and anonymous users 401 on both endpoints; order unchanged 568ms
 Test Files  17 passed (17)
      Tests  201 passed (201)
```

The same rules hold on the live app: Part A Demo 6 (403, 404, 401 and the 429 login lock on revision `food-order-00021-9xr`).

## D.2 Lab 6 UAT with EN-009_P3 (closed)

- **EN-009_P3 tested our app** (Lab 5 version `b71cdb2`, 25 Nov): 12 findings, #121–#133. Triage with contract reasons: `docs/labs/lab-06/triage.md`.
  - **9 defects** (#121, #122, #123, #124, #125, #126, #128, #129, #132): tests first (RED `cd56600` / `d1bf95c`), fixed in PRs #138 and #174, deployed (`163fdb7` → `39bda5e`, revision `food-order-00009-jd9`), **re-tested PASS by EN-009_P3** (last one #132 on `39bda5e`, 27 Nov), closed.
  - **3 enhancements** (#130 cart focus, #131 sign-in errors announced, #133 email error cleared): agreed with EN-009_P3 as Sprint 3 work, built in PR #227 (NFR-09), **re-tested PASS** live on `v0.4.0-sprint3` (`17211cf`, 28 Nov), closed.
  - EN-009_P3 signed **Accepted** for our release `39bda5e` (`songt888/event-registration-system#129`).
- **We tested EN-009_P3's app:** 13/13 findings verified after their fixes; we signed **Accepted** (`songt888/event-registration-system#126`).

## D.3 Final independent re-test on `v1.0.0`

Testers: **EN-009_P3** (Kirakit Kingkaew, Nattakit Prasertsak). They did not build this app, so this is independent acceptance (§3.4). Cases and handoff: [`uat-retest-cases.md`](uat-retest-cases.md), [`uat-handoff.md`](uat-handoff.md). The cases reuse the Lab 6 journeys (UAT-01..06) and add every journey changed after Lab 6.

| Case | What | Lab 6 case reused | Tester | Version | Result |
|---|---|---|---|---|---|
| RT-00 | Version check, sales baseline | — | Kirakit Kingkaew (A, `songt888`), 12 Dec 10:08 ICT | `v1.0.0` `ab63b62` | **PASS** — `/api/ready` 200, database connected; baseline S0 = ฿0.00, C0 = 0 |
| RT-01 | Order → accept → prepare → ready → pickup blocked until paid → pay → picked up | UAT-01 | Kirakit Kingkaew (A, `songt888`), 12 Dec 10:08 ICT | `v1.0.0` `ab63b62` | **PASS** — order #24, ฿185.00; pickup blocked while unpaid; after simulated payment PICKED_UP and Paid, still Paid after reload |
| RT-02 | Pay then cancel → refund; no cancel after accept | — (F-06, F-08) | Kirakit Kingkaew (A, `songt888`), 12 Dec 10:08 ICT | `v1.0.0` `ab63b62` | **PASS** — order #25, ฿55.00; paid, then cancelled → CANCELLED and Refunded after reload |
| RT-03 | Reject paid order, reason 3–200 chars → refund | — (F-06, F-08) | Kirakit Kingkaew (A, `songt888`), 12 Dec 10:08 ICT | `v1.0.0` `ab63b62` | **PASS** — order #26, ฿75.00; short reason refused, valid reason saved → REJECTED and Refunded |
| RT-04 | 10 per item, 15 per order (Lab 7 C-1), sold-out item | UAT-02 | Kirakit Kingkaew (A, `songt888`), 12 Dec 10:08 ICT | `v1.0.0` `ab63b62` | **PASS** — order #27, ฿825.00; 10-per-item and 15-per-order limits held; Croissant sold out |
| RT-05 | Pickup slot, closed slots | — (F-09) | Kirakit Kingkaew (A, `songt888`), 12 Dec 10:08 ICT | `v1.0.0` `ab63b62` | **PASS** — order #28, ฿50.00; closed slots disabled; pickup 10:30 kept after reopening |
| RT-06 | Filter my orders, operator search | — (F-11) | Nattakit Prasertsak (B, `stickkersz`), 12 Dec 12:20–12:43 ICT | `v1.0.0` `ab63b62` | **PASS** — Cancelled filter shows #25; search `#27` gives exactly #27, `ali` only Alice's orders, `zzzz` "No orders match your search." |
| RT-07 | Sales counts only paid + picked up | — (F-10) | Nattakit Prasertsak (B, `stickkersz`), 12 Dec 12:20–12:43 ICT | `v1.0.0` `ab63b62` | **PASS** — sales for 12 Dec: **1 order, ฿185.00** (= S0 + ฿185.00, C0 + 1); top items Latte ×2, Americano ×1 |
| RT-08 | 403 wrong role, 404 other customer, 401 no session (UI + API) | UAT-03 | Nattakit Prasertsak (B, `stickkersz`), 12 Dec 12:20–12:43 ICT | `v1.0.0` `ab63b62` | **PASS** — Alice `/api/operator/sales` 403 FORBIDDEN; Bob `/orders/24` "Order not found." and `/api/orders/24` 404 NOT_FOUND; logged out `/api/orders` 401 UNAUTHENTICATED |
| RT-09 | Login lock after 5 failures (429) | UAT-05 | Nattakit Prasertsak (B, `stickkersz`), 12 Dec 12:20–12:43 ICT | `v1.0.0` `ab63b62` | **PASS with finding F-1** — tries 1–5 "Incorrect email or password.", try 6 "Too many failed logins. Try again in 15 minutes."; lock still counts down after reload (server holds BR-21). Finding: the form keeps **Log in** disabled for every email until reload → #266, minor |
| RT-10 | Orders and payment states after log out / log in | UAT-04 | Nattakit Prasertsak (B, `stickkersz`), 12 Dec 12:20–12:43 ICT | `v1.0.0` `ab63b62` | **PASS** — after a fresh log in: #24 PICKED_UP/Paid ฿185.00, #25 CANCELLED/Refunded, #27 PLACED/Unpaid (Alice); #26 REJECTED/Refunded with its reason, #28 PLACED pickup 10:30 (Bob) |

**Result: 11 cases — 10 PASS, 1 PASS with finding (RT-09), 0 FAIL.** Both halves ran on the same day on the same orders (#24–#28), so the RT-07 sales check is valid.

**Acceptance decision by EN-009_P3: Accepted with findings (F-1)** for `v1.0.0` (`ab63b62`), signed by Kirakit Kingkaew and Nattakit Prasertsak on 12 Dec 2026 (`songt888/event-registration-system#280`). Their reason: every rule in the cases held; F-1 is a minor UI defect that breaks no business rule and leaks no data.

**Our answer to F-1:** triaged on #266 as a **minor UI defect** — the server lock per email is correct (BR-21, NFR-08 hold); only the form state is wrong. It is not fixed in the frozen `v1.0.0`; it is in the defect register (D.4) with its next action.

### D.3b Our final UAT of EN-009_P3's app (we were the testers)

We ran EN-009_P3's final UAT on their `v1.0.1` (`5f2314a`) on 13 Dec 2026: **16 cases (UAT-01..13 and their re-tests RT-1..RT-3), all PASS**, one minor layout note (F-1: on a narrow screen the organizer table scrolls inside its box, so some buttons are off screen until you scroll it). No critical or major defect. Decision: **Accepted with notes**, signed by vieng and ninja. Results, run ids and screenshots: `songt888/event-registration-system#281`.

**Our own post-deployment checks** (developer checks, listed separately because they are not independent acceptance):

| Check | How | Result |
|---|---|---|
| Health | `GET /api/ready` → `{"status":"ready","db":"connected"}` | **PASS** 10 Dec 23:23, [`evidence/live-checks-v1.0.0.txt`](evidence/live-checks-v1.0.0.txt) |
| Data survives redeploy (UAT-PERSIST) | place and pay an order, staff picks it up → note order and sales total → re-run the Deploy demo workflow for the same commit (new revision) → read the order and the sales total back | **PASS**: before = EN-009_P3's 12 Dec record on `food-order-00020-8ss` (#24–#28, sales 1 order ฿185.00); redeploy run `49111642869` (13 Dec, same `ab63b62`) → revision `food-order-00021-9xr`; read-back 13 Dec 13:29 UTC: all five orders, payments and the 12 Dec sales unchanged (Part A, Demo 6) |
| NFR-08 live | 5 wrong logins for a throwaway email → 6th gets 429 with `Retry-After` | **PASS**: tries 1–5 → 401 "Incorrect email or password.", 6–7 → 429 `RATE_LIMITED`, `Retry-After: 900` |
| NFR-02 live | anonymous 401, customer on operator API 403, other customer's order 404 | **PASS**: anonymous 401 `UNAUTHENTICATED` on `/api/auth/me`, `/api/orders`, `/api/orders/1`, `/api/operator/orders`, `/api/operator/sales`, `/api/slots`, `/api/menu` (10 Dec); Alice `/api/operator/sales` 403 and `/api/orders/26` 404 on `food-order-00021-9xr` (13 Dec, Part A Demo 6), also EN-009_P3 RT-08 |

## D.4 Defect register

| ID | Found by / when | Severity | Affected behaviour | Fix (PR / commit) | Re-test | Status |
|---|---|---|---|---|---|---|
| #121 | EN-009_P3, Lab 6 | as triaged in `triage.md` | malformed order ids (`0x2`, `2e0`) accepted | #138 `c576273` | EN-009_P3 PASS on `163fdb7` | Closed |
| #122 | EN-009_P3, Lab 6 | as triaged | access warning stays after logout | #138 `c576273` | EN-009_P3 PASS on `163fdb7` | Closed |
| #123 | EN-009_P3, Lab 6 | as triaged | phone cart bar covers last menu item | #138 `c576273` | EN-009_P3 PASS on `163fdb7` | Closed |
| #124 | EN-009_P3, Lab 6 | as triaged | "Order #N placed!" stays after reload | #138 `c576273` | EN-009_P3 PASS on `163fdb7` | Closed |
| #125 | EN-009_P3, Lab 6 | as triaged | list and detail status out of sync | #138 `c576273` | EN-009_P3 PASS on `163fdb7` | Closed |
| #126 | EN-009_P3, Lab 6 | as triaged | some invalid sign-ins show a generic error | #138 `c576273` | EN-009_P3 PASS on `163fdb7` | Closed |
| #128 | EN-009_P3, Lab 6 | as triaged | Cart tab counts items, not lines | #138 `c576273` | EN-009_P3 PASS on `163fdb7` | Closed |
| #129 | EN-009_P3, Lab 6 | as triaged | phone top bar without café brand | #138 `c576273` | EN-009_P3 PASS on `163fdb7` | Closed |
| #132 | EN-009_P3, Lab 6 | as triaged | queue column labels hidden from assistive tech | #138, #174 `b5bddb9` | EN-009_P3 PASS on `39bda5e` | Closed |
| F-12 race | ninja, review of PR #223 (Sprint 3) | major | 20 parallel wrong logins all got 401 (limit bypassed) | contract v1.1 AC-12.9, RED then fix in #223 | TEST-12.9 + live check (5×401, 15×429) on `17211cf` | Closed |
| TEST-A11Y-03 | regression on `a6c9645` (Sprint 3) | minor (test only) | test locator matched two headings | #239 `2dd7f21` | 0 failed on `0ec0cf7` | Closed |
| #266 (F-1) | EN-009_P3 (Nattakit Prasertsak), RT-09 on `v1.0.0`, 12 Dec | minor (UI only) | after the 6th failed login the **Log in** button stays disabled for every email until the page is reloaded; the server lock per email is correct (BR-21, NFR-08 hold), no data exposed | not fixed in the frozen `v1.0.0`; next action: reset the form lock when the email field changes, with a Playwright test | — | **Open** (known; accepted by EN-009_P3 as "Accepted with findings") |

**Open critical or major defects:** none — confirmed by the independent `v1.0.0` re-test (10 PASS, 1 PASS with a minor finding, #266). **Blockers:** none. **Open minor defects:** 1 (#266).

## D.5 Known limitations and technical debt

Only real design or code compromises are listed here. No required feature is unfinished.

| Item | Impact | Next action |
|---|---|---|
| Item availability is read without a row lock when an order is placed (`server/src/orders/routes.ts`, `shortcut:` note) | an item marked sold out in the same millisecond as an order can still be ordered once | lock the item rows (`SELECT … FOR SHARE`) inside the order transaction, with a concurrency test |
| Runtime image keeps dev packages (`Dockerfile`, `ponytail:` note) because the migration job needs the Prisma CLI | bigger image, slower cold start | split a small migration image, or prune to production + `prisma` |
| Pickup slot picker is a plain select list (`SlotPicker.tsx`) | works and passes axe, but slots are less easy to scan on a phone | a slot grid if users ask for it |
| Payment is simulated by design (no real money, no card fields) | cannot take real payments | a payment provider would need its own contract, security review and tests |
| Login rate limit counts per email only (BR-21, by decision) | one attacker can lock out a known email for 15 minutes | add a per-IP limit or CAPTCHA if abuse is seen |
| **NFR-09 accessibility: verification INCOMPLETE** (not debt: a required check not fully done) | axe finds no critical or serious issue on 8 screens and keyboard checks pass for dialogs, cart and login (TEST-A11Y-01..08, PASS on `v1.0.0`), but there was no full keyboard-only walk of every journey and no manual screen-reader pass, so NFR-09 ("works by keyboard only") is not fully shown | do a keyboard-only walk of all journeys and one screen-reader pass (NVDA), record the results against NFR-09 |
| 8 single-viewport E2E tests skip in the other viewport | none; each runs in its own viewport | keep; documented in D.1 |
| Process: Issues #157 and #240 have no branch link in the Development sidebar (branches created before the issue) | traceability by PR link only | kept visible; every newer issue uses `gh issue develop` |

## D.6 Reproducible setup (summary; full steps in `README.md`)

- **Needs:** Node 24, Docker Desktop.
- **Config:** copy `server/.env.example` to `server/.env`. Names: `DATABASE_URL`, `TEST_DATABASE_URL`, `SEED_PASSWORD`, optional `SMOKE_PASSWORD`, `PORT`, `NODE_ENV`, `CLIENT_DIST`. No values in Git.
- **Run:** `npm ci` → `npm run db:up` → `npm run db:migrate` → `npm run db:seed` → `npm run dev`. Whole app in Docker: `docker compose --profile app up --build -d`.
- **Test:** `npm run build`, `npm test`, `npx playwright install chromium`, `npm run test:e2e`.
- **Deploy:** push to `main` → `deploy.yml` (CI → image by commit SHA → migration job → Cloud Run update → smoke test). First setup `deploy/deploy.sh`; rollback by re-running the workflow with an earlier `image_tag`.
- **Data:** Cloud SQL (PostgreSQL 16); safe test accounts are synthetic and their password is sent privately, never in Git or the PDF.

## D.7 Product Definition of Done review

| DoD item | Evidence at `v1.0.0` | Status |
|---|---|---|
| All F-01..F-12 and Lab 7 C-1 built and merged to `main` | Part A completion table; release PR #261 into `main`; tag `v1.0.0` | **Done** |
| Full automated suite passes on the exact commit, no disabled required tests | D.1, [`evidence/final-run-v1.0.0.txt`](evidence/final-run-v1.0.0.txt) | **Done** (`ab63b62`) |
| Every FR, BR and important NFR verified | Part C matrix from the `v1.0.0` run | **Done** (`ab63b62`): every FR and BR PASS; NFR-01..08 PASS; NFR-09 **INCOMPLETE** (keyboard-only walk and screen-reader pass not done, D.5) |
| Every change reviewed by the partner and integrated through a staging branch | Part B chains; PR history | Done (all PRs reviewed and merged by the other student) |
| Independent acceptance | D.3 (EN-009_P3 on `v1.0.0`) | **Done**: Accepted with findings (1 minor, #266), 12 Dec, `songt888/event-registration-system#280` |
| Deployed through the pipeline; data survives redeploy | D.1 deploy run, D.3 UAT-PERSIST | **Done**: deployed by run `48589835132`; redeploy run `49111642869` → `food-order-00021-9xr`, data read back unchanged (UAT-PERSIST PASS) |
| Documents current (SRS, SDS, contracts, README) | Part C appendices; README | **Done**: SRS, system SDS, feature inventory, contracts and traceability in `v1.0.0` are the versions in the appendices (Part C, C0); README setup checked in #252 |
| No secrets in Git, docs or PDF | `git grep` on `v1.0.0` + PDF review | Git: **Done** 10 Dec — the local seed password is in 0 files of `v1.0.0`; a pattern scan (keys, tokens, private keys) finds only placeholders and variable names (`deploy/deploy.sh`). PDF: **Done** 13 Dec — text of the built PDF searched for the seed password (0 hits) and for key, token and private-key patterns (0 hits); every screenshot read at full size, passwords only as dots |
| Known defects, limitations and debt listed | D.4, D.5 | Done |
