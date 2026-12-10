# Final Delivery — handoff for the independent re-test (EN-009_P3)

## Who
- Owning team: **Est**, section 131 — vieng (`vienggd`) and ninja (`NinjoMUDA`).
- Independent testers: **EN-009_P3** — Kirakit Kingkaew and Nattakit Prasertsak (our Lab 6 UAT partners).

## What to test
- **Version:** tag **`v1.0.0`** on `main`, commit `________` (filled in when the release is deployed). Write this commit in every result row.
- **Live URL:** https://food-order-d4jdyxqbca-as.a.run.app — Cloud Run revision `________`.
- **Scope:** the complete product F-01..F-12 and the Lab 7 change C-1: login, menu, orders, operator queue, menu management, cancel / reject, preparing → ready → picked up, simulated payment and refunds, pickup slots, search / filter, sales summary, login lock.
- **Contracts** (to judge expected results): public repo `vienggd/Food-order` — `docs/srs.md` (requirements and rules), `docs/features.md`, feature contracts under `docs/sprint_1`, `docs/sprint_2`, `docs/sprint_3`.
- **Cases:** [`uat-retest-cases.md`](uat-retest-cases.md), RT-00..RT-10. About 40 minutes.

## Accounts (labels only)
| Label | Email | Role |
|---|---|---|
| CUSTOMER-A | alice@cafe.test | customer |
| CUSTOMER-B | bob@cafe.test | customer |
| OPERATOR | staff@cafe.test | café staff |

All three share one password. **vieng sends it privately.** It must not appear in this file, an Issue, the sheet or a screenshot. Do not use `smoke@cafe.test`. For RT-09 use a made-up email, never a real account.

## Setup before you start
1. Use a current Chrome or Edge. The first load can take a few seconds (cloud cold start).
2. Open `/api/ready` on the live URL; it should say ready. If not, tell us before testing.
3. One private window per account so sessions do not mix.
4. Test between 09:00 and 15:30 Bangkok time (RT-05 needs open pickup slots).
5. The live app is shared and your orders stay. That is fine; write down the order numbers.

## Reset
There is no reset button. No case edits the menu. If the menu looks different from the seed (prices changed, Croissant not sold out), write the values you see and continue; expected totals follow the prices you see.

## What to record
Per case: tester name, date/time, version commit, inputs and order numbers, **actual** result, PASS / FAIL / BLOCKED. Take the screenshots listed under the result sheet. At the end fill in and sign the acceptance decision.

## How to report a problem
1. Write a row in the result sheet: case ID, step, expected, actual, severity by user impact (critical / major / minor), screenshot name.
2. Open an Issue on `vienggd/Food-order` (we add the label `final-uat`), or send us the row and we open it and send you the number.
3. Never put passwords or tokens in the sheet, an Issue or a screenshot.
4. We answer every finding (defect / not a defect / enhancement, with a reason from our contract). Fixed defects get a re-test by you on the fixed version.
