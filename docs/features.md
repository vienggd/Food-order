# Feature inventory — Campus Café Pre-order

> **Living document.** Sprint 1 copy is frozen in `sprint_1/`. Version 5, 10 Dec 2026 (final delivery): every feature F-01..F-12 is released on `main`; the last ones (F-09 picker E2E, F-10, F-12, NFR-09) came in `v0.4.0-sprint3` (`17211cf`, PR #245). Test results are from `sprint3` `a6c9645` and the final Sprint 3 run on `0ec0cf7` (same code as `17211cf`; see traceability.md). Contracts: `sprint_2/sprints/F-05..F-12`.

Deliverable 1, part B (1 of 2). Issue #7. Traceability: [`traceability.md`](traceability.md). Sprint plan: [`sprints/plan.md`](sprints/plan.md).
Version 1 — 6 Nov 2026 (draft). Requirement IDs match the SRS (#6).

Roles: **CUSTOMER** (orders food), **OPERATOR** (café staff; one shop, sees all orders). Anonymous users can only reach `/login`.

## Summary

| ID | Feature | Sprint | Roles | Requirements | Business rules | Status |
|---|---|---|---|---|---|---|
| F-01 | Login, logout, "who am I" | 1 | anyone → CUSTOMER / OPERATOR | FR-01..FR-04, NFR-01, NFR-02 | — | Released in `v0.1.0-sprint1` (`12c1052`); re-tested on `sprint3` `a6c9645` |
| F-02 | Browse menu | 1 | CUSTOMER | FR-05 | BR-03 (sold-out shown) | Released in `v0.1.0-sprint1` (`12c1052`); re-tested on `sprint3` `a6c9645` |
| F-03 | Place order, my orders, order detail | 1 | CUSTOMER | FR-06..FR-08, NFR-04 | BR-01, BR-02, BR-03, BR-04, BR-05 | Released in `v0.1.0-sprint1` (`12c1052`); re-tested on `sprint3` `a6c9645` |
| F-04 | Operator queue + accept order | 1 | OPERATOR | FR-09, FR-10, NFR-04 | BR-06, BR-07 | Released in `v0.1.0-sprint1` (`12c1052`); re-tested on `sprint3` `a6c9645` |
| F-05 | Menu management + sold-out toggle | 2 | OPERATOR | FR-11 | BR-08, BR-09, BR-10 | Released in `v0.2.0-sprint2` (`df6db99`); re-tested on `sprint3` `a6c9645`: 17/17 AC pass |
| F-06 | Customer cancel / operator reject with reason | 2 | CUSTOMER, OPERATOR | FR-12, FR-13 | BR-11, BR-12 | Released in `v0.2.0-sprint2` (`df6db99`); re-tested on `sprint3` `a6c9645`: 21/21 AC pass (API + E2E) |
| F-07 | Fulfilment: PREPARING → READY → PICKED_UP | 2 | OPERATOR | FR-14 | BR-13 | Released in `v0.2.0-sprint2` (`df6db99`); re-tested on `sprint3` `a6c9645`: 19/19 AC pass (API + E2E) |
| F-08 | Simulated payment | 2 | CUSTOMER, OPERATOR | FR-15 | BR-14, BR-15, BR-16 | Released in `v0.2.0-sprint2` (`df6db99`); re-tested on `sprint3` `a6c9645`: 18/18 AC pass, incl. BR-15, BR-16 |
| F-09 | Pickup time slots + order cut-off | 3 | CUSTOMER, OPERATOR | FR-16 | BR-22, BR-23, BR-24 | Server rules and picker released in `v0.2.0-sprint2` (`df6db99`); picker E2E TEST-F09-15..17 (PR #226) released in `v0.4.0-sprint3` (`17211cf`). 17/17 AC pass on `sprint3` `a6c9645` |
| F-10 | Sales summary | 3 | OPERATOR | FR-17 | BR-17, BR-18, BR-19 | Released in `v0.4.0-sprint3` (`17211cf`, PR #221): 9/9 AC pass on `sprint3` `a6c9645`; live checks S5, S6 pass on `17211cf` (empty state only, no live order was both PAID and PICKED_UP) |
| F-11 | Order search / filter | 3 | CUSTOMER, OPERATOR | FR-18 | BR-25, BR-26, BR-27 | Released in `v0.2.0-sprint2`; re-tested on `sprint3` `a6c9645`: 17/17 AC pass |
| F-12 | Hardening: login rate limit, error states, accessibility | 3 | all | NFR-08, NFR-09 | BR-20, BR-21 | Tested on `sprint3` `a6c9645`: AC-12.1..12.9 pass (9/9); NFR-09: axe passes on all screens and dialog/cart/login keyboard checks pass (TEST-A11Y-01..08), full keyboard-only walk and screen-reader pass not done, so NFR-09 is partly verified. Released in `v0.4.0-sprint3` (`17211cf`, PRs #223, #227, #239); live checks S3, S4, S8 pass on `17211cf` |

All Sprint 1 features also follow NFR-03, NFR-05, NFR-06 and NFR-07.

Status values: Not started → Planned (in a sprint plan) → Specified (contract committed) → Implemented → Verified (tests pass on the release) → Released (tagged on `main`).

## Sprint 1 features

### F-01 Login, logout, "who am I"
- **What:** a seeded user logs in with email + password; the server creates a session; the app shows the user's name and role and sends them to their home page. Logout ends the session.
- **Screens:** S1 Login, shared header and route guards.
- **API:** `POST /api/auth/login`, `POST /api/auth/logout`, `GET /api/auth/me`.
- **Key decisions:** sessions in the `sessions` table, random id in an httpOnly cookie, 8 hours; bcrypt hashes; role always read from the session; same 401 message for unknown email and wrong password. No sign-up (seeded accounts only).
- **Issue / owner:** #2 / A (vieng). Contract: `docs/sprint_1/sprints/sprint-1/F-01-*.md`.

### F-02 Browse menu
- **What:** a customer sees every menu item with name and price; sold-out items are greyed out with a SOLD OUT badge and cannot be added.
- **Screens:** S2 Menu (menu list part).
- **API:** `GET /api/menu` → `{ id, name, price, isAvailable }`; price in satang.
- **Access:** CUSTOMER only (401 if not logged in, 403 for OPERATOR).
- **Issue / owner:** #3 / B (ninja). Contract: `docs/sprint_1/sprints/sprint-1/F-02-*.md`.

### F-03 Place order, my orders, order detail
- **What:** a customer builds a cart and places an order; the server checks every rule, calculates the total from database prices, and saves the order and its lines in one transaction. The customer can list their own orders and open one.
- **Screens:** S2 Menu (cart part), S3 My orders, S4 Order detail.
- **API:** `POST /api/orders` `{ items: [{ menuItemId, quantity }] }`, `GET /api/orders`, `GET /api/orders/:id`.
- **Rules:** BR-01 quantity 1–10 per line and at most 15 items in total per order (Lab 7 C-1); BR-02 1–20 lines, no duplicate item; BR-03 every item exists and is available, else nothing is saved; BR-04 server total, a price/total field in the request → 400; BR-05 each line keeps the item name and unit price at order time.
- **Access:** CUSTOMER only; another customer's order → 404 (same as a missing id).
- **Issue / owner:** #4 / B (ninja). Contract: `docs/sprint_1/sprints/sprint-1/F-03-*.md`.

### F-04 Operator queue + accept order
- **What:** an operator sees PLACED orders oldest first and accepts one; it becomes ACCEPTED and leaves the queue.
- **Screens:** S5 Operator order queue.
- **API:** `GET /api/operator/orders?status=PLACED`, `POST /api/operator/orders/:id/accept`.
- **Rules:** BR-06 only a PLACED order can be accepted (else 409); BR-07 two operators accepting at once → exactly one 200, the other 409 (conditional update `where status = PLACED`). Uses the order transition table and `canTransition()`.
- **Access:** OPERATOR only (403 for CUSTOMER).
- **Issue / owner:** #5 / A (vieng). Contract: `docs/sprint_1/sprints/sprint-1/F-04-*.md`.

## Shared groundwork (not a feature)
- Issue #1 setup: database schema (`users`, `sessions`, `menu_items`, `orders`, `order_lines`), seed data (2 customers, 1 operator, menu with one sold-out item; password from env `SEED_PASSWORD`), project skeleton and test setup. Used by all Sprint 1 features.
- Error shape for every feature: `{ error: { code, message, details } }` with VALIDATION_ERROR 400, UNAUTHENTICATED 401, FORBIDDEN 403, NOT_FOUND 404, INVALID_STATE 409.

## Change log

| Date | Change | Why |
|---|---|---|
| 6 Nov 2026 | First draft | Deliverable 1 part B |
| 6 Nov 2026 | F-01..F-04 status Verified: all tests pass on `sprint-1` (see traceability.md) (#28) | AC-B3 |
| 26 Nov 2026 | Updated F-06..F-12 statuses to reflect merged PRs #102, #106, #115, #118, #120 and open BR-16 PR #136 | Sync living feature inventory (S2-8b) |
| 27 Nov 2026 | Version 3 (Issue #186): F-05..F-09 and F-11 moved to Implemented and tested on `sprint2` `d10fac1` (results in traceability.md); F-10 and F-12 stated as not implemented | Deliverable 2 part D audit |
| 28 Nov 2026 | Version 4 (Issue #236): F-05..F-08, F-09 (server, picker) and F-11 marked Released in `v0.2.0-sprint2` and re-tested on `sprint3` `a6c9645`; F-09 picker E2E, F-10 and F-12 moved to Implemented and tested on `sprint3` (not released); NFR-09 stated as partly verified | Sprint 3 state after PRs #221, #223, #226, #227 |
| 10 Dec 2026 | Version 5 (final delivery): F-09 picker E2E, F-10, F-12 and NFR-09 marked Released in `v0.4.0-sprint3` (`17211cf`, PR #245), with the live checks S3–S8 from the Sprint 3 release notes | Final delivery, state of `final` |
