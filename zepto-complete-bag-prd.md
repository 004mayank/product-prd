# PRD: Zepto Complete Bag - Pre-Dispatch Shortage Resolution, Scan-Verified Freshness and Perfect-Order Make-Good

**Product:** Zepto (quick commerce app - cart and checkout, dark store picking and packing, order tracking, issue and refund flow)
**Author:** Mayank Malviya
**Version:** v1 - Full PRD
**Source teardown:** https://github.com/004mayank/product-teardowns/blob/main/zepto-teardown.md

---

## Version history

| Version | Key additions |
|---|---|
| v1 | Problem statement, goals and non-goals, personas, teardown insights, three solution pillars, data models, API contracts, core loops, funnel with power calculation, user journeys, requirements with acceptance criteria, event schemas, success metrics, experiment plan, UX copy, rollout plan, risks, open questions |

---

## Context

The teardown's thesis is that Zepto is "less a shopping app and more a logistics promise with a catalogue on top", and that the promise "is measured almost entirely on speed while the failures that erode trust happen elsewhere: an item silently missing from the bag, a short-dated or damaged pack of milk ... and a refund flow that works but asks the customer to prove what went wrong with photos."

Edge case 1 makes the failure concrete. A parent orders seven items including baby formula. The store system shows one unit in stock, but the picker cannot find it because it sits on the wrong rack. To protect the ETA, the order is dispatched with six items. The app does not say anything. The parent finds the gap at the door after the rider has left, gets a refund in a minute after photographing the bag, sees that the same store now shows formula as out of stock, and orders from a competing app.

The teardown's verdict: "Speed is optimised at the expense of completeness, and the customer pays for the trade-off without being asked." Edge case 2 adds the freshness version of the same problem: curd with two days left and bread with one day left, because "freshness is invisible at purchase and only enforceable by complaint". The activation section names the invisible cliff: "A first order that arrives on time but with one item missing is counted as a delivered, on-time order in operations dashboards. The customer, however, learns that they have to check the bag and keep the kirana as a backup, and the second order never comes."

This PRD specifies **Complete Bag**: a **Shortage Resolve** step that detects a missing item at the picking rack and lets the customer decide (substitute, remove, or wait) before the bag is sealed, a **Freshness Floor** that guarantees and scan-verifies a minimum shelf life for dairy, bakery and fresh categories at packing, and a **Perfect-Order Make-Good** that replaces photo-based refunds with automatic, proportionate recovery and feeds every defect back into store stock accuracy. The goal is to make completeness and freshness as visible and accountable as speed, so that the customer stops checking every bag.

---

## 1) Problem statement + why now

### The completeness blind spot

Zepto's operations are instrumented around time: pick-and-pack seconds, rider wait seconds, travel seconds, total minutes. The teardown's `order_delivered` event carries `partial_fulfilment: true` and `customer_notified_of_shortage: false` in the same payload as an 8.3-minute delivery. By every speed metric that order is a success.

| Blind spot | Description | User-visible signal today | Business impact |
|---|---|---|---|
| **Phantom stock** | System stock count says 1, the rack says 0 (misplaced, damaged, mis-scanned at inward) | Item is in the cart and charged at checkout | Silent shortage; teardown estimates order completeness at ~95-97% |
| **Shortage decided by the picker, not the customer** | Picker has seconds to choose between waiting, substituting or dropping; default is drop to protect ETA | Nothing until the bag is opened | Customer loses the chance to substitute or cancel the whole order |
| **Shortage discovered at the door** | Refund arrives after the rider leaves; the need is still unmet | A lighter bag | Customer re-orders elsewhere; second order never comes |
| **Expiry invisible at purchase** | Product page shows a stock image and price, not the batch that will be picked | Nothing until the pack is checked at home | Near-expiry complaints; fresh habit moves back to the local dairy |
| **FEFO not enforced under time pressure** | First-expiry-first-out depends on rack discipline; pickers grab the nearest unit | Short-dated milk, bread and curd | Defect rate; wastage hidden as refunds |
| **Burden of proof on the customer** | Photo required for most claims | "Upload a photo of the item" | Friction for honest customers; trust erodes even when the refund succeeds |
| **Defects do not reach stock and store quality** | Refund closes the ticket; the phantom stock count is not always corrected | The same item shows in stock again | The next customer gets the same shortage |

The households who pay most for these failures are the most valuable. The teardown sizes **nuclear families in metros** at ~30% of orders with very high LTV, anchored on "daily milk, bread, fruit and vegetables". Those are exactly the categories where completeness and freshness matter most, and where the kirana and the local dairy are one step away.

### The cost of today's workaround

Customers protect themselves: they check every bag at the door before the rider leaves, avoid ordering critical items (formula, medicines, a cake for a party) from a single app, keep two or three quick commerce apps installed, and buy fresh items from the street vendor. Riders wait while customers count. Each workaround either slows the doorstep handover, lowers basket share, or moves the highest-frequency categories off the app. None of it shows up in speed dashboards.

### Why now

1. **Speed is at parity.** The teardown's benchmark table shows Zepto, Blinkit and Swiggy Instamart all promising roughly 8-15 minutes, and concludes: "On speed the top three players are close to parity; on trust in the contents of the bag, nobody has yet differentiated." The next point of competition is the bag, not the clock.

2. **Discounts are falling.** The teardown's Loop C warns of "discount dependency" and asks whether "frequency holds through reliability and Pass" as subsidies shrink. Completeness and freshness are the reliability levers customers can feel every order.

3. **Fresh and dairy anchor the daily habit.** The teardown calls them "the highest-frequency categories and the anchor of the daily habit". Losing them to the local dairy caps order frequency for the most valuable segment.

4. **Regulatory scrutiny of dark store hygiene.** The teardown notes that "public reporting of regulatory hygiene actions at some quick commerce dark stores in 2025 makes this more urgent". A verifiable freshness standard is better defended proactively than after an inspection headline.

5. **The data already exists.** Dark stores already scan at inward and at pick; batch and expiry data exist on many packs and at inward for fresh items. The gap is not capturing data but using it at the moment of packing and showing it to the customer.

---

## 2) Goals / non-goals

### Goals

1. Raise **order completeness** (all ordered items delivered or resolved with the customer before dispatch) from ~96% to **>99%** of orders in treatment stores within 6 months of GA (the teardown target).
2. Raise the **share of shortages the customer knew about before the bag was sealed** from near 0% to **>90%**. This is the teardown's named metric: "not refund speed but share of shortages the customer knew about before the bag was sealed."
3. Cut the **near-expiry complaint rate** in dairy, bakery and fresh categories by **50%** in treatment stores.
4. Cut the **order defect rate** (any issue reported per 100 orders) from ~3% to **<1.5%** (the teardown target).
5. Raise **28-day order frequency among customers who experience a shortage** by **+4%** versus control, closing part of the gap to customers with a clean order.
6. Raise **second-order rate within 7 days for new users whose first order had a shortage** by **+6 pp** versus control.

