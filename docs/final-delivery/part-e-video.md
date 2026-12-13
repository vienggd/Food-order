# Final Delivery Part E — Demonstration video

Campus Café Pre-order — Team **Est** (`vienggd/Food-order`), Section **131**. Rubric: `project_final_delivery_v1.pdf` §3.5 (10 pts, **maximum 4 minutes**).

## E.1 Video details

| Field | Value |
|---|---|
| Title | `CPE334 Sec131 Est — Campus Café Pre-order — Final demo v1.0.0` |
| YouTube link (Unlisted, anyone with the link can view) | **https://youtu.be/pUEHxnoEn3k** |
| Length | **3:47** (under the 4:00 limit) |
| Assessed release | tag `v1.0.0`, commit `ab63b62`, Cloud Run revision `food-order-00020-8ss` (recorded 11 Dec); the same commit was redeployed on 13 Dec as `food-order-00021-9xr` (Part D, UAT-PERSIST) |
| Presenters | vieng (Garunyapas Danpitakkul, 67070503404) and ninja (Dechayut Panyawutvorakul, 67070503414), **sitting together** at one laptop, one screen recording with both faces in a camera box. Not a video call. |
| What runs | The video opens the **deployed** app (`/api/ready` on https://food-order-d4jdyxqbca-as.a.run.app: ready, database connected) and the `v1.0.0` tag. Pickup slots close in the evening (BR-23, 08:00–16:45 Bangkok), so the walkthrough itself runs the **same `v1.0.0` commit** locally with the clock set to 10:00, and says so on screen. The same journeys on the deployed app are shown in Part A (live screenshots, 13 Dec) and were re-tested there by EN-009_P3 (Part D, D.3). |

## E.2 What the video shows

| Time | Who | On screen | Feature / rule IDs |
|---|---|---|---|
| 0:00 | — | Title card | — |
| 0:02 | vieng, ninja | Both faces; team, product; `git describe --tags` → `v1.0.0`; live `/api/ready` → ready, connected; why the walkthrough uses the 10:00 clock | NFR-07 |
| 0:43 | ninja | Alice logs in; Croissant **Sold out** (no **+**); Latte ×2 + Americano ×1 = ฿185.00; pickup list shows "— Closed" times, picks 10:30; **Place order** → "Order #1 placed!", ฿185.00, Unpaid | F-01, F-02, F-03, F-09; BR-03, BR-04, BR-23 |
| 1:14 | vieng | Staff logs in; queue; search `1`; **Accept order** → **Start preparing** → **Mark ready**; **Mark picked up** greyed: "Waiting for payment. The customer pays in the app." | F-04, F-07, F-11; BR-13, **BR-15** (business rule) |
| 1:38 | ninja, vieng | Alice **Pay ฿185.00 (simulated)** → Paid; staff **Mark picked up**; Alice reloads → "Picked up. Enjoy!" | F-08; BR-14, BR-15 |
| 1:57 | vieng | Staff **Sales**: 1 order, ฿185.00, top items Latte ×2, Americano ×1 | F-10; BR-17..BR-19 |
| 2:14 | ninja | **Rejected cases:** 10 per item, then "Limit reached: an order can have at most 15 items in total." (Lab 7 C-1); Alice opens `/api/operator/sales` → `FORBIDDEN` (403); Bob opens Alice's order → "Order not found." (404); 6th wrong login → "Too many failed logins. Try again in 15 minutes." (429) | C-1 (BR-01), FR-04, NFR-02, F-12 / NFR-08 |
| 3:09 | vieng | Alice logs out and in again → My orders → #1 still PICKED_UP, Paid, ฿185.00; Part D shows the same after a redeploy | NFR-04, FR-07, FR-08 |
| 3:23 | ninja, vieng | Green GitHub Actions run for `v1.0.0`; all 12 features released; EN-009_P3 re-test; known limits (simulated payment, per-email login limit); thank you | — |

No password is visible at any time (only masked dots). No slides except the title card.

## E.3 Timestamp index (paste into the YouTube description)

```
0:00 Title
0:02 Introduction and final version
0:43 Customer: menu, pickup time, place order
1:14 Staff: accept → prepare → ready
1:38 Simulated payment and pickup
1:57 Sales summary
2:14 Rejected cases
3:09 Saved data after log out and log in
3:23 Closing
```

## E.4 Checks done

1. Length 3:47, under 4:00. Both students in frame at the start and the end; both speak.
2. No password, `.env` or token on screen; passwords show only as dots.
3. Uploaded as **Unlisted**; the link was opened in a private window that is not logged in to YouTube, and it plays.
