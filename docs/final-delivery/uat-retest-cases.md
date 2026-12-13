# Final Delivery — independent UAT re-test cases (Campus Café Pre-order)

Team **Est**, section 131 (vieng, ninja). Independent testers: **EN-009_P3** (the Lab 6 partner team).
Tested version: **`v1.0.0`** on `main` (commit and Cloud Run revision are in [`uat-handoff.md`](uat-handoff.md)).
Why this re-test: the final delivery rubric (§3.4) asks us to reuse the Lab 6 UAT cases and re-test the journeys that changed after Lab 6, run by someone who did not build the app. These cases cover the Lab 6 journeys again plus everything added in Sprint 2, Sprint 3 and Lab 7.

## How to read this
- **Accounts** (labels only; the password comes privately): `CUSTOMER-A` = alice@cafe.test, `CUSTOMER-B` = bob@cafe.test, `OPERATOR` = staff@cafe.test. Do not use `smoke@cafe.test`.
- **Seed menu** (baht): Latte 65.00, Americano 55.00, Thai Milk Tea 50.00, Croissant 45.00 (**sold out**), Ham & Cheese Sandwich 75.00, Basil Chicken Rice 80.00. If a price on the live menu is different, write the price you see; the expected totals then change to match.
- Use **three private windows**, one per account, so the sessions do not mix.
- Run the cases **in order** RT-00 → RT-10. Order numbers (`#N`) are different on every run: write down each number you see.
- Run between **09:00 and 15:30 Bangkok time** (pickup slots close at the end of the day).
- Record for every case: tester, date/time, actual result, PASS / FAIL / BLOCKED. Expected texts are copied from the app; compare them exactly.
- Totals: the app shows baht with 2 decimals, for example **฿185.00**.

| ID | Category | Purpose | Role(s) | Links |
|---|---|---|---|---|
| RT-00 | Setup | Version check and sales total before testing | OPERATOR | NFR-07; F-10 |
| RT-01 | Normal, cross-feature | Order → accept → prepare → ready → pay → picked up | CUSTOMER-A, OPERATOR | FR-06, FR-10, FR-14, FR-15; BR-13, BR-15 |
| RT-02 | Rule / state | Pay, then cancel → automatic refund; cancel not possible after accept | CUSTOMER-A | FR-12, FR-15; BR-11, BR-14, BR-16 |
| RT-03 | Rule / state | Operator rejects a paid order with a reason → refund | CUSTOMER-B, OPERATOR | FR-13; BR-12, BR-16 |
| RT-04 | Rule boundary | 10 per item, 15 items per order (Lab 7 change C-1), sold-out item | CUSTOMER-A | BR-01 (C-1), BR-03 |
| RT-05 | Normal / boundary | Pickup slot instead of ASAP; closed slots cannot be chosen | CUSTOMER-B | FR-16; BR-22, BR-23 |
| RT-06 | Normal | Filter my orders; operator search | CUSTOMER-A, CUSTOMER-B, OPERATOR | FR-18; BR-25, BR-26, BR-27 |
| RT-07 | Calculation | Sales summary counts only paid + picked-up orders | OPERATOR | FR-17; BR-17, BR-18, BR-19 |
| RT-08 | Forbidden / ownership | Wrong role, another customer's order, no session (UI and API) | CUSTOMER-A, CUSTOMER-B, none | FR-04; NFR-02, NFR-03 |
| RT-09 | Rule boundary | Login lock after 5 failed logins for one email | none | NFR-08; BR-21 |
| RT-10 | Persistence | Orders and payment states survive log out / log in | CUSTOMER-A, CUSTOMER-B | NFR-04; FR-07, FR-08 |

---

## RT-00 — Version check and sales baseline (setup)
- **Purpose:** make sure you test the right version, and note the sales total before you change anything.
- **Role:** none, then OPERATOR.
1. Open `<live URL>/api/ready`.
2. In window 3 log in as OPERATOR. Open **Sales** (`/operator/sales`).
3. Write down today's row in **Sales per day** (orders and sales total). If there is no row for today, write `S0 = ฿0.00, 0 orders`.

**Expected:**
- Step 1: the page answers that the app is ready and the database is connected.
- Step 2: heading **Sales summary**, the note "Only orders that are picked up and paid count. Days are Bangkok days."
- Step 3: you have a number `S0` (today's total) and `C0` (today's order count). If the page says "No sales in this period.", then `S0 = ฿0.00`, `C0 = 0`.