### Non-goals

- ETA honesty and surge or rain fee compensation (teardown edge case 3). A separate PRD; this PRD does not change ETA prediction or fees.
- Fee stack redesign (teardown edge case 4). Out of scope.
- Product quality beyond shelf life (taste, ripeness of produce, bruising). v1 covers expiry-dated and date-coded items; produce quality grading is a later phase.
- Zepto Cafe prepared food. Cafe has its own prep and quality flow; v1 covers packaged and fresh grocery items only.
- Rebuilding inventory management. This PRD adds signals to the existing stock system (phantom stock corrections, batch capture) but does not replace forecasting or replenishment.
- Changing rider batching or allocation.

---

## 3) Target users / personas + JTBD

### Customers

| Persona | Why Complete Bag matters most | Activation trigger | JTBD |
|---|---|---|---|
| **Parent in a metro family** | Daily milk, bread, curd and baby essentials; a missing item means a breakfast or a feed is missed | First time the app said "Formula is not available - pick an option" before the bag was sealed | "When I order something my child needs, tell me now if you cannot send it, so I can get it somewhere else in time" |
| **Young professional topping up** | High frequency, small baskets, no time to check every bag | First week without checking the bag at the door | "I want to take the bag and close the door without counting" |
| **Host with guests arriving** | Occasion baskets (ice, drinks, snacks); a missing item ruins the moment | First party order where a substitute was offered for the out-of-stock soda | "If one thing is missing, swap it for something close and do not make me call" |
| **Fresh and dairy buyer** | Buys curd, paneer, bread and milk for several days | First delivery with a "Fresh promise" that held | "I want at least the shelf life I would get choosing it myself at the shop" |
| **New user on first order** | No prior trust; comparing against another app and the kirana | First order that arrived complete or with a shortage resolved before dispatch | "Prove to me you get it right before I make you my default" |

### Store operations

| Persona | Why Complete Bag matters most | Activation trigger | JTBD |
|---|---|---|---|
| **Picker** | Has seconds per item; today carries the blame for shortages decided under pressure | A "cannot find" tap that hands the decision to the system instead of the picker | "When I cannot find an item, let me flag it in one tap and move on" |
| **Store manager** | Accountable for speed and defects; phantom stock is invisible until a complaint | A daily list of phantom stock corrections and freshness blocks per rack | "Show me which racks and SKUs cause shortages and short-dated picks so I can fix them before they hit customers" |
| **Category and supply team** | Wastage and freshness targets conflict | Store-level freshness scores and block rates by SKU and supplier | "Know which suppliers and SKUs arrive short-dated so I can fix inward standards" |

**Segment priority for rollout:** Metro stores with high dairy and fresh share first (Bengaluru, Mumbai, Delhi NCR), because the teardown's failure pattern and the most valuable segment live there. Tier-2 stores second, once scan coverage is in place.

---

## 4) Insights from teardown

1. **The invisible cliff is post-delivery.** The teardown: a first order with a missing item "is counted as a delivered, on-time order in operations dashboards", and "second-order rate split by first-order defect status is the metric that exposes it". The first job of this PRD is to make completeness a first-class order outcome with its own event, not a footnote on `order_delivered`.

2. **The teardown already sketches the fix.** Edge case 1: "A pre-dispatch shortage notice ('Formula is unavailable - add a substitute, cancel the item, or wait 3 more minutes') would let the customer decide." Shortage Resolve specifies that notice, with a time box so it does not break the ETA.

3. **Refunds repair the money, not the moment.** Loop D: "The refund repairs the money, not the moment - the guests still have no ice, the baby still has no milk." Make-Good adds a free re-dispatch ("rescue run") for critical items, not just a wallet credit.

4. **Failed demand looks like no demand.** Loop B's failure mode: "If a SKU is hidden when stock reaches zero, failed demand looks like no demand and the forecast learns to stock less." Every picker "cannot find" is a phantom stock event that must correct the count immediately and be logged as unmet demand, not just a refund.

5. **Freshness is enforceable only by complaint.** Edge case 2's implication: "Showing a guaranteed minimum shelf life per category, enforcing scan-based expiry checks at packing, and making store-level freshness scores visible would turn a hidden quality risk into a trust signal." Freshness Floor specifies all three.

6. **The North Star already demands it.** The teardown's North Star is "perfect orders per week (on time, complete, and with no reported quality issue)", chosen because it "cannot be gamed ... by dispatching incomplete bags to protect the ETA". Complete Bag is the feature that moves the two non-speed components of that metric.

7. **Speed is the guardrail, not the enemy.** Open question 1 asks whether customers "would accept an extra minute or two to be told about a shortage". The teardown guardrail is "average delivery time must not rise more than 1 minute". Every pillar must be designed to stay inside that budget: decisions are time-boxed, defaults are pre-set at cart, and scans happen in the existing pick flow.

---

## 5) Solution - three pillars

### Pillar 1: Shortage Resolve (the customer decides before the bag is sealed)

**Shortage Resolve** moves the shortage decision from the picker at the rack to the customer in the app, inside a strict time box, with a sensible default set earlier in the flow.

**Step A - "If unavailable" preference at cart (zero-time default):**

| Preference | Behaviour on shortage | Default for |
|---|---|---|
| **Best match** | System picks a substitute with the same category, similar pack size, price within +10% (customer pays the lower of the two prices) | Most packaged items |
| **Remove it** | Item dropped and refunded before charge capture where possible | Items with strong brand preference (learned from history) |
| **Ask me** | Customer is prompted in-app with a 45-second window | Items tagged critical (baby food, medicines, allergy-relevant, occasion items such as cakes) |
| **Cancel the order** | Whole order cancelled if this item is short | Opt-in only, per item, for orders built around one item |

- Preferences are set per item in the cart with a single chip ("If unavailable: Best match") and remembered per SKU per customer.
- Critical items default to "Ask me" and show a small "We will check with you" label.
- The customer never has to set anything; defaults cover every item.

**Step B - Picker "cannot find" (one tap, no decision):**

- The picker taps "Cannot find" (or "Damaged" or "Below fresh floor", see Pillar 2) on the item in the pick app. The picker does not choose a substitute or decide to drop; the system does, from the customer's preference.
- If the preference is **Best match**, the pick app immediately shows the substitute's rack location; the picker picks it in the same walk.
- If the preference is **Ask me**, the customer gets a push and an in-app sheet. The picker continues the rest of the order; the bag is held open for the decision.
- If no decision arrives within **45 seconds**, the fallback is the item's secondary default (Best match if a good substitute exists, otherwise Remove). The order is never held longer than 60 seconds in total for shortage decisions.

