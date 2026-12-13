# Final Delivery Part C — Final requirements and verification traceability

Campus Café Pre-order. Issue #193 (draft), refreshed for the final delivery. Author: ninja. Reviewer: vieng. Handout: `project_final_delivery_v1.pdf` section 3.3 (20 points).

**What this part shows.** The whole requirement baseline (FR-01..FR-18, BR-01..BR-27, NFR-01..NFR-09) traced to acceptance criteria, test IDs, test files and results. Every test ID in this file was checked with `git grep` on the staging branch `final` (`49b0295`, 10 Dec 2026): 211 distinct IDs exist in `server/tests`, `client/src` and `e2e`, and every ID named here is one of them.

**Two result columns, on purpose.** The handout says an old passing run does not prove the final release. So:
- **Latest result** is the last full run before the final release: `sprint3` `a6c9645` (traceability v4, 28 Nov 2026), confirmed by the final Sprint 3 run on `0ec0cf7` (build OK; server 201 passed; client 9 passed; Playwright 96 passed, 8 skipped, 0 failed). `0ec0cf7`, the release `v0.4.0-sprint3` (`17211cf`) and `final` have the same product code (`git diff` of `server`, `client`, `e2e`, `prisma` and the package files is empty).
- **Final result** comes only from the run on the exact `v1.0.0` commit `ab63b62` (10 Dec 2026, `docs/final-delivery/evidence/final-run-v1.0.0.txt`): build OK; server 17 files, 201 passed; client 4 files, 9 passed; Playwright 96 passed, 8 skipped, 0 failed. Every test ID named in this file is in that log as passed (99 IDs checked).

Allowed final values (handout): `PASS`, `FAIL`, `SKIPPED`, `INCOMPLETE`, each with the commit. A planned check is never written as PASS.

## C0. What Part C of the PDF contains and where each piece lives

| Required in the PDF | Source in the repository | State on `final` |
|---|---|---|
| Final SRS | `docs/srs.md` (version 4.1, 28 Nov 2026) | Up to date with the Sprint 3 release |
| Feature inventory | `docs/features.md` (version 5, 10 Dec 2026) | Every feature released |
| System-Level SDS | `docs/system-sds.md` (version 4, 28 Nov 2026) | Includes `login_failures`, the sales API and the 429 path |
| All feature contracts with AC and STS | `docs/sprint_1/sprints/sprint-1/F-01..F-04`, `docs/sprint_2/sprints/F-05..F-12` | Appendices; F-12 is v1.1 (AC-12.9 added from review) |
| Requirement-to-verification matrix, per AC | `docs/traceability.md` (version 4, 28 Nov 2026) | 174 AC, each with a passing test on `a6c9645` |
| Whole-baseline matrix and NFR checks | this file, sections C1 to C4 | Final column filled from the `v1.0.0` run (`ab63b62`) |

Detailed documents go into appendices of the same PDF with internal page references (handout section 4).

## C1. Requirement → AC → test → file → result (whole baseline)

Columns follow the handout: requirement, feature, AC, test IDs, file, result and version. Test files are in `server/tests/` (API), `client/src/lib/` (unit) and `e2e/` (Playwright, phone and desktop).

