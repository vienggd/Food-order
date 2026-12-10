# Final Delivery Part E — Demonstration video

Campus Café Pre-order — Team **Est** (`vienggd/Food-order`), Section **131**. Rubric: `project_final_delivery_v1.pdf` §3.5 (10 pts, **maximum 4 minutes**).

## E.1 Video details

| Field | Value |
|---|---|
| Title | `CPE334 Sec131 Est — Campus Café Pre-order — Final demo v1.0.0` |
| YouTube link (Unlisted, anyone with the link can view) | **PENDING** — added after upload |
| Length | **PENDING** (target 3:45, never over 4:00) |
| Assessed release | tag `v1.0.0`, commit `________`, Cloud Run revision `________` |
| Presenters | vieng (Garunyapas Danpitakkul, 67070503404) and ninja (Dechayut Panyawutvorakul, 67070503414), **sitting together** in one room, one screen recording + one camera. Not a video call. |
| Shown | the live app https://food-order-d4jdyxqbca-as.a.run.app running `v1.0.0`; no slides except the 5-second title |

## E.2 Script (target 3:45)

Before recording: three browser windows ready (Alice, Bob, Staff), all logged out; a fourth private window for the API checks. Note today's sales total first.

| Time | Who talks | On screen | What we say (short) |
|---|---|---|---|
| 0:00–0:20 | vieng, then ninja | Title card (5 s) → both faces → GitHub release page `v1.0.0` → live URL `/api/ready` | "We are Est, section 131: vieng and ninja. Campus Café Pre-order: students order ahead and pay, café staff prepare and hand over. This is the live app on Google Cloud, version v1.0.0, commit ____." |
| 0:20–1:05 | ninja | Alice: menu (Croissant **Sold out**) → Latte ×2, Americano ×1 → pickup slot (show "— Closed" slots) → **Place order** → "Order #N placed!", ฿185.00, Unpaid | "Customer journey from Sprint 1 and 3. Sold-out items cannot be added. Slots closing in less than 15 minutes are closed. The server calculates the total from database prices." |
| 1:05–1:45 | vieng | Staff: queue → search `#N` → **Accept** → **Start preparing** → **Mark ready** → **Mark picked up** is disabled: "Waiting for payment. The customer pays in the app." | "Staff side, Sprint 2. One step at a time. **Business rule BR-15:** an unpaid order cannot be picked up — the button is blocked, and the server also refuses it with 409." |
| 1:45–2:10 | ninja | Alice: order #N → **Pay ฿185.00 (simulated)** → Paid. Staff: **Mark picked up** → PICKED_UP. Alice reloads → "Picked up. Enjoy!" | "Simulated payment — no real money. Now the café can hand it over." |
| 2:10–2:35 | vieng | Staff: **Sales** → today's total went up by ฿185.00, top 3 items | "Sprint 3 sales summary. Only orders that are paid **and** picked up count, in Bangkok days." |
| 2:35–3:05 | ninja | **Rejected cases:** (1) Alice adds 15 items → "Limit reached: an order can have at most 15 items in total." (2) Alice window opens `/api/operator/sales` → `FORBIDDEN` 403. (3) Bob opens Alice's order → "Order not found." (4) made-up email, 6th wrong login → "Too many failed logins. Try again in 15 minutes." | "Lab 7 change C-1: 15 items per order. Access is checked on the server: wrong role 403, someone else's order 404. Sprint 3 login lock: 429 after 5 failures." |
| 3:05–3:25 | vieng | Alice logs out, logs in again → My orders → #N still PICKED_UP, Paid, ฿185.00 | "Saved data: after logging out and in, the order comes back from Cloud SQL. We also checked it survives a redeploy (report Part D)." |
| 3:25–3:45 | ninja, then vieng | Both faces; GitHub Actions run for `v1.0.0` green | "All 12 features are done and released. The final tests pass on v1.0.0 and team EN-009_P3 re-tested it independently. Known limits: payment is simulated, and the rate limit is per email. Thank you." |

## E.3 Timestamp index (for the PDF; filled after upload)

| Time | Segment | Feature / rule IDs |
|---|---|---|
| 0:00 | Introduction, team, version `v1.0.0` | — |
| 0:20 | Customer: menu, pickup slot, place order | F-02, F-03, F-09; BR-03, BR-04, BR-23 |
| 1:05 | Staff: accept → prepare → ready; pickup blocked while unpaid | F-04, F-07; BR-13, **BR-15** |
| 1:45 | Simulated payment, picked up | F-08; BR-14 |
| 2:10 | Sales summary | F-10; BR-17, BR-18, BR-19 |
| 2:35 | Rejected cases: 15-item limit, 403, 404, 429 | C-1 (BR-01), FR-04, NFR-02, NFR-08 |
| 3:05 | Persisted order after log out / log in | NFR-04, FR-07, FR-08 |
| 3:25 | Closing, completion, limitations | — |

*(Exact times are corrected after recording.)*

## E.4 Recording checklist (12 Dec, together)

1. Live app serves `v1.0.0` (`/api/ready` OK). No password visible on screen at any time: type passwords with the screen hidden, or log in before recording a segment.
2. Both students in frame at the start and the end; both speak in the demo.
3. Do a 10-second test for sound. Record; check the length is **under 4:00**.
4. Upload to YouTube as **Unlisted**; open the link in a private window that is not logged in to check that anyone with the link can watch.
5. Put the link, length and real timestamps into E.1 and E.3, then rebuild the PDF.