**Step C - Stock confidence before the shortage happens:**

- Each store listing carries a **stock confidence score** computed from recent pick misses, time since last cycle count and stock level (for example, a count of 1 with two misses in 7 days is low confidence).
- Low-confidence units trigger a **pre-pick check**: the pick task for that item is sequenced first, so a miss is discovered in the first 20 seconds of picking, when there is still time to ask the customer without holding the bag.
- Items with very low confidence and a count of 1 show "Only 1 left - we will confirm it" in the cart.

**Step D - Phantom stock correction:**

- Every "cannot find" immediately sets the store listing's available count to zero (or the count minus the missed units) and creates a **cycle count task** for the rack, so the next customer does not get the same shortage.
- The event is logged as **unmet demand** for forecasting (Loop B), not as no demand.

### Pillar 2: Freshness Floor (guaranteed, scan-verified shelf life)

**Freshness Floor** turns freshness from a complaint category into a promise with enforcement at packing.

**The promise, by category:**

| Category | Minimum remaining shelf life at delivery (v1 proposal) | Shown on product page as |
|---|---|---|
| Milk (pouch and tetra, short life) | 2 days (or 1 day for products with 2-day total life, labelled) | "Fresh promise: at least 2 days" |
| Curd, buttermilk, paneer | 4 days | "Fresh promise: at least 4 days" |
| Bread and bakery | 3 days | "Fresh promise: at least 3 days" |
| Eggs | 10 days | "Fresh promise: at least 10 days" |
| Packaged meat and ready-to-cook | 2 days | "Fresh promise: at least 2 days" |
| Long-life packaged food | 30 days or 25% of total shelf life, whichever is lower | Not shown; enforced silently |

Floors are set per SKU from total shelf life, so a product with a short natural life is not unfairly blocked; the category rule is the default.

**Enforcement at packing:**

- **Batch capture at inward:** every inward scan of a date-coded item records batch and expiry. Where the pack carries a 2D code with expiry, it is read; otherwise the inward associate enters the date once per batch and the store prints a batch label for the rack bin.
- **Scan-at-pick check:** the picker already scans each item to confirm the SKU. For floor-governed SKUs the scan resolves the batch (from the 2D code or the rack bin label) and checks remaining life against the floor. If below floor, the pick app shows "Below fresh floor - pick from the back" or routes to the next batch location. If no unit meets the floor, the item is treated as a shortage and flows into Shortage Resolve.
- **FEFO with a floor, not FEFO alone:** the pick app directs pickers to the oldest batch that still meets the floor, so wastage does not rise because customers get the freshest stock and older stock expires on the shelf.
- **Near-floor markdown path:** units within 1 day of the floor are moved to a "use soon" shelf and offered at a discount, clearly labelled, to customers who opt in. This converts write-offs into sales instead of sending them to customers who did not choose them.

**Visibility:**

- Product page and cart show the Fresh promise for the category.
- The order summary after delivery shows "Fresh promise kept: milk (expires 4 Jan), curd (expires 7 Jan)" for floor-governed items, taken from the scan.
- Each store has a **freshness score** (share of floor-governed units delivered above floor and not complained about, 30 days) visible to store managers and used in store quality reviews. Customer-facing display is an open question.

### Pillar 3: Perfect-Order Make-Good (automatic recovery and accountability)

**Make-Good** replaces "prove it with a photo" with proportionate, automatic recovery, and closes the loop from defect to store.

**Recovery ladder:**

| Situation | Recovery | Photo required |
|---|---|---|
| Shortage resolved before dispatch (Pillar 1) | Item refunded or substituted before charge capture; no issue ticket needed | No |
| Shortage the system knows about after dispatch (picker flagged but customer not reached) | Automatic refund at delivery plus "Rescue run" offer for critical items | No |
| Customer reports missing item, order under Rs 500 item value, customer trust tier good | Instant refund, no photo | No |
| Customer reports missing item, higher value or low trust tier | Refund after a weight check against the packing record, or photo | Sometimes |
| Below fresh floor on a floor-governed item | Instant refund plus 1 free replacement on next order ("Fresh promise credit") | No (scan record is the evidence) |
| Damaged item | Refund; photo for items above Rs 300 | Sometimes |

- **Rescue run:** for items tagged critical, or when the customer asks, a free re-dispatch of the missing item from the same or a nearby store, prioritised in rider allocation. Capped at one per order and subject to stock confidence.
- **Packing record as evidence:** the pick app records item scans and, where scales exist at the packing station, bag weight. The packing record, not the customer's photo, is the default evidence. This makes no-photo refunds safe for most customers.
- **Trust tier:** customers with a normal claims history get no-photo refunds; customers with an abnormal claim rate (for example, 3x the store average over 60 days) are asked for evidence. Tiering is never shown as an accusation.

**Perfect order as a recorded outcome:**

- Every order gets a **PerfectOrderRecord** at 24 hours after delivery with four flags: on time, complete, above fresh floor, no reported issue.
- The record feeds the North Star, store quality dashboards, picker coaching (aggregated, not punitive per pick), and forecasting (phantom stock and unmet demand).

---

## 6) Data models

### `ItemPreference`

```json
{
  "customer_id": "u_7Kq2Lm",
  "sku_id": "sku_formula_stage2_400g",
  "preference": "best_match | remove | ask_me | cancel_order",
  "secondary_default": "best_match | remove",
  "source": "customer_set | learned | critical_default | system_default",
  "is_critical": true,
  "updated_at": "2027-01-01T07:40:00+05:30"
}
```

### `ShortageEvent`

```json
{
  "shortage_id": "sh_4Tq91a",
  "order_id": "o_ZP91822",
  "store_id": "ds_blr_hsr_03",
  "sku_id": "sku_formula_stage2_400g",
  "quantity_short": 1,
  "reason": "cannot_find | damaged | below_fresh_floor | count_mismatch",
  "detected_at": "2027-01-01T07:41:12+05:30",
  "detected_stage": "pre_pick_check | pick | pack",
  "seconds_into_pick": 14,
  "customer_preference": "ask_me",
  "prompt_sent_at": "2027-01-01T07:41:13+05:30",
  "decision": "substitute | remove | cancel_order | wait_restock | timeout_fallback",
  "decision_source": "customer | preference | timeout",
  "decision_latency_seconds": 21,
  "substitute_sku_id": "sku_formula_stage2_400g_alt",
  "price_delta_inr": 0.00,
  "customer_informed_before_seal": true,
  "stock_correction": { "previous_count": 1, "new_count": 0, "cycle_count_task_id": "cc_8812" }
}
```