## RT-01 — Full journey: order, prepare, pay, pick up (normal, cross-feature)
- **Purpose:** the main journey across all three sprints works end to end, and the café cannot hand over an unpaid order.
- **Role:** CUSTOMER-A (window 1), OPERATOR (window 3).
- **Inputs:** Latte ×2, Americano ×1, pickup **ASAP**.
1. Window 1: log in as CUSTOMER-A. Press **+** on Latte twice and on Americano once. Leave **Pickup time** on **ASAP**. Press **Place order →**. Write down `#N1`.
2. Window 3: open **Order queue**. Find `#N1` and press **Accept order**.
3. Window 3: open the **In progress** tab, find `#N1`, press **Start preparing**, then **Mark ready**.
4. Window 3: look at `#N1` in the **Ready** tab. Try **Mark picked up**.
5. Window 1: open **My orders** → `#N1` (reload).
6. Window 1: press **Pay ฿185.00 (simulated)**.
7. Window 3: reload, find `#N1`, press **Mark picked up**.
8. Window 1: reload `#N1`.

**Expected:**
- Step 1: "Order #N1 placed!", Latte ×2 at ฿65.00, Americano ×1 at ฿55.00, total **฿185.00**, status PLACED, payment **Unpaid**.
- Step 2: "Order #N1 accepted." and the order leaves **New orders**.
- Step 3: "Order #N1 is now Preparing.", then "Order #N1 is ready."; the status moves one step each time.
- Step 4: **Mark picked up** is disabled with the text "Waiting for payment. The customer pays in the app." The order stays READY. *(Rule BR-15: no pickup before payment.)*
- Step 5: status READY; the text "Your order is ready. Pay first, then pick it up at the counter."
- Step 6: "Paid ฿185.00 (simulated)."; payment badge **Paid**.
- Step 7: "Order #N1 picked up."; the order moves to PICKED_UP.
- Step 8: status PICKED_UP with "Picked up. Enjoy!"; payment still **Paid**; no **Cancel order** button and no pay button ("Nothing to pay." or the paid line).

## RT-02 — Pay, then cancel → refund (rule / state)
- **Purpose:** a customer can cancel only while the order is PLACED, and a paid order is refunded automatically.
- **Role:** CUSTOMER-A (window 1).
- **Inputs:** Americano ×1, ASAP.
1. Place an order for Americano ×1. Write down `#N2`. Total **฿55.00**.
2. On `#N2` press **Pay ฿55.00 (simulated)**.
3. Press **Cancel order** and confirm.
4. Reload `#N2`.
5. Open `#N1` from RT-01 (it is PICKED_UP).

**Expected:**
- Step 2: payment **Paid**.
- Step 3: "Order #N2 cancelled."
- Step 4: status CANCELLED with "You cancelled this order"; payment badge **Refunded** and the line "Refunded ฿55.00 at <time> (simulated), because the order was cancelled."
- Step 5: `#N1` has no **Cancel order** button (it is not PLACED any more). *(Rule BR-11.)*

## RT-03 — Operator rejects a paid order with a reason (rule / state)
- **Purpose:** reject needs a reason of 3–200 characters, the customer sees it, and a paid order is refunded.
- **Role:** CUSTOMER-B (window 2), OPERATOR (window 3).
- **Inputs:** Ham & Cheese Sandwich ×1, ASAP; reasons `ab`, then `Out of bread today`.
1. Window 2: log in as CUSTOMER-B. Order Ham & Cheese Sandwich ×1. Write down `#N3` (total **฿75.00**). Press **Pay ฿75.00 (simulated)**.
2. Window 3: open **Order queue**, find `#N3`, press **Reject order**, type `ab`, submit.
3. Change the reason to `Out of bread today` and submit.
4. Window 2: reload `#N3`.

**Expected:**
- Step 2: the error "Write at least 3 characters." and the order is still PLACED.
- Step 3: "Order #N3 rejected. The customer can see your reason." and the order leaves the queue.
- Step 4: status REJECTED, "The café rejected this order" with the reason "Out of bread today"; payment **Refunded** with "Refunded ฿75.00 at <time> (simulated), because the order was rejected."

## RT-04 — Quantity limits and sold-out item (rule boundary)
- **Purpose:** 10 per item (BR-01), at most **15 items in the whole order** (Lab 7 change C-1), sold-out items cannot be ordered (BR-03).
- **Role:** CUSTOMER-A (window 1). Start with an empty cart.
- **Inputs:** Thai Milk Tea ×10, then Latte ×5, then one more item.
1. Add Thai Milk Tea and raise it to 10 with **+**. Try to go to 11.
2. Add Latte and raise it to 5 (cart = 15 items).
3. Try to add one more of anything (**+** on Latte or on another item).
4. Place the order. Write down `#N4`.
5. Look at Croissant on the menu and try to add it.