| Req | Requirement (short) | Feature | AC | Test IDs | File(s) | Latest result (`a6c9645`) | Final result (`v1.0.0`) |
|---|---|---|---|---|---|---|---|
| BR-01 | Quantity per line is a whole number 1–10; **C-1:** at most 15 items in total per order | F-03 | AC-F03-02, AC-F03-12, AC-L7-01..04 | TEST-F03-02, -03 (API); -18 (unit); TEST-L7-1..3 (API), -4 (unit), -5 (E2E) | `orders.test.ts`, `cart.test.ts`, `orders.spec.ts` | PASS | PASS `ab63b62` |
| BR-02 | 1–20 lines, no duplicate menu item | F-03 | AC-F03-03, AC-F03-12 | TEST-F03-04, -05, -06, -07 (API); -17, -18, -23 (unit) | `orders.test.ts`, `cart.test.ts` | PASS | PASS `ab63b62` |
| BR-03 | Every item exists and is available, else nothing is saved | F-02, F-03 | AC-F02-02, AC-F02-06, AC-F03-04, AC-F03-11 | TEST-F02-02 (API), -08 (E2E); TEST-F03-08, -09 (API), -20 (E2E) | `menu.test.ts`, `menu.spec.ts`, `orders.test.ts`, `orders.spec.ts` | PASS | PASS `ab63b62` |
| BR-04 | Server calculates the total; price/total in request → 400 | F-03 | AC-F03-01, AC-F03-05 | TEST-F03-01, -10 (API) | `orders.test.ts` | PASS | PASS `ab63b62` |
| BR-05 | Order line keeps item name and unit price at order time | F-03 | AC-F03-06 | TEST-F03-11 (API) | `orders.test.ts` | PASS | PASS `ab63b62` |
| BR-06 | Only a PLACED order can be accepted, else 409 | F-04 | AC-F04-05, AC-F04-06, AC-F04-10 | TEST-F04-05, -06 (API); -10 (unit) | `operator.test.ts`, `transitions.test.ts` | PASS | PASS `ab63b62` |
| BR-07 | Two operators accept at once → one 200, one 409 | F-04 | AC-F04-07, AC-F04-13 | TEST-F04-07 (API, 20 parallel); -13 (E2E) | `operator.test.ts`, `queue.spec.ts` | PASS | PASS `ab63b62` |
| BR-08 | Menu name 1–60 characters, unique ignoring case | F-05 | AC-5.3, AC-5.4, AC-5.5, AC-5.17 | TEST-5.3, -5.4, -5.5 (API); -5.17 (E2E) | `menu-management.test.ts`, `menu-admin.spec.ts` | PASS | PASS `ab63b62` |
| BR-09 | Menu price whole satang 1–100000 | F-05 | AC-5.6, AC-5.7 | TEST-5.6, -5.7 (API) | `menu-management.test.ts` | PASS | PASS `ab63b62` |
| BR-10 | Sold out / price edit affects new orders only | F-05 | AC-5.8, AC-5.9, AC-5.10 | TEST-5.8, -5.9, -5.10 (API) | `menu-management.test.ts` | PASS | PASS `ab63b62` |
| BR-11 | Customer cancels own order only while PLACED | F-06 | AC-F06-01..06 | TEST-F06-01..06 (API) | `cancel-reject.test.ts` | PASS | PASS `ab63b62` |
| BR-12 | Reject only PLACED, reason 3–200, accept/reject race | F-06 | AC-F06-07..14 | TEST-F06-07..14 (API) | `cancel-reject.test.ts` | PASS | PASS `ab63b62` |
| BR-13 | One step at a time ACCEPTED→PREPARING→READY→PICKED_UP | F-07 | AC-F07-01..15 | TEST-F07-01..15 (API, unit) | `fulfilment.test.ts` | PASS | PASS `ab63b62` |
| BR-14 | Pay own order once; not CANCELLED/REJECTED/PICKED_UP | F-08 | AC-8.1..AC-8.10, AC-8.16 | TEST-8.1..8.10 (API); -8.16 (E2E) | `payments.test.ts`, `payment.spec.ts` | PASS | PASS `ab63b62` |
| BR-15 | PICKED_UP needs payment PAID | F-08 (in F-07 route) | AC-8.14, AC-8.15, AC-8.17 | TEST-8.14, -8.15 (API); -8.17 (E2E) | `payments.test.ts`, `payment.spec.ts` | PASS | PASS `ab63b62` |
| BR-16 | Cancel/reject of a PAID order → REFUNDED | F-08 (in F-06 routes) | AC-8.11, AC-8.12, AC-8.13 | TEST-8.11..8.13 (API) | `payments.test.ts` | PASS | PASS `ab63b62` |
| BR-17 | Only PICKED_UP and PAID orders count as sales | F-10 | AC-10.1, AC-10.2 | TEST-10.1, -10.2 (API) | `sales.test.ts` | PASS | PASS `ab63b62` |
| BR-18 | Sales days are Asia/Bangkok days | F-10 | AC-10.3 | TEST-10.3 (API) | `sales.test.ts` | PASS | PASS `ab63b62` |
| BR-19 | Top 3 items by quantity, ties by name | F-10 | AC-10.4 | TEST-10.4 (API) | `sales.test.ts` | PASS | PASS `ab63b62` |
| BR-20 | Successful login clears failed count | F-12 | AC-12.5 | TEST-12.5 (API) | `login-rate-limit.test.ts` | PASS | PASS `ab63b62` |
| BR-21 | Failed logins counted per email | F-12 | AC-12.3, AC-12.7 | TEST-12.3, -12.7 (API) | `login-rate-limit.test.ts` | PASS | PASS `ab63b62` |
| BR-22 | Pickup slots 15 min apart in 08:00–16:45 (today, Bangkok) | F-09 | AC-F09-01, -05, -07, -12 | TEST-F09-01, -05, -07, -12 (API) | `pickup-slots.test.ts` | PASS | PASS `ab63b62` |
| BR-23 | Orders for a pickup slot close 15 min before start | F-09 | AC-F09-02, -03, -04, -06 | TEST-F09-02, -03, -04, -06 (API) | `pickup-slots.test.ts` | PASS | PASS `ab63b62` |
| BR-24 | Slot capacity 10; cancelled/rejected free space; ASAP excluded | F-09 | AC-F09-08..11 | TEST-F09-08..11 (API) | `pickup-slots.test.ts` | PASS | PASS `ab63b62` |
| BR-25 | A customer only ever gets their own orders, filtered or not | F-11 | AC-F11-04 | TEST-F11-04 (API) | `order-filter.test.ts` | PASS | PASS `ab63b62` |
| BR-26 | Operator search `q` matches the order number exactly, or part of the customer name, ignoring case | F-11 | AC-F11-07..09, AC-F11-12, AC-F11-14 | TEST-F11-07, -08, -09, -12, -14 (API); -17 (E2E) | `order-search.test.ts`, `order-search.spec.ts` | PASS | PASS `ab63b62` |
| BR-27 | Filters combine with AND; no match is an empty list, not an error | F-11 | AC-F11-06, AC-F11-10, AC-F11-13 | TEST-F11-06, -10, -13 (API) | `order-filter.test.ts`, `order-search.test.ts` | PASS | PASS `ab63b62` |
| FR-01 | Log in with email + password | F-01 | AC-F01-01..05, AC-F01-12, AC-F01-13 | TEST-F01-01..05 (API); -12, -13 (E2E) | `auth.test.ts`, `auth.spec.ts` | PASS | PASS `ab63b62` |
| FR-02 | Log out | F-01 | AC-F01-09, AC-F01-12 | TEST-F01-09 (API); -12 (E2E) | `auth.test.ts`, `auth.spec.ts` | PASS | PASS `ab63b62` |
| FR-03 | Show current user and send to role home | F-01 | AC-F01-06, AC-F01-07, AC-F01-12, AC-F01-14 | TEST-F01-06, -07 (API); -12, -14 (E2E) | `auth.test.ts`, `auth.spec.ts` | PASS | PASS `ab63b62` |
| FR-04 | Server checks role on every protected endpoint | F-01 (used by F-02..F-04) | AC-F01-10, AC-F01-14, AC-F02-03, AC-F02-04, AC-F03-09, AC-F04-09 | TEST-F01-10 (API), -14 (E2E); TEST-F02-03..05; TEST-F03-15, -16; TEST-F04-09 (API) | `auth.test.ts`, `auth.spec.ts`, `menu.test.ts`, `orders.test.ts`, `operator.test.ts` | PASS | PASS `ab63b62` |
| FR-05 | View menu with price and availability | F-02 | AC-F02-01, -02, -05, -06, -07 | TEST-F02-01, -02, -06 (API); -07 (unit); -08, -09 (E2E) | `menu.test.ts`, `money.test.ts`, `menu.spec.ts` | PASS | PASS `ab63b62` |
| FR-06 | Place an order | F-03 | AC-F03-01..05, AC-F03-10..12 | TEST-F03-01..10 (API); -17, -18 (unit); -19, -20 (E2E) | `orders.test.ts`, `cart.test.ts`, `orders.spec.ts` | PASS | PASS `ab63b62` |
| FR-07 | List my orders | F-03 | AC-F03-07, AC-F03-10 | TEST-F03-12 (API); -19 (E2E) | `orders.test.ts`, `orders.spec.ts` | PASS | PASS `ab63b62` |
| FR-08 | View my order detail | F-03 | AC-F03-06, AC-F03-08, AC-F03-10 | TEST-F03-11, -13, -14, -21, -22 (API); -19 (E2E) | `orders.test.ts`, `orders.spec.ts` | PASS | PASS `ab63b62` |
| FR-09 | Operator queue of PLACED orders, oldest first | F-04 | AC-F04-01..03, AC-F04-11 | TEST-F04-01..03 (API); -11 (E2E) | `operator.test.ts`, `queue.spec.ts` | PASS | PASS `ab63b62` |
| FR-10 | Accept an order | F-04 | AC-F04-04..08, AC-F04-12, AC-F04-13 | TEST-F04-04..08, -14 (API); -12, -13 (E2E) | `operator.test.ts`, `queue.spec.ts` | PASS | PASS `ab63b62` |
| FR-11 | Menu management | F-05 | AC-5.1..AC-5.17 | TEST-5.1..5.14 (API); -5.15..5.17 (E2E) | `menu-management.test.ts`, `menu-admin.spec.ts` | PASS | PASS `ab63b62` |
| FR-12 | Customer cancel | F-06 | AC-F06-01..06, AC-F06-16..18 | TEST-F06-01..06 (API); -16 (unit); -17, -18 (E2E) | `cancel-reject.test.ts`, `cancel-reject.spec.ts` | PASS | PASS `ab63b62` |
| FR-13 | Operator reject with reason | F-06 | AC-F06-07..15, AC-F06-19..21 | TEST-F06-07..15 (API); -19..21 (E2E) | `cancel-reject.test.ts`, `cancel-reject.spec.ts` | PASS | PASS `ab63b62` |
| FR-14 | Fulfilment PREPARING → READY → PICKED_UP | F-07 | AC-F07-01..19 | TEST-F07-01..15 (API, unit); -16..19 (E2E) | `fulfilment.test.ts`, `fulfilment.spec.ts` | PASS | PASS `ab63b62` |
| FR-15 | Simulated payment | F-08 | AC-8.1..AC-8.18 | TEST-8.1..8.18 | `payments.test.ts`, `payment.spec.ts` | PASS | PASS `ab63b62` |
| FR-16 | Pickup time slots | F-09 | AC-F09-01..17 | TEST-F09-01..14 (API); -15..17 (E2E) | `pickup-slots.test.ts`, `pickup-slots.spec.ts` | PASS | PASS `ab63b62` |
| FR-17 | Sales summary | F-10 | AC-10.1..10.9 | TEST-10.1..10.8 (API); -10.9 (E2E) | `sales.test.ts`, `sales.spec.ts` | PASS | PASS `ab63b62` |
| FR-18 | Order search / filter | F-11 | AC-F11-01..17 | TEST-F11-01..15 (API); -16, -17 (E2E) | `order-filter.test.ts`, `order-search.test.ts`, `order-filter.spec.ts`, `order-search.spec.ts` | PASS | PASS `ab63b62` |
| NFR-01 | bcrypt passwords, httpOnly session cookie, 8 h expiry | F-01 | AC-F01-01, -08, -09, -11; setup AC-1.2 | TEST-F01-01, -08, -09 (API), -11 (unit); seed.test.ts AC-1.2 (bcrypt hash) | `auth.test.ts` | PASS | PASS `ab63b62` |
| NFR-02 | Role and prices only from server; no stack traces | F-01, F-03 | AC-F01-04, -06; AC-F03-05, -08; setup AC-1.5 | TEST-F01-04, -06; TEST-F03-10, -14 (API); app.test.ts "no stack trace" | `auth.test.ts`, `orders.test.ts` | PASS | PASS `ab63b62` |
| NFR-03 | One error format, codes 400/401/403/404/409 | F-01..F-04 | setup AC-1.4, AC-1.5; every error AC | app.test.ts (AC-1.5); every API test asserts `error.code` | `app.test.ts` and the `error.code` assertion in every API test file | PASS (TEST-10.6, TEST-12.2 cover the new error paths) | PASS `ab63b62` |
| NFR-04 | One transaction per order; safe concurrent accept | F-03, F-04 | AC-F03-04, AC-F04-07 | TEST-F03-03..10 (0 orders and 0 lines after rejection); TEST-F04-07 (20 parallel accepts) | `orders.test.ts`, `operator.test.ts` | PASS | PASS `ab63b62` |
| NFR-05 | Automated unit, API and end-to-end tests; tests first | F-01..F-04 | all Sprint 1 AC | All tests above; red/green output in `docs/sprint_1/evidence/tdd/` (F-01..F-04) | all test files; RED/GREEN output in `docs/sprint_1/evidence/tdd/` and `docs/sprint_2/evidence/tdd/` | PASS: 174/174 AC have a passing test | PASS `ab63b62` |
| NFR-06 | Loading, empty and error states; phone and desktop | F-01..F-04 | AC-F01-13, AC-F02-07, AC-F03-10, -11, -13, AC-F04-11 | E2E on phone 375 px and desktop 1280 px (22 runs; TEST-F03-24 phone tab order); screenshots in `docs/sprint_1/evidence/screenshots/` | `orders.spec.ts` | PASS for every screen, phone 375 px and desktop 1280 px | PASS `ab63b62` |
| NFR-07 | One container, settings from env, no secrets in Git | all | — | Manual: `server/.env.example` placeholders only; `git grep` for the seed password: no match (6 Nov 2026). Container in Lab 5 | `server/.env.example`, `git grep` | PASS, manual (`git grep` for the seed password: no match) | PASS, manual `ab63b62`: `git grep` for the seed password: 0 files (10 Dec); live `/api/ready` ready, db connected on `food-order-00020-8ss` |
| NFR-08 | Login rate limit | F-12 | AC-12.1..12.9 | TEST-12.1..12.7, -12.9 (API); -12.8 (E2E) | `login-rate-limit.test.ts`, `login-rate-limit.spec.ts` | PASS | PASS `ab63b62` |
| NFR-09 | Accessibility | F-12 | no critical/serious axe issues on every screen; keyboard use | TEST-A11Y-01..03 (axe, 8 screens); -04, -05 (dialog keyboard); -06 (cart focus, phone); -07, -08 (login errors) | `e2e/a11y.spec.ts` | INCOMPLETE: axe PASS (TEST-A11Y-01..03), keyboard PASS for dialogs, cart, login (TEST-A11Y-04..08); no full keyboard-only walk, no screen-reader pass | INCOMPLETE `ab63b62`: TEST-A11Y-01..08 pass (axe 0 critical/serious on 8 screens; keyboard checks for dialogs, cart, login). Not done: full keyboard-only walk, screen-reader pass |