### `FreshnessFloor`

```json
{
  "sku_id": "sku_curd_400g",
  "category": "curd_buttermilk_paneer",
  "total_shelf_life_days": 10,
  "floor_days": 4,
  "floor_source": "category_default | sku_override",
  "customer_visible": true,
  "markdown_window_days": 1,
  "effective_from": "2027-02-01"
}
```

### `PackScan`

```json
{
  "scan_id": "ps_7781",
  "order_id": "o_ZP91822",
  "picker_id": "pk_221",
  "sku_id": "sku_curd_400g",
  "batch_id": "b_curd_20270101_A",
  "expiry_date": "2027-01-09",
  "remaining_days_at_delivery": 7.9,
  "floor_days": 4,
  "result": "pass | below_floor_redirected | below_floor_shortage",
  "batch_source": "pack_2d_code | bin_label | inward_record",
  "scanned_at": "2027-01-01T07:41:40+05:30"
}
```

### `PerfectOrderRecord`

```json
{
  "order_id": "o_ZP91822",
  "customer_id": "u_7Kq2Lm",
  "store_id": "ds_blr_hsr_03",
  "evaluated_at": "2027-01-02T07:50:00+05:30",
  "on_time": true,
  "complete": true,
  "complete_definition": "all items delivered or resolved with customer before seal",
  "fresh_floor_met": true,
  "issue_reported": false,
  "perfect": true,
  "shortage_ids": ["sh_4Tq91a"],
  "make_good_ids": []
}
```

### `MakeGood`

```json
{
  "make_good_id": "mg_33Lp",
  "order_id": "o_ZP91822",
  "trigger": "customer_report | system_known_shortage | fresh_floor_breach | damage_report",
  "issue_type": "missing | below_floor | damaged | wrong_item",
  "sku_id": "sku_bread_wholewheat",
  "evidence": "packing_record | weight_check | photo | none_trust_tier",
  "recovery": ["refund_source", "rescue_run", "fresh_promise_credit"],
  "refund_inr": 45.00,
  "rescue_run_order_id": "o_ZP91833",
  "resolution_seconds": 6,
  "fault": "store_stock | store_pick | supplier_inward | rider_handling | undetermined"
}
```

---

## 7) API contracts

Internal contracts between the customer app, the pick and pack app, the Order service, the Shortage service, the Inventory service, the Freshness service and the Make-Good service.

### PUT /v1/carts/{cart_id}/items/{sku_id}/unavailable-preference

Sets the customer's "If unavailable" choice for a cart item.

```json
// Request
{ "preference": "ask_me", "remember": true }

// Response 200
{ "sku_id": "sku_formula_stage2_400g", "preference": "ask_me", "secondary_default": "best_match", "substitute_preview": { "sku_id": "sku_formula_stage2_400g_alt", "price_inr": 645.00 } }
```

### POST /v1/pick-tasks/{task_id}/items/{sku_id}/shortage

Picker one-tap flag. Idempotent per task item.

```json
// Request
{ "reason": "cannot_find", "quantity_short": 1, "rack_id": "R14-B3", "seconds_into_pick": 14 }

// Response 201 - substitute picked in same walk
{ "shortage_id": "sh_4Tq91a", "action": "pick_substitute", "substitute": { "sku_id": "sku_formula_stage2_400g_alt", "rack_id": "R14-B4" } }

// Response 201 - waiting on customer
{ "shortage_id": "sh_4Tq91a", "action": "continue_and_hold_bag", "decision_deadline": "2027-01-01T07:41:58+05:30" }
```

### GET /v1/orders/{order_id}/shortages/{shortage_id}

Customer sheet content.

```json
// Response 200
{
  "shortage_id": "sh_4Tq91a",
  "item": { "sku_id": "sku_formula_stage2_400g", "name": "Stage 2 infant formula 400 g" },
  "options": [
    { "type": "substitute", "sku_id": "sku_formula_stage2_400g_alt", "price_inr": 645.00, "you_pay_inr": 620.00 },
    { "type": "remove", "refund_inr": 620.00 },
    { "type": "cancel_order" }
  ],
  "seconds_remaining": 39,
  "fallback_if_no_answer": "substitute"
}
```

### POST /v1/orders/{order_id}/shortages/{shortage_id}/decision

```json
// Request
{ "decision": "substitute", "sku_id": "sku_formula_stage2_400g_alt" }

// Response 200
{ "shortage_id": "sh_4Tq91a", "decision": "substitute", "picker_notified": true, "eta_change_seconds": 0 }

// Response 409 - deadline passed, fallback already applied
{ "error": "decision_window_closed", "applied": "remove", "refund_inr": 620.00 }
```

### POST /v1/pick-tasks/{task_id}/scans

Freshness-aware scan during picking.

```json
// Request
{ "sku_id": "sku_curd_400g", "barcode_payload": "0108901234567890 17270109 10A", "bin_id": "R08-A2" }

// Response 200
{ "result": "pass", "remaining_days_at_delivery": 7.9, "floor_days": 4 }

// Response 200 - below floor
{ "result": "below_floor", "redirect_bin_id": "R08-A3", "message": "Pick from back bin - batch 9 Jan" }
```

### POST /v1/orders/{order_id}/issues

Customer issue report. Make-Good decides evidence and recovery.

```json
// Request
{ "issue_type": "missing", "sku_id": "sku_bread_wholewheat", "quantity": 1 }

// Response 201
{ "make_good_id": "mg_33Lp", "evidence_required": "none", "recovery": ["refund_source"], "refund_inr": 45.00, "rescue_run_available": true }
```

### GET /v1/stores/{store_id}/quality?window=30d

Store manager dashboard: completeness, shortage sources by rack and SKU, phantom stock corrections, freshness block rate by supplier, perfect-order rate.

---

## 8) Core loops

### Loop D (updated) - Shortage at rack -> Customer decides -> Complete bag -> Trust

```
Customer sets (or inherits) an "If unavailable" default in the cart ->
Picker taps "Cannot find"; stock count corrected, cycle count created ->
Best match picked in the same walk, or customer asked with a 45-second window ->
Bag sealed with every item delivered or resolved with the customer ->
Customer takes the bag without checking; next order goes to Zepto, not the backup app
```

**Reinforcement:** The customer learns that a shortage is a question asked in time, not a surprise at the door. The teardown's Loop D trust failure ("customers learn to check every bag") is replaced by a habit of not checking, which is what makes quick commerce effortless.

**Loop metric:** Share of shortages the customer knew about before seal; order completeness; 28-day frequency after a shortage vs. after a clean order.