**Expected:**
- Step 1: the stepper stops at **10** with "Max 10 per item."
- Step 3: nothing is added; the text "Limit reached: an order can have at most 15 items in total."
- Step 4: order placed; Thai Milk Tea ×10 at ฿50.00 and Latte ×5 at ฿65.00; total **฿825.00**; status PLACED.
- Step 5: Croissant is greyed with **Sold out** and cannot be added.

## RT-05 — Pickup slot (normal / boundary)
- **Purpose:** a customer can choose a pickup slot; slots that close in less than 15 minutes cannot be chosen.
- **Role:** CUSTOMER-B (window 2).
- **Inputs:** Thai Milk Tea ×1; the first open slot.
1. Add Thai Milk Tea ×1. Open the **Pickup time** list.
2. Look at the slots near the current time.
3. Choose the first slot that is not marked Closed or Full. Place the order. Write down `#N5` and the slot time.
4. Open `#N5`.

**Expected:**
- Step 2: slots are every 15 minutes today (08:00–16:45). Every slot that starts in less than 15 minutes from now shows "— Closed" and cannot be picked. *(Rules BR-22, BR-23.)*
- Step 3: order placed, total **฿50.00**.
- Step 4: the order shows the chosen pickup time (not ASAP).

## RT-06 — Filter my orders and operator search (normal)
- **Purpose:** customers filter their own orders by status; operators search by number or name; customers never see other people's orders.
- **Role:** CUSTOMER-A (window 1), CUSTOMER-B (window 2), OPERATOR (window 3).
1. Window 1: **My orders** → **Filter by status** = Cancelled.
2. Window 1: filter = Any status. Check that `#N3` and `#N5` (Bob's) are not in the list.
3. Window 3: in **Order number or customer name** type `#N4`.
4. Type `ali`.
5. Type `zzzz`.

**Expected:**
- Step 1: only `#N2` (and older cancelled orders of Alice, if any); no orders of Bob.
- Step 2: Alice's orders only. *(Rule BR-25.)*
- Step 3: exactly order `#N4`.
- Step 4: Alice's orders (name match ignores upper/lower case).
- Step 5: "No orders match your search." (an empty list, not an error).

## RT-07 — Sales summary (calculation)
- **Purpose:** only orders that are both picked up and paid count as sales.
- **Role:** OPERATOR (window 3).
1. Open **Sales** and look at today's row and **Top 3 items**.

**Expected:**
- Today's sales total is **S0 + ฿185.00** and the order count is **C0 + 1** (only `#N1` from this run counts).
- `#N2` (cancelled, refunded), `#N3` (rejected, refunded), `#N4` and `#N5` (not picked up) are **not** counted. *(Rule BR-17.)*
- Latte and Americano appear in **Top 3 items** if they are among the 3 items with the most quantity sold in the period.
- *(If other people placed live orders during your test, write that down; the difference may then be larger.)*

## RT-08 — Access checks: wrong role, someone else's order, no session (forbidden / ownership)
- **Purpose:** the server, not only the screen, blocks forbidden access.
- **Role:** CUSTOMER-A (window 1), CUSTOMER-B (window 2), a new private window with no login (window 4).
1. Window 1 (Alice): open `<live URL>/operator/sales`.
2. Window 1 (Alice): open `<live URL>/api/operator/sales`.
3. Window 2 (Bob): open `<live URL>/orders/N1` (Alice's order).
4. Window 2 (Bob): open `<live URL>/api/orders/N1`.
5. Window 4 (no login): open `<live URL>/api/orders`.

**Expected:**
- Step 1: "You don't have access to that page." No sales data.
- Step 2: JSON with `"code":"FORBIDDEN"` (HTTP 403). No sales data.
- Step 3: "Order not found." No order data of Alice.
- Step 4: JSON with `"code":"NOT_FOUND"` (HTTP 404).
- Step 5: JSON with `"code":"UNAUTHENTICATED"` (HTTP 401).

## RT-09 — Login lock after 5 failed logins (rule boundary)
- **Purpose:** after 5 wrong logins for one email in 15 minutes, that email is locked for 15 minutes; other emails still work.
- **Role:** none (window 4). Use a **made-up email** so you never lock the real test accounts: `uat-lock-<your initials>@cafe.test`.
1. Log in with that email and the password `wrong-pass` 5 times.
2. Try a 6th time.
3. In the same window log in as CUSTOMER-A with the real password.

**Expected:**
- Step 1: each time "Incorrect email or password."
- Step 2: "Too many failed logins. Try again in 15 minutes." and the button is locked.
- Step 3: Alice logs in normally (the count is per email, not per computer). *(Rule BR-21.)*

## RT-10 — Data stays after log out / log in (persistence)
- **Purpose:** saved orders and payment states are read back from the database.
- **Role:** CUSTOMER-A, CUSTOMER-B.
1. Log out in windows 1 and 2. Close the windows.
2. Open new private windows, log in as CUSTOMER-A and as CUSTOMER-B.
3. Open `#N1`, `#N2`, `#N4` (Alice) and `#N3`, `#N5` (Bob).

**Expected:**
- `#N1` PICKED_UP, Paid, ฿185.00 · `#N2` CANCELLED, Refunded, ฿55.00 · `#N4` PLACED, Unpaid, ฿825.00 · `#N3` REJECTED, Refunded, ฿75.00, reason shown · `#N5` PLACED, Unpaid, ฿50.00, pickup time shown.

---

## Result sheet

| ID | Tester | Date / time (UTC+7) | Version (`v1.0.0` commit) | Order numbers / inputs | Actual result | PASS / FAIL / BLOCKED | Screenshot |
|---|---|---|---|---|---|---|---|
| RT-00 | Kirakit Kingkaew (A) | 12 Dec 10:08 | `ab63b62` | S0 = ฿0.00, C0 = 0 | `/api/ready` 200, database connected | **PASS** | — |
| RT-01 | Kirakit Kingkaew (A) | 12 Dec 10:08 | `ab63b62` | #N1 = #24, ฿185.00 | pickup blocked while unpaid; paid → PICKED_UP, Paid after reload | **PASS** | step 4, step 8 |
| RT-02 | Kirakit Kingkaew (A) | 12 Dec 10:08 | `ab63b62` | #N2 = #25, ฿55.00 | CANCELLED and Refunded after reload | **PASS** | step 4 |
| RT-03 | Kirakit Kingkaew (A) | 12 Dec 10:08 | `ab63b62` | #N3 = #26, ฿75.00 | short reason refused; REJECTED and Refunded, reason kept | **PASS** | — |
| RT-04 | Kirakit Kingkaew (A) | 12 Dec 10:08 | `ab63b62` | #N4 = #27, ฿825.00 | 10-per-item and 15-per-order limits held; Croissant sold out | **PASS** | step 3 |
| RT-05 | Kirakit Kingkaew (A) | 12 Dec 10:08 | `ab63b62` | #N5 = #28, ฿50.00, slot = 10:30 | closed slots disabled; pickup 10:30 kept | **PASS** | — |
| RT-06 | Nattakit Prasertsak (B) | 12 Dec 12:20–12:43 | `ab63b62` | #25, #27, `ali`, `zzzz` | filter and search correct; "No orders match your search." | **PASS** | — |
| RT-07 | Nattakit Prasertsak (B) | 12 Dec 12:20–12:43 | `ab63b62` | 12 Dec | 1 order, ฿185.00 (S0 + ฿185.00, C0 + 1); Latte ×2, Americano ×1 | **PASS** | Sales |
| RT-08 | Nattakit Prasertsak (B) | 12 Dec 12:20–12:43 | `ab63b62` | #24 | 403 FORBIDDEN, "Order not found." / 404 NOT_FOUND, 401 UNAUTHENTICATED | **PASS** | step 2, step 3 |
| RT-09 | Nattakit Prasertsak (B) | 12 Dec 12:20–12:43 | `ab63b62` | email used = `uat-lock-np@cafe.test` | tries 1–5 401, try 6 locked 15 min; form stays disabled for every email until reload (F-1, #266) | **PASS with finding** | step 2 |
| RT-10 | Nattakit Prasertsak (B) | 12 Dec 12:20–12:43 | `ab63b62` | #24–#28 | all five orders and payment states read back after log in | **PASS** | — |

**Screenshots we need** (no passwords visible; crop the address bar if it shows anything private):
RT-01 step 4 (pickup blocked) and step 8 (picked up), RT-02 step 4 (refunded), RT-04 step 3 (15-item limit), RT-07 (sales), RT-08 step 2 and 3 (403 and "Order not found."), RT-09 step 2 (locked).

## Acceptance decision (signed by the testers)

> Team EN-009_P3 re-tested Food-order `v1.0.0` (commit `ab63b62`, revision `food-order-00020-8ss`) on 12 Dec 2026.
> Decision: **Accepted with findings**. Findings: F-1 (RT-09, minor, UI only) → vienggd/Food-order#266.
> Signed: Kirakit Kingkaew (EN-009_P3), Nattakit Prasertsak (EN-009_P3), 12 Dec 2026 — `songt888/event-registration-system#280`.