Count: 27 business rules, 18 functional and 9 non-functional requirements. 52 of 54 PASS by automated tests on `a6c9645`; NFR-07 is a manual PASS; NFR-09 is INCOMPLETE (see C3).

## C2. Acceptance criteria of the features finished last (F-09 to F-12)

These 52 AC were the open ones at the Deliverable 2 checkpoint (`d10fac1`, 27 Nov: 20 of them had no test). All of them now have a test that exists on `final`. The full per-AC table for F-01..F-08 is in `docs/traceability.md` section 5.

| Feature | AC | Test | Level | File | Checkpoint (`d10fac1`, 27 Nov) | Latest result (`a6c9645`) | Final result (`v1.0.0`) |
|---|---|---|---|---|---|---|---|
| F-09 | AC-F09-01 | TEST-F09-01 | API | `server/tests/pickup-slots.test.ts` | PASS | PASS | PASS `ab63b62` |
| F-09 | AC-F09-02 | TEST-F09-02 | API | `server/tests/pickup-slots.test.ts` | PASS | PASS | PASS `ab63b62` |
| F-09 | AC-F09-03 | TEST-F09-03 | API | `server/tests/pickup-slots.test.ts` | PASS | PASS | PASS `ab63b62` |
| F-09 | AC-F09-04 | TEST-F09-04 | API | `server/tests/pickup-slots.test.ts` | PASS | PASS | PASS `ab63b62` |
| F-09 | AC-F09-05 | TEST-F09-05 | API | `server/tests/pickup-slots.test.ts` | PASS | PASS | PASS `ab63b62` |
| F-09 | AC-F09-06 | TEST-F09-06 | API | `server/tests/pickup-slots.test.ts` | PASS | PASS | PASS `ab63b62` |
| F-09 | AC-F09-07 | TEST-F09-07 | API | `server/tests/pickup-slots.test.ts` | PASS | PASS | PASS `ab63b62` |
| F-09 | AC-F09-08 | TEST-F09-08 | API | `server/tests/pickup-slots.test.ts` | PASS | PASS | PASS `ab63b62` |
| F-09 | AC-F09-09 | TEST-F09-09 | API | `server/tests/pickup-slots.test.ts` | PASS | PASS | PASS `ab63b62` |
| F-09 | AC-F09-10 | TEST-F09-10 | API | `server/tests/pickup-slots.test.ts` | PASS | PASS | PASS `ab63b62` |
| F-09 | AC-F09-11 | TEST-F09-11 | API | `server/tests/pickup-slots.test.ts` | PASS | PASS | PASS `ab63b62` |
| F-09 | AC-F09-12 | TEST-F09-12 | API | `server/tests/pickup-slots.test.ts` | PASS | PASS | PASS `ab63b62` |
| F-09 | AC-F09-13 | TEST-F09-13 | API | `server/tests/pickup-slots.test.ts` | PASS | PASS | PASS `ab63b62` |
| F-09 | AC-F09-14 | TEST-F09-14 | API | `server/tests/pickup-slots.test.ts` | PASS | PASS | PASS `ab63b62` |
| F-09 | AC-F09-15 | TEST-F09-15 | E2E | `e2e/pickup-slots.spec.ts` | no test yet | PASS | PASS `ab63b62` |
| F-09 | AC-F09-16 | TEST-F09-16 | E2E | `e2e/pickup-slots.spec.ts` | no test yet | PASS | PASS `ab63b62` |
| F-09 | AC-F09-17 | TEST-F09-17 | E2E | `e2e/pickup-slots.spec.ts` | no test yet | PASS | PASS `ab63b62` |
| F-10 | AC-10.1 | TEST-10.1 | API | `server/tests/sales.test.ts` | no test yet | PASS | PASS `ab63b62` |
| F-10 | AC-10.2 | TEST-10.2 | API | `server/tests/sales.test.ts` | no test yet | PASS | PASS `ab63b62` |
| F-10 | AC-10.3 | TEST-10.3 | API | `server/tests/sales.test.ts` | no test yet | PASS | PASS `ab63b62` |
| F-10 | AC-10.4 | TEST-10.4 | API | `server/tests/sales.test.ts` | no test yet | PASS | PASS `ab63b62` |
| F-10 | AC-10.5 | TEST-10.5 | API | `server/tests/sales.test.ts` | no test yet | PASS | PASS `ab63b62` |
| F-10 | AC-10.6 | TEST-10.6 | API | `server/tests/sales.test.ts` | no test yet | PASS | PASS `ab63b62` |
| F-10 | AC-10.7 | TEST-10.7 | API | `server/tests/sales.test.ts` | no test yet | PASS | PASS `ab63b62` |
| F-10 | AC-10.8 | TEST-10.8 | API | `server/tests/sales.test.ts` | no test yet | PASS | PASS `ab63b62` |
| F-10 | AC-10.9 | TEST-10.9 | E2E | `e2e/sales.spec.ts` | no test yet | PASS | PASS `ab63b62` |
| F-11 | AC-F11-01 | TEST-F11-01 | API | `server/tests/order-filter.test.ts` | PASS | PASS | PASS `ab63b62` |
| F-11 | AC-F11-02 | TEST-F11-02 | API | `server/tests/order-filter.test.ts` | PASS | PASS | PASS `ab63b62` |
| F-11 | AC-F11-03 | TEST-F11-03 | API | `server/tests/order-filter.test.ts` | PASS | PASS | PASS `ab63b62` |
| F-11 | AC-F11-04 | TEST-F11-04 | API | `server/tests/order-filter.test.ts` | PASS | PASS | PASS `ab63b62` |
| F-11 | AC-F11-05 | TEST-F11-05 | API | `server/tests/order-filter.test.ts` | PASS | PASS | PASS `ab63b62` |
| F-11 | AC-F11-06 | TEST-F11-06 | API | `server/tests/order-filter.test.ts` | PASS | PASS | PASS `ab63b62` |
| F-11 | AC-F11-07 | TEST-F11-07 | API | `server/tests/order-search.test.ts` | PASS | PASS | PASS `ab63b62` |
| F-11 | AC-F11-08 | TEST-F11-08 | API | `server/tests/order-search.test.ts` | PASS | PASS | PASS `ab63b62` |
| F-11 | AC-F11-09 | TEST-F11-09 | API | `server/tests/order-search.test.ts` | PASS | PASS | PASS `ab63b62` |
| F-11 | AC-F11-10 | TEST-F11-10 | API | `server/tests/order-search.test.ts` | PASS | PASS | PASS `ab63b62` |
| F-11 | AC-F11-11 | TEST-F11-11 | API | `server/tests/order-search.test.ts` | PASS | PASS | PASS `ab63b62` |
| F-11 | AC-F11-12 | TEST-F11-12 | API | `server/tests/order-search.test.ts` | PASS | PASS | PASS `ab63b62` |
| F-11 | AC-F11-13 | TEST-F11-13 | API | `server/tests/order-search.test.ts` | PASS | PASS | PASS `ab63b62` |
| F-11 | AC-F11-14 | TEST-F11-14 | API | `server/tests/order-search.test.ts` | PASS | PASS | PASS `ab63b62` |
| F-11 | AC-F11-15 | TEST-F11-15 | API | `server/tests/order-search.test.ts` | PASS | PASS | PASS `ab63b62` |
| F-11 | AC-F11-16 | TEST-F11-16 | E2E | `e2e/order-filter.spec.ts` | PASS | PASS | PASS `ab63b62` |
| F-11 | AC-F11-17 | TEST-F11-17 | E2E | `e2e/order-search.spec.ts` | PASS | PASS | PASS `ab63b62` |
| F-12 | AC-12.1 | TEST-12.1 | API | `server/tests/login-rate-limit.test.ts` | no test yet | PASS | PASS `ab63b62` |
| F-12 | AC-12.2 | TEST-12.2 | API | `server/tests/login-rate-limit.test.ts` | no test yet | PASS | PASS `ab63b62` |
| F-12 | AC-12.3 | TEST-12.3 | API | `server/tests/login-rate-limit.test.ts` | no test yet | PASS | PASS `ab63b62` |
| F-12 | AC-12.4 | TEST-12.4 | API | `server/tests/login-rate-limit.test.ts` | no test yet | PASS | PASS `ab63b62` |
| F-12 | AC-12.5 | TEST-12.5 | API | `server/tests/login-rate-limit.test.ts` | no test yet | PASS | PASS `ab63b62` |
| F-12 | AC-12.6 | TEST-12.6 | API | `server/tests/login-rate-limit.test.ts` | no test yet | PASS | PASS `ab63b62` |
| F-12 | AC-12.7 | TEST-12.7 | API | `server/tests/login-rate-limit.test.ts` | no test yet | PASS | PASS `ab63b62` |
| F-12 | AC-12.8 | TEST-12.8 | E2E | `e2e/login-rate-limit.spec.ts` | no test yet | PASS | PASS `ab63b62` |
| F-12 | AC-12.9 | TEST-12.9 | API | `server/tests/login-rate-limit.test.ts` | AC did not exist (added in contract v1.1, PR #223) | PASS | PASS `ab63b62` |

Counts: 52 AC in F-09..F-12 (AC-12.9 is new since the checkpoint). At the checkpoint 31 had a passing test; on `a6c9645` all 52 pass. Built in: F-09 E2E PR #226, F-10 PR #221, F-12 PR #223 (all released in `v0.4.0-sprint3`); F-09 server and F-11 were already released in `v0.2.0-sprint2`.

## C3. NFR checks against the SRS targets

The targets are copied from `docs/srs.md` section 6. The handout says not to invent performance numbers the SRS never asked for, so there are none here. "Measurement" is a test ID, a command output or an observed value.

Release commit: `ab63b62` (tag `v1.0.0`) · Deployed revision: `food-order-00020-8ss` · Run by: vieng, 10 Dec 2026 23:23, clean `npm ci` (`docs/final-delivery/evidence/final-run-v1.0.0.txt`)

| NFR | Measurable target (SRS) | Method and command | Measurement (latest, `a6c9645` unless said) | Final result (`v1.0.0`) |
|---|---|---|---|---|
| NFR-01 credentials and sessions | bcrypt hash (cost ≥ 10); random session id in an httpOnly, SameSite=Lax cookie (Secure in production); 8 h expiry; logout deletes it | `cd server; npx vitest run tests/auth.test.ts tests/seed.test.ts` | TEST-F01-01, -08, -09, -11 and `seed.test.ts` (bcrypt) pass | PASS `ab63b62` |
| NFR-02 server is the authority | 0 endpoints take user id, role, price or total from the request; other customer's order → 404; no stack traces | `npx vitest run tests/orders.test.ts tests/auth.test.ts tests/app.test.ts` and the access tests in C4 | TEST-F01-04, -06; TEST-F03-10, -14; `app.test.ts` "no stack trace"; all C4 tests pass | PASS `ab63b62` |
| NFR-03 one error format | 100% of API errors use `{ error: { code, message, details } }` | every API test asserts `error.code` | pass; new paths: TEST-10.6 (400), TEST-12.2 (429 `RATE_LIMITED`) | PASS `ab63b62` |
| NFR-04 data integrity | rejected order leaves 0 rows; 20 parallel accepts → exactly 1 success | TEST-F03-03..10, TEST-F04-07; also TEST-F09-10 (slot capacity), TEST-12.9 (20 parallel logins) | all pass; TEST-12.9: five 401, fifteen 429, five rows | PASS `ab63b62` |
| NFR-05 automated tests, tests first | every AC has ≥ 1 automated test; all pass on the release commit; failing run saved before the code | full run; RED/GREEN files in `docs/sprint_1/evidence/tdd/`, `docs/sprint_2/evidence/tdd/` (incl. `F-10-*`, `F-12-*`, `F-12-parallel-red.txt`, `NFR-09-*`, `F-09-ui-*`) | 174/174 AC with a passing test | PASS `ab63b62`: 174/174 AC with a passing test; server 201, client 9, Playwright 96 passed, 0 failed |
| NFR-06 usable states, phone and desktop | loading, empty and error states; 375 px and 1280 px without sideways scrolling | `npx playwright test` (projects `phone` and `desktop`) | 96 passed, 8 skipped (single-viewport tests), 0 failed on `0ec0cf7` | PASS `ab63b62`: 96 passed, 8 skipped (single-viewport), 0 failed |
| NFR-07 deployable and configurable | settings from env; 0 secrets in Git; one container serves the built React app | `git grep` for the seed password; `docker build`; live `/api/health` | `git grep`: no match; live S1 on `17211cf`: `/api/health` ok, `/api/ready` db connected | PASS, manual `ab63b62`: `git grep` for the seed password: 0 files (10 Dec); live `/api/ready` ready, db connected on `food-order-00020-8ss` |
| NFR-08 login rate limit | after 5 failed logins for one email within 15 min, further attempts get 429 for 15 min | TEST-12.1..12.9; live check | tests pass; live S3 on `17211cf`: tries 1–5 → 401, 6–7 → 429 with `Retry-After: 900`; S4: 20 parallel → 5 × 401, 15 × 429 | PASS `ab63b62`: TEST-12.1..12.9 pass; live on `food-order-00020-8ss`: tries 1–5 → 401, 6–7 → 429, `Retry-After: 900` |
| NFR-09 accessibility | no critical or serious axe issue on any screen; works by keyboard only | `e2e/a11y.spec.ts` TEST-A11Y-01..08 | axe: 0 critical/serious on 8 screens; keyboard: dialogs, cart focus, login errors pass. Not covered: full keyboard-only walk, screen-reader pass → INCOMPLETE | INCOMPLETE `ab63b62`: TEST-A11Y-01..08 pass (axe 0 critical/serious on 8 screens; keyboard checks for dialogs, cart, login). Not done: full keyboard-only walk, screen-reader pass |

Pass rule for each NFR: the whole target holds. A partial pass is INCOMPLETE with the part that fails (NFR-09 today).

## C4. Access checks for endpoints added after Sprint 1

Anonymous must get 401, the wrong role 403, and another customer's record 404. Each cell names the test that checks it.

| Endpoint | Anonymous 401 | Wrong role 403 | Other customer 404 | Latest result (`a6c9645`) | Final result (`v1.0.0`) |
|---|---|---|---|---|---|
| `GET/POST/PATCH /api/operator/menu` (F-05) | TEST-5.13 | TEST-5.13 (customer) | n/a (missing item 404: TEST-5.12) | PASS | PASS `ab63b62` |
| `POST /api/orders/:id/cancel` (F-06) | TEST-F06-06 | TEST-F06-06 (operator) | TEST-F06-04 | PASS | PASS `ab63b62` |
| `POST /api/operator/orders/:id/reject` (F-06) | TEST-F06-14 | TEST-F06-14 (customer) | n/a (reason hidden from others: TEST-F06-15) | PASS | PASS `ab63b62` |
| `POST /api/operator/orders/:id/advance` (F-07) | TEST-F07-11 | TEST-F07-11 (customer) | n/a | PASS | PASS `ab63b62` |
| `POST /api/orders/:id/pay` (F-08) | TEST-8.9 | TEST-8.9 (operator) | TEST-8.7 | PASS | PASS `ab63b62` |
| `GET /api/slots` (F-09) | TEST-F09-13 | TEST-F09-13 (operator) | n/a | PASS | PASS `ab63b62` |
| `GET /api/orders?status=` (F-11) | TEST-F03-15 | TEST-F03-16 (operator) | TEST-F11-04 (never listed) | PASS | PASS `ab63b62` |
| `GET /api/operator/orders?q=` (F-11) | TEST-F11-15 | TEST-F11-15 (customer) | n/a | PASS | PASS `ab63b62` |
| `GET /api/operator/sales` (F-10) | TEST-10.8; live S2 401 | TEST-10.8 (customer) | n/a | PASS | PASS `ab63b62` |
| `POST /api/auth/login` 429 (F-12) | n/a | n/a | n/a (unknown email also counted, so 429 does not reveal an account: TEST-12.6) | PASS | PASS `ab63b62` |

## C5. Final run on `v1.0.0` (checklist, done 10 Dec 2026)

1. Done: vieng tagged `v1.0.0` on `main` `ab63b62` (release PR #261) after Deploy demo run `48589835132`; revision `food-order-00020-8ss`.
2. Done: build OK; server 201 passed; client 9 passed; Playwright 96 passed, 8 skipped, 0 failed (`docs/final-delivery/evidence/final-run-v1.0.0.txt`).
3. Done: every final cell in C1 to C4 is PASS or INCOMPLETE with the commit `ab63b62`. No FAIL and no SKIPPED requirement.
4. The one INCOMPLETE (NFR-09: no full keyboard-only walk, no screen-reader pass) belongs in the Part D D.5 debt list (asked on the head chat to add it there). Any FAIL, SKIPPED or INCOMPLETE goes into the defect and debt register (Part D) with severity and next action. Do not delete a requirement and do not weaken a test.

## Note on `docs/traceability.md` v4

One file name there is wrong: section 4 lists TEST-F06-16 under `transitions.test.ts`, but `git grep` finds it in `server/tests/cancel-reject.test.ts`. This part uses the real file. The result does not change.