**Key events:** `unavailable_preference_set`, `shortage_detected`, `shortage_decision_made`, `order_sealed`, `perfect_order_evaluated`

### Loop B (updated) - Pick miss -> Stock correction -> Forecast -> Fewer misses

```
Picker flags a miss ->
Available count set to true level; rack cycle count queued ->
Miss logged as unmet demand, not no demand ->
Stock confidence score and replenishment adjust ->
Fewer phantom stock events; fewer shortages next week
```

**Reinforcement:** Every shortage makes the store's stock more accurate. This closes the failure mode the teardown names in Loop B, where "failed demand looks like no demand and the forecast learns to stock less".

**Loop metric:** Phantom stock events per 1,000 picks; share of "cannot find" corrected within 30 minutes by cycle count; repeat shortage rate for the same SKU and store within 7 days.

**Key events:** `shortage_detected`, `stock_corrected`, `cycle_count_completed`, `unmet_demand_logged`

### Loop J (new) - Inward batch -> Floor check at pick -> Fresh promise kept -> Fresh habit

```
Batch and expiry captured at inward ->
Picker scans; pick app directs to oldest batch above the floor ->
Customer receives dairy and bread with the promised shelf life; summary shows expiry dates ->
Customer moves daily fresh purchases from the local dairy to Zepto ->
Higher fresh velocity means faster turnover and fresher stock
```

**Reinforcement:** Higher fresh demand shortens time on shelf, which makes the floor easier to meet, which keeps the promise credible. Supplier-level block rates push inward standards up.

**Loop metric:** Near-expiry complaint rate; fresh floor block rate at pick; fresh category share of basket for family segment; fresh wastage as share of fresh sales.

**Key events:** `batch_captured`, `pack_scan_checked`, `fresh_floor_blocked`, `fresh_promise_shown`

---

## 9) Funnel

### Order placed -> Perfect order

| Stage | Signal | Target |
|---|---|---|
| Eligible | Order in a treatment store | 100% of treatment orders |
| Preference covered | Every cart item has an explicit or default "If unavailable" preference | 100% |
| Shortage rate | Orders with at least one shortage detected during pick | Baseline ~4%; falls to <2.5% as phantom stock is corrected |
| Shortage detected early | Shortage detected in first 30 seconds of pick (pre-pick check) | >60% of shortages on low-confidence items |
| Resolved before seal | Shortage resolved by preference, customer decision or timeout fallback before seal | >98% of shortages |
| Customer informed before seal | Customer saw the resolution in-app before the rider left the store | >90% of shortages |
| Fresh floor met | Floor-governed units delivered above floor | >99.5% |
| Perfect order | On time, complete, floor met, no issue reported at 24h | From ~82% (estimate) to >90% |

### Power calculation for the primary A/B test

- **Primary metric:** 28-day order frequency among customers who experience at least one shortage during the test (the behavioural cost the teardown names). Estimated baseline ~7.0 orders per 28 days, standard deviation ~6.0 (order counts are right-skewed). Minimum detectable effect +0.3 orders (about +4%), alpha 0.05, power 0.8, two-sided.
- Required sample: n = 2 x (1.96 + 0.84)^2 x 6.0^2 / 0.3^2 = 2 x 7.84 x 36 / 0.09, about **6,300 shortage-affected customers per arm**.
- **Unit of randomisation: customer**, for the customer-facing pieces of Shortage Resolve (preferences, prompts) and Make-Good (no-photo refunds). The picker flow is identical across arms up to the "Cannot find" tap; the arm decides only what happens next (control: dispatch without the item and refund on report, as today). This avoids store-level clustering for the primary metric.
- At an estimated ~4% shortage rate and several orders per customer per month, a set of 40 treatment stores produces well over 6,300 shortage-affected customers per arm within 4 weeks; the test runs **6 weeks** to include 28 days of follow-up for customers who hit a shortage in the first two weeks, and covers at least one weekend with party and occasion demand.
- **Freshness Floor is a store-level intervention** (inward capture, scan checks, FEFO routing) and cannot be randomised by customer. It is tested as a **matched-pair store test**: 40 pairs of stores matched on city, order volume and fresh share, one in each pair randomised to treatment. Primary metric: store-level near-expiry complaint rate per 1,000 floor-governed units. With an observed store-to-store coefficient of variation of ~0.35 and within-pair correlation of ~0.6, the standard deviation of the paired difference is about 0.35 x sqrt(2 x 0.4), roughly 0.31 of the mean; a 15% relative reduction gives an effect size of about 0.48, which needs about (2.8 / 0.48)^2, roughly 34 pairs. 40 pairs gives headroom for store-level operational noise.
- Guardrails (average delivery time, contribution margin, fresh wastage) are read on both tests; delivery time is read at order level with store-clustered standard errors.

---

## 10) User journeys

### Happy path - Morning formula, resolved before the bag is sealed

1. 7:40 am, a parent orders milk, bread, eggs and Stage 2 formula. Formula is tagged critical, so the cart shows "If unavailable: We will check with you".
2. The store shows 1 unit in stock with low stock confidence (one miss this week). The pick task sequences formula first.
3. At 14 seconds the picker taps "Cannot find". The count drops to zero and a cycle count is queued for rack R14.
4. The parent gets a sheet: "Formula is not available at your store. Pick an option." Options: the same brand in a 400 g tin from the next rack at Rs 620, or remove it.
5. The parent picks the alternate tin in 21 seconds. The picker picks it in the same walk. ETA unchanged at 9 minutes.
6. The bag arrives complete. The order summary shows "1 item swapped - you chose this".

**Value delivered:** A breakfast crisis avoided instead of discovered. The parent did not need a backup app.

**Key events:** `unavailable_preference_set`, `shortage_detected`, `shortage_prompt_shown`, `shortage_decision_made`, `order_sealed`, `order_delivered`, `perfect_order_evaluated`

### Happy path - Party order with a silent best match

1. A host orders 12 items for guests including a 2-litre soda. The soda preference is the default "Best match".
2. The picker cannot find the 2-litre; the pick app shows the 2.25-litre of the same brand at the same price on the next rack.
3. The picker picks it without a prompt. The host sees "Soda 2 L swapped for 2.25 L, same price" in the tracking screen before the rider leaves.
4. No call, no delay, no refund ticket.

**Value delivered:** The party is not interrupted by a decision that did not need the host.

### Happy path - Curd with a Fresh promise

1. A family orders curd and bread for the week. The product page says "Fresh promise: at least 4 days".
2. The picker scans the front curd pack; the scan resolves a batch expiring in 2 days. The pick app says "Below fresh floor - pick from back bin". The picker picks a pack expiring in 8 days.
3. After delivery the summary shows "Fresh promise kept: curd (expires 9 Jan), bread (expires 4 Jan)".
4. The family stops checking dates on Zepto dairy and moves daily curd off the local dairy.

**Value delivered:** Freshness becomes a stated, verified promise instead of a gamble.

### Edge case 1 - The teardown's silent missing formula, now with a timeout

**Scenario:** Same as the teardown: formula cannot be found. The parent's phone is in another room and the prompt is not answered.

**Flow with Complete Bag:**
1. Picker taps "Cannot find" at 14 seconds; prompt sent.
2. No answer in 45 seconds. Secondary default is Best match, and an alternate tin exists, so the system applies the substitute. Total added time: 0 seconds, because the picker continued the rest of the order in parallel.
3. The tracking screen and a push say "We could not find your formula and sent the same brand in another tin. Tap to undo before delivery."
4. If the parent taps undo after dispatch, the rider collects the substitute at the door and the refund is issued immediately.

**PM implication:** The customer is informed before seal even when they are not watching, and keeps control until the door. `customer_informed_before_seal` is true because the resolution was visible in-app before the rider left.

### Edge case 2 - No substitute and the item is critical

**Scenario:** No alternate formula in stock. The parent chooses "Remove".

**Flow:** The item is removed before charge capture. The sheet offers "Find it at a nearby store" (Rescue run from a neighbouring store with stock confidence above threshold, delivered separately, free). If none exists, the app says so honestly: "No nearby Zepto store has this right now."

**PM implication:** The customer learns within a minute of ordering, while there is still time to go to a pharmacy, instead of at the door. Honesty preserves trust even when Zepto cannot help.

### Edge case 3 - Prompt fatigue

**Scenario:** A customer with a large weekly basket gets three shortage prompts in one order.

**Mitigation:** Only critical items and explicit "Ask me" items prompt. All others resolve by preference. If more than one "Ask me" shortage occurs, they are grouped into one sheet. If a customer ignores prompts three times in 30 days, their non-critical "Ask me" defaults revert to Best match with a notice.

### Edge case 4 - Substitute the customer did not want

**Scenario:** Best match sends a different brand of atta; the customer is unhappy.

**Mitigation:** One-tap "Do not substitute this item again" on the order summary updates the SKU preference to Remove. The substitute is refundable with no photo. Substitution rules exclude switching between vegetarian and non-vegetarian, between allergen-free and allergen-containing, and between baby product stages, regardless of preference.

### Edge case 5 - Floor blocks too many units and stock runs out

**Scenario:** A supplier delivers a bread batch with only 2 days of life against a 3-day floor.

**Mitigation:** The inward scan flags the batch as below floor on arrival; the store can reject it at inward or mark it for the markdown shelf. The SKU is shown as out of stock rather than delivered below floor. Supplier block rate is reported to the category team. The guardrail on fresh wastage watches this; if wastage rises, floors for that SKU can be tuned down (never silently below the displayed promise; the displayed promise changes first).

### Edge case 6 - Claims abuse without photos

**Scenario:** A small set of accounts report missing items on most orders once photos are no longer required.

**Mitigation:** The packing record (scan log and bag weight) is checked automatically. Accounts with a claim rate 3x the store average over 60 days move to an evidence-required tier silently. Refunds are never denied without review; an evidence request is worded neutrally.

---

## 11) Requirements with acceptance criteria

### Req 1 - Shortage Resolve

| ID | Requirement | Priority | Acceptance criteria | Testability |
|---|---|---|---|---|
| 1.1 | Every cart item has an "If unavailable" preference (explicit, learned or default) | P0 | 100% of treatment orders have a preference for every line item at order placement | Order service audit |
| 1.2 | Critical items default to "Ask me" | P0 | Critical tag list applied to 100% of tagged SKUs | Catalogue rule test |
| 1.3 | Picker "Cannot find" is one tap and returns the next action within 1 second | P0 | P95 response under 1 second | Pick app telemetry |
| 1.4 | Best match substitutes follow safety rules (veg and non-veg, allergen, baby stage) | P0 | Zero substitutes violating rules in weekly audit | Substitution rules test suite |
| 1.5 | "Ask me" prompt delivered within 3 seconds; decision window 45 seconds; total hold under 60 seconds | P0 | P95 prompt delivery under 3 seconds; zero orders held over 60 seconds for shortage | `shortage_prompt_shown` timestamps |
| 1.6 | Customer is charged the lower of original and substitute price | P0 | Zero substitutes charged above original price | Payments reconciliation |
| 1.7 | "Cannot find" corrects available count and creates a cycle count task | P0 | Count corrected within 5 seconds for 100% of flags; cycle count task created | Inventory service audit |
| 1.8 | Low-confidence items sequenced first in pick task | P1 | 90% of low-confidence items picked in first 30 seconds | Pick sequence logs |
| 1.9 | Customer can undo a timeout substitution until delivery | P1 | Undo available on tracking screen until `order_delivered` | UI automation |

### Req 2 - Freshness Floor

| ID | Requirement | Priority | Acceptance criteria | Testability |
|---|---|---|---|---|
| 2.1 | Batch and expiry captured at inward for all floor-governed SKUs | P0 | >98% of floor-governed units have a batch record | Inward audit |
| 2.2 | Pick scan checks remaining life against floor | P0 | 100% of floor-governed picks have a `pack_scan_checked` result | Pick app telemetry |
| 2.3 | Below-floor unit redirects to the oldest batch meeting floor, or raises a shortage | P0 | Zero floor-governed units delivered below floor where scan succeeded | Reconciliation of scans vs. deliveries |
| 2.4 | Fresh promise shown on product page and cart for customer-visible categories | P0 | Promise text matches the SKU's floor for 100% of visible SKUs | Catalogue consistency job |
| 2.5 | Post-delivery summary shows expiry of floor-governed items | P1 | Shown for 95% of orders with floor-governed items | UI automation |
| 2.6 | Scan check adds no more than 1 second per floor-governed item | P0 | Median added pick time under 1 second | Pick timing comparison |
| 2.7 | Store freshness score computed daily | P1 | Score for all treatment stores with 500+ floor-governed units in 30 days | Batch job test |

### Req 3 - Perfect-Order Make-Good

| ID | Requirement | Priority | Acceptance criteria | Testability |
|---|---|---|---|---|
| 3.1 | System-known shortages refunded automatically at delivery | P0 | 100% refunded without customer action | `make_good_issued` audit |
| 3.2 | No-photo refunds for good-trust-tier customers under value threshold | P0 | Evidence not requested for 95% of eligible claims | Make-Good service logs |
| 3.3 | Below-floor reports refunded with Fresh promise credit, no photo | P0 | 100% of floor breach claims resolved without photo | Make-Good service logs |
| 3.4 | Rescue run offered for critical items when stock exists nearby | P1 | Offered in 90% of eligible cases; P90 delivery under 20 minutes | `rescue_run_dispatched` |
| 3.5 | PerfectOrderRecord written for every order at 24 hours | P0 | 100% of delivered orders have a record | Data pipeline check |
| 3.6 | Fault classification per make-good within 24 hours | P1 | Under 15% `undetermined` | Make-Good audit |
| 3.7 | Store quality dashboard live for store managers | P1 | Completeness, phantom stock, freshness and perfect-order views | UI tests |

---

## 12) Event schemas

### `unavailable_preference_set`

```json
{
  "event": "unavailable_preference_set",
  "properties": {
    "customer_id": "string",
    "cart_id": "string",
    "sku_id": "string",
    "preference": "string - best_match | remove | ask_me | cancel_order",
    "source": "string - customer_set | learned | critical_default | system_default",
    "is_critical": "boolean",
    "remembered": "boolean"
  }
}
```

### `shortage_detected`

```json
{
  "event": "shortage_detected",
  "properties": {
    "shortage_id": "string",
    "order_id": "string",
    "store_id": "string",
    "sku_id": "string",
    "reason": "string - cannot_find | damaged | below_fresh_floor | count_mismatch",
    "detected_stage": "string - pre_pick_check | pick | pack",
    "seconds_into_pick": "integer",
    "stock_count_before": "integer",
    "stock_confidence": "number - 0 to 1",
    "customer_preference": "string",
    "experiment_arm": "string - control | treatment"
  }
}
```

### `shortage_decision_made`

```json
{
  "event": "shortage_decision_made",
  "properties": {
    "shortage_id": "string",
    "order_id": "string",
    "decision": "string - substitute | remove | cancel_order | wait_restock | timeout_fallback",
    "decision_source": "string - customer | preference | timeout",
    "decision_latency_seconds": "integer or null",
    "price_delta_inr": "number",
    "customer_informed_before_seal": "boolean",
    "order_hold_seconds": "integer"
  }
}
```

### `pack_scan_checked`

```json
{
  "event": "pack_scan_checked",
  "properties": {
    "order_id": "string",
    "store_id": "string",
    "sku_id": "string",
    "batch_id": "string",
    "remaining_days_at_delivery": "number",
    "floor_days": "number",
    "result": "string - pass | below_floor_redirected | below_floor_shortage",
    "batch_source": "string - pack_2d_code | bin_label | inward_record",
    "added_pick_ms": "integer"
  }
}
```

### `make_good_issued`

```json
{
  "event": "make_good_issued",
  "properties": {
    "make_good_id": "string",
    "order_id": "string",
    "trigger": "string - customer_report | system_known_shortage | fresh_floor_breach | damage_report",
    "issue_type": "string",
    "evidence": "string - packing_record | weight_check | photo | none_trust_tier",
    "refund_inr": "number",
    "rescue_run": "boolean",
    "resolution_seconds": "integer",
    "fault": "string - store_stock | store_pick | supplier_inward | rider_handling | undetermined"
  }
}
```

### `perfect_order_evaluated`

```json
{
  "event": "perfect_order_evaluated",
  "properties": {
    "order_id": "string",
    "customer_id": "string",
    "store_id": "string",
    "on_time": "boolean",
    "complete": "boolean",
    "fresh_floor_met": "boolean",
    "issue_reported": "boolean",
    "perfect": "boolean",
    "is_first_order": "boolean",
    "shortage_count": "integer"
  }
}
```

The ratio of `shortage_decision_made` with `customer_informed_before_seal = true` to all `shortage_detected` events is the feature's defining operational metric, reported daily per store.

---

## 13) Success metrics

### North Star

**Perfect orders per week (on time, complete, and with no reported quality issue)** - the teardown's North Star. Complete Bag targets the two components that speed metrics miss: completeness and quality.

### Feature-level primary metric

**28-day order frequency among shortage-affected customers** for the customer-level A/B test, and **near-expiry complaint rate per 1,000 floor-governed units** for the store-level freshness test. **Share of shortages the customer knew about before seal** is the defining operational outcome.

### Input metrics

| Metric | Estimated baseline | Target (6 months post-GA) | Instrumentation |
|---|---|---|---|
| Order completeness (delivered or resolved before seal) | ~96% | >99% | `perfect_order_evaluated.complete` |
| Shortages customer knew about before seal | ~0-5% | >90% | `shortage_decision_made.customer_informed_before_seal` |
| Orders with a shortage detected | ~4% (estimate) | <2.5% | `shortage_detected` / orders |
| Repeat shortage, same SKU and store, within 7 days | Not measured today | -50% vs. first month | `shortage_detected` joins |
| Near-expiry complaint rate, floor-governed categories | Baseline from issue data | -50% | `make_good_issued.issue_type = below_floor` |
| Order defect rate (any issue reported) | ~3% | <1.5% | `make_good_issued` / orders |
| Perfect-order rate | ~82% (estimate) | >90% | `perfect_order_evaluated.perfect` |
| Second order within 7 days, new users with first-order shortage | ~30% (estimate) | +6 pp vs. control | Cohort analysis |

### Guardrail metrics

| Metric | Threshold | Window | Risk if breached |
|---|---|---|---|
| Average delivery time | Must not rise more than 1 minute (teardown guardrail); target under 20 seconds | Daily | Completeness undermines the core promise |
| Pick-and-pack time P90 | No rise above 15 seconds | Daily | Scans and prompts slow pickers |
| Contribution margin per order | Must not fall more than Rs 2 (teardown guardrail) | Weekly | Substitution price caps, rescue runs and credits cost too much |
| Fresh wastage as share of fresh sales | Must not rise more than 0.5 pp (teardown guardrail) | Weekly | Floors push older stock to write-off |
| Refund cost per 100 orders | No rise above 10% after no-photo change | Weekly | Claims abuse |
| Substitute rejection rate | <10% of substitutes | 14-day | Best match is not a good match |
| Picker safety and overtime | No increase | Weekly | Pressure shifts to workers |

---

## 14) Experiment plan

| Experiment | Hypothesis | Arms | Primary metric | Decision rule |
|---|---|---|---|---|
| E1: Shortage Resolve | Letting customers decide before seal protects frequency after a shortage | Control (dispatch without item, refund on report) vs. preferences, prompts and best match | 28-day frequency of shortage-affected customers | Ship if +0.3 orders or better and delivery time guardrail holds |
| E2: Stock confidence and phantom stock correction | Correcting counts on every miss and sequencing low-confidence items first reduces shortage rate | Store-level: correction only vs. correction plus confidence sequencing | Orders with a shortage per 100 | Ship if -15% relative with no pick time regression |
| E3: Freshness Floor | Scan-verified floors cut near-expiry complaints without raising wastage | 40 matched store pairs | Near-expiry complaints per 1,000 floor-governed units | Ship if -15% or better and wastage within +0.5 pp |
| E4: Make-Good without photos | No-photo refunds for good-trust customers raise post-issue frequency without raising abuse | Photo required vs. trust-tier no-photo | 28-day frequency after an issue; refund cost guardrail | Ship if frequency improves and refund cost rises under 10% |
| E5: Prompt window length | A shorter window keeps decisions while cutting hold time | 30 vs. 45 vs. 60 seconds | Share of prompts answered; hold seconds | Choose the shortest window with answer rate within 5 pp of the longest |

E1 and E4 are customer-randomised and can run concurrently in the same stores with factorial assignment. E2 and E3 are store-level and run in separate store sets to avoid interaction. A 5% long-term customer holdout without Shortage Resolve and Make-Good is kept for 6 months to read second-order and frequency effects.

---

## 15) UX copy

**Cart chip (default):**
"If unavailable: Best match"

**Cart chip (critical item):**
"If unavailable: We will check with you"

**Preference sheet:**
"If we cannot find this item"
Options: "Send the closest match (never costs more)" / "Remove it" / "Ask me first" / "Cancel my order"

**Shortage prompt (Ask me):**
"Stage 2 formula is not available at your store right now."
Buttons: "Send the 400 g tin instead - Rs 620" / "Remove it"
Subtext: "We will send the closest match if we do not hear from you in 45 seconds."

**Timeout notice:**
"We could not find your formula and sent the same brand in another tin. Tap to undo before delivery."

**Silent best match notice on tracking screen:**
"Soda 2 L swapped for 2.25 L at the same price."

**Product page Fresh promise:**
"Fresh promise: at least 4 days of shelf life when it reaches you."

**Post-delivery summary:**
"Fresh promise kept: curd (expires 9 Jan), bread (expires 4 Jan)."

**Rescue run offer:**
"Still need formula? A nearby Zepto store has it. We will send it free in about 15 minutes."

**No-photo refund confirmation:**
"Sorry about the missing bread. Rs 45 is on its way back to your UPI. No photo needed."

**Picker pick app (below floor):**
"Below fresh floor - pick from back bin (9 Jan)."

---

## 16) Rollout plan

| Phase | Audience | Scope | Launch gate | Kill switch |
|---|---|---|---|---|
| 0 - Operations pilot | 5 stores in Bengaluru; pickers and store managers only | "Cannot find" one-tap, phantom stock correction, batch capture at inward, scan-at-pick floor check (no customer-facing changes) | Added pick time under 1 second per floor item; 98% batch coverage | Pick time regression above 10 seconds P90 disables floor check per store |
| 1 - E1 and E4 | 40 metro stores; customer-randomised 50/50 | Preferences, prompts, best match, no-photo Make-Good | Delivery time within +20 seconds; substitute rejection under 10% | Hold time above 60 seconds on more than 0.5% of orders disables prompts (preferences still apply) |
| 2 - E2 and E3 | 80 additional stores (40 pairs for E3, plus E2 set) | Stock confidence sequencing; customer-visible Fresh promise | Wastage within +0.5 pp; complaint rate falling | Fresh promise display off per category if floor met rate below 99% for 3 days |
| 3 - Metro GA | All stores in Bengaluru, Mumbai, Delhi NCR | All pillars; store quality dashboard; Rescue run | Perfect-order rate up 4 pp vs. pre-launch; margin guardrail holds | Rescue run off by flag if cost per order above cap |
| 4 - National | All stores with scan coverage | All pillars | Per-city batch coverage above 95% before enabling Fresh promise | City-level flags for each pillar |

Each pillar has an independent server-side flag, per store and per category. Shortage Resolve works without Freshness Floor; Make-Good works without either; Fresh promise display can be turned off while scan enforcement continues.

---

## 17) Risks and trade-offs

| Risk / trade-off | Choice in this PRD | Cost | Mitigation |
|---|---|---|---|
| Speed vs. completeness | Time-boxed customer decision (45s), picker continues in parallel | Up to 60 seconds of bag hold on a small share of orders | Defaults at cart; pre-pick sequencing; E5 window tuning; 1-minute guardrail |
| Substitution vs. brand loyalty | Best match as the default for most items | Unwanted substitutes | Lower-price rule; safety rules; one-tap "do not substitute"; learned preferences |
| Freshness vs. wastage | Floors with FEFO routing and a markdown shelf | Older stock written off or discounted | Floor per SKU from total life; supplier inward standards; wastage guardrail |
| Visible promise vs. operational risk | Show Fresh promise only where scan coverage is reliable | Promises broken in weak stores become public | Category and store flags; promise shown only above 99% floor met |
| No-photo refunds vs. abuse | Trust tiers and packing record as evidence | Some abuse before tiers adjust | Refund cost guardrail; 60-day claim rate tiering; review before denial |
| Picker workload | One tap, no decisions; scans reuse existing step | Learning curve; more cycle counts | Pilot with pickers first; cycle counts scheduled off-peak; no per-pick penalties |
| Stock correction aggressiveness | Set count to zero on every miss | Some units hidden that were actually there | Cycle count within 30 minutes restores count |
| Prompt fatigue | Prompt only for critical and explicit Ask me | Some customers would have liked to choose | Grouping prompts; preferences editable anytime |

---

## 18) Open questions

1. **Should Fresh promise breaches earn automatic compensation beyond a refund?** A free replacement credit makes the promise credible but has a cost; is a refund alone enough to change behaviour?
2. **Should store freshness and completeness scores be visible to customers?** It would make accountability public, but customers cannot choose their store, so a low score may only create anxiety. Perhaps show it only as "Your store kept 99% of Fresh promises this month" above a threshold.
3. **How should substitutes be priced when the substitute is a Zepto private label?** Private labels raise margin; defaulting to them as best match risks looking self-serving. Should private labels be excluded from automatic substitution unless the customer has bought them before?
4. **Can brands fund substitutions?** A sponsored substitute ("try this instead") is an ad product; the teardown warns that ads already compete with urgency. Recommendation: no sponsorship in substitution in v1.
5. **What is the right critical-item list?** Baby food and medicines are obvious; occasion items (cakes, flowers) and allergy-relevant items are harder. Should customers be able to mark any item as critical?
6. **Should completeness be part of the ETA promise?** For example, "9 minutes, complete" as a combined promise. It would make the bag part of the brand, but raises the cost of every miss.

---

*All metrics are directional estimates based on publicly observable product behaviour and the source teardown, not internal Zepto data.*
