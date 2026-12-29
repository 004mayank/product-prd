# PRD: Airbnb Verified Arrival - Structured Check-in, Live Arrival Status and Time-Boxed Rescue

**Product:** Airbnb (Stays - guest trip surface, host listing setup, messaging, AirCover and Community Support)
**Author:** Mayank Malviya
**Version:** v1 - Full PRD
**Source teardown:** https://github.com/004mayank/product-teardowns/blob/main/airbnb-teardown.md

---

## Version history

| Version | Key additions |
|---|---|
| v1 | Problem statement, goals and non-goals, personas, teardown insights, three solution pillars, data models, API contracts, core loops, funnel with power calculation, user journeys, requirements with acceptance criteria, event schemas, success metrics, experiment plan, UX copy, rollout plan, risks, open questions |

---

## Context

The teardown's thesis is that Airbnb is "less a booking engine and more a trust machine", and that the trust machine "is strongest before the stay and weakest during it". Search, photos, reviews and total price are heavily optimised. The moment of truth - arriving at the door - is handled by a free-text message thread and a ticket-based support queue.

Edge case 1 makes the failure concrete. A couple lands at 11:40 pm after a delayed flight. The smart lock code in the message thread does not work. The host is a remote operator for whom it is 3 am. Support is reached by chat; after about 45 minutes it offers rebooking, but comparable stays at midnight are scarce. The couple books a hotel themselves, files for a refund the next day, and leaves a 3-star review that barely moves a 4.86 average.

The teardown's verdict on that journey: "Check-in is the single highest-stakes moment of the stay and the least instrumented. Airbnb knows the expected arrival time, the check-in method and the host's reliability history, but treats arrival as an unstructured conversation." The activation section calls the same thing the invisible cliff: a guest can be "fully converted by every funnel metric (searched, saved, booked, paid) and then stand outside a locked door", and because that failure lands after the booking is counted, "it never shows up in conversion dashboards - only months later as a missing repeat booking."

This PRD specifies **Verified Arrival**: a structured **Check-in Plan** that hosts configure once per listing and Airbnb verifies before every arrival, a **Live Arrival** status that both sides and Airbnb can see on the day of check-in, and a **Time-Boxed Rescue** that escalates automatically when a guest is not inside within a set time, ending in a pre-held fallback stay rather than a support queue. The goal is to turn check-in from a conversation into an instrumented, accountable step, so that a failed door code at midnight becomes a 10-minute recovery instead of a 45-minute ordeal and a lost customer.

---

## 1) Problem statement + why now

### The arrival blind spot

Airbnb holds the guest's money until roughly 24 hours after check-in. That escrow is the deepest trust primitive in the product. Yet the platform has almost no structured view of the event the escrow is waiting on. Check-in instructions are free text, arrival time is a guess, and success is inferred from silence.

| Blind spot | Description | User-visible signal today | Business impact |
|---|---|---|---|
| **Unverified instructions** | Door codes, lockbox locations and key handovers are typed into messages or the listing guide; nothing checks they are current | A code in a message that may be weeks old | Failed entry at arrival; teardown estimates a ~1-2% check-in issue rate |
| **No arrival time contract** | Guests give an approximate time, flights slip, hosts do not know when to be reachable | "Around 9 pm" in a message | Hosts asleep or unreachable at the moment of failure |
| **Average response rate, not arrival availability** | Host response rate is a lifetime average; nothing guarantees a reachable contact in the arrival window | "Responds within an hour" badge | Guest waits on a host who will reply tomorrow |
| **Support as a queue, not a timer** | Guest has to open a chat, explain, wait while support tries the host | 40+ minute wait at night | Teardown baseline: ~40 minute median time to resolve a check-in issue |
| **Rebooking starts from zero** | AirCover rebooking searches live inventory only after the failure is confirmed | "We are looking for options" | Midnight inventory is thin; guest books a hotel off-platform |
| **Failure does not reach ranking** | A failed check-in may still earn 4 stars; the check-in sub-score is averaged away | Listing keeps its badge | The next guest books the same unreliable setup |

The guests who pay the highest price are the most valuable. The teardown sizes **family and group leisure** at ~35% of nights with the highest LTV, and long-stay guests at ~15% with high booking value. A family with children and luggage outside a locked door is the exact scenario that, per Loop C, "takes several great stays to build the default habit and one bad one to break it".

### The cost of today's workaround

Guests who worry about arrival protect themselves: they message the host repeatedly before travel, avoid self check-in listings, avoid late flights, or choose a hotel for the first night. Hosts protect themselves with long messages, video walkthroughs and phone numbers outside the platform. Professional operators run their own guest apps and smart-lock dashboards. Each workaround either pushes guests off Airbnb for the riskiest nights or moves the stay's operating data outside the platform where Airbnb cannot see or act on it.

### Why now

1. **Self check-in and remote operators are now the norm.** The teardown notes that supply is shifting from "people renting a spare room" to professional operators managing many units, often in another time zone. The host who used to hand over keys in person is now a lock code and a property manager's inbox. Arrival has become a systems problem that conversation cannot solve.

2. **Smart locks and keypads are widely installed and API-addressable.** A large share of self check-in listings use connected locks whose codes can be generated or confirmed by software. Verifying a code before arrival was a manual chore when most listings used lockboxes; it is now an integration.

3. **The teardown's North Star requires it.** The teardown recommends "nights stayed with no unresolved issue (trusted nights)". A failed check-in is the most common way a booked night turns into an untrusted one, and it is the one Airbnb is best placed to prevent because it can see the arrival coming.

4. **AirCover already promises it.** AirCover lists failed check-in as a covered guest event. The promise exists; what is missing is the instrumentation to deliver on it in minutes. Closing that gap turns a policy into a product.

5. **AI planning raises the cost of a broken habit.** The teardown flags AI trip planners as a risk to the direct-traffic moat. A guest who has one bad arrival and then plans the next trip through an assistant that compares hotels and homes is a guest Airbnb may not get back.

---

## 2) Goals / non-goals

### Goals

1. Cut the **check-in issue rate** (guest-reported or detected failure to enter within 30 minutes of arrival) from ~1.5% of stays to **<0.8%** on Verified Arrival listings within 6 months of GA (the teardown target).
2. Cut **median time-to-door for guests who hit an issue** (from issue start to inside a property, original or fallback) from ~40 minutes to **<10 minutes**.
3. Raise the **share of stays with check-in information confirmed 48 hours before arrival** from an estimated ~80% to **>95%** (the teardown funnel target).
4. Raise **12-month repeat booking rate for guests who hit a check-in issue** by **+8 pp** versus control, closing part of the gap to guests with no issue.
5. Cut **support contacts per 1,000 stays tagged check-in** by **30%**, because the rescue is automatic rather than ticket-driven.
6. Make the check-in outcome a ranking input: listings in the bottom decile of **verified check-in success** lose visibility within one ranking cycle, so the loop the teardown calls broken (Loop D "poorly connected to ranking") closes.

### Non-goals

- Mandating smart locks or any specific hardware. Verified Arrival supports in-person, keypad, lockbox, smart lock and building staff methods; verification depth differs by method.
- Rebuilding the message thread. Messaging stays the human channel; this PRD adds a structured layer alongside it, not a replacement.
- Host cancellations before arrival day. Teardown edge case 2 (cancellation risk prediction and fallback inventory for peak season) is a separate PRD; this PRD reuses the fallback-hold mechanism but only for arrival-day failures.
- Listing accuracy problems discovered after entry (edge case 3, "not as described"). The rescue covers getting in; in-stay issue reporting is out of scope for v1.
- Experiences and Services. v1 covers Stays only.
- Changing payout timing. Payout still releases around 24 hours after check-in; this PRD only adds a structured check-in signal the payout system can read.

---

## 3) Target users / personas + JTBD

### Guests

| Persona | Why Verified Arrival matters most | Activation trigger | JTBD |
|---|---|---|---|
| **Family arriving late with children** | Highest cost of a failed door: tired children, luggage, no fallback in an unfamiliar city | First arrival where Live Arrival showed "Ready for you" and the door opened first time | "When I land late with the kids, I need to know the door will open, and that someone has my back in minutes if it does not" |
| **International traveller on a delayed flight** | Arrival time is unpredictable; roaming data and language barriers make calling a host hard | First time the host was notified of the delay automatically | "Tell the host when I will actually arrive so I do not have to" |
| **Long-stay remote worker** | High booking value; a failed first night sours a month-long stay | First month-long stay that started without a single message about access | "Get me in and settled on day one so I can work on day two" |
| **First-time Airbnb guest** | No prior trust; compares directly against a hotel front desk | First check-in with a step-by-step guided arrival | "Make this feel as safe as walking up to a hotel desk" |

### Hosts

| Persona | Why Verified Arrival matters most | Activation trigger | JTBD |
|---|---|---|---|
| **Professional operator (6+ units, remote)** | Dozens of arrivals a week across time zones; failed check-ins drive refunds and bad reviews | Lock integration connected; codes generated per reservation automatically | "Run arrivals across my portfolio without a human awake at 3 am" |
| **Small-portfolio host (1-5 units)** | Self check-in via lockbox or keypad; does it all from a phone | First Check-in Plan verified with a photo of the lockbox | "Set it up once, and get warned before a guest is stuck, not after" |
| **Individual host meeting guests in person** | Waits around for guests who arrive late or early | First Live Arrival ETA that saved an hour of waiting | "Know when my guest will really arrive" |

**Segment priority for rollout:** Self check-in listings (smart lock, keypad, lockbox) operated by professional and small-portfolio hosts first, because the teardown's failure pattern lives there and integrations exist. In-person check-in listings second, with ETA and Live Arrival but lighter verification.

---

## 4) Insights from teardown

1. **The invisible cliff is post-conversion.** The teardown: the check-in failure "lands after the booking is already counted as a success, so it never shows up in conversion dashboards". The first job of this PRD is instrumentation: make arrival an event with a start, a success and a failure, visible to the guest, the host, support and the data team.

2. **The teardown already sketches the solution.** Edge case 1's implication: "A structured, verified check-in (method and code confirmed before arrival, live arrival status, an automatic escalation path if the guest is not in within a set time) would turn a 45-minute ordeal into a 5-minute recovery. The metric that matters is time-to-door." This PRD specifies those three pieces and adopts time-to-door as the feature's primary metric.

3. **The message thread is flexible but unstructured.** The teardown calls the thread "the stay's operating system" and names the cost: "a failed door code at midnight is just another message waiting for a host who may be asleep". Verified Arrival keeps the thread for humans and moves the machine-checkable parts (method, code, ETA, entry confirmation) into structured fields.

4. **Escrow gives Airbnb leverage it does not use at the moment it matters.** "Payment held until after check-in" is "the deepest trust primitive in the product". A structured check-in outcome lets the escrow act in real time: a failed arrival can fund a fallback stay immediately, instead of a refund the next day.

5. **Asynchronous support is a named trade-off with a named alternative.** The trade-offs table lists "Ticket and chat-based support" with cost "slow help at the moment of truth" and alternative "proactive, time-boxed escalation at check-in". The Rescue pillar is exactly that alternative.

6. **Reviews compress the failure.** Edge case 1 ends with a 3-star review that leaves the listing at 4.86. Insight from edge case 3: ranking should weight structured signals over the social overall rating. Verified check-in success is a structured signal that does not depend on a guest being willing to confront a friendly host.

7. **Host flexibility is the cost to manage.** Open question 2 asks whether Airbnb "should standardise and verify check-in ... even though this reduces host flexibility, and who carries the cost". The solution must make verification cheap for hosts (one-time setup, automated where possible) and reward it (ranking, a badge, lower penalty exposure), not just impose it.

---

## 5) Solution - three pillars

### Pillar 1: Check-in Plan (verify before arrival)

A **Check-in Plan** is a structured, per-listing description of how a guest gets in, which Airbnb validates and re-confirms before every reservation.

| Method | Required structured fields | Verification before arrival | Verification depth |
|---|---|---|---|
| **Smart lock (integrated)** | Lock provider, device ID, door photo | Airbnb generates or confirms a reservation-specific code via the lock provider API 72 hours and again 6 hours before arrival; checks lock is online and battery above threshold | **Verified** - code active on device |
| **Keypad (not integrated)** | Door photo, keypad photo, code rotation rule | Host confirms the reservation code in a one-tap prompt 48 hours before; guest code shown only after host confirmation | **Host-confirmed** |
| **Lockbox** | Lockbox photo with location, code | Host confirms code and a recent photo (taken within 30 days) 48 hours before | **Host-confirmed** |
| **In-person handover** | Meeting point, arrival window, backup contact | Host confirms availability for the guest's ETA window 24 hours before; backup contact required | **Host-confirmed** with backup |
| **Building staff or front desk** | Building name, desk hours, reservation name to give | Host confirms desk hours cover the ETA | **Host-confirmed** |

**Every plan also requires:**

- An **arrival-window contact**: a phone-reachable person (host, co-host or property manager) designated for the guest's arrival window, with a target answer time. For professional operators this is usually a team inbox or on-call co-host.
- A **step-by-step arrival guide** with at least one photo per step (building entrance, door, lock), replacing free-text instructions as the primary surface. Free text remains for extra notes.
- **Wifi and parking** fields, so the most common arrival questions are answered without messages.

**Behaviour rules:**

- **Guest sees access details only when verified or confirmed.** Until then the trip page shows "Check-in details will be confirmed by [time]". This replaces the silent case where details exist but may be stale.
- **Unconfirmed plan triggers pre-arrival escalation.** If a host-confirmed plan is not confirmed 24 hours before arrival, Airbnb nudges the host and co-hosts; at 12 hours it notifies the guest that confirmation is pending and opens a support watch on the reservation. This moves failure detection from midnight to the day before.
- **Plan health is a listing attribute.** Each listing has a check-in reliability score (verified success rate over the last 90 days), shown to the host and used in ranking.
- **Low setup cost.** Hosts set the plan once per listing; reservation-level confirmation is one tap, or zero for integrated locks. Professional operators can bulk-configure via the API and channel managers.

### Pillar 2: Live Arrival (make arrival a shared, real-time state)

**Live Arrival** is a status shared by guest, host and Airbnb from the morning of check-in until the guest confirms they are inside.

| Status | Meaning | How it is set |
|---|---|---|
| `scheduled` | Arrival day, plan confirmed | System, from plan state |
| `on_the_way` | Guest has started travelling to the property | Guest tap, or opt-in location sharing within 30 km, or flight tracking for linked flights |
| `delayed` | ETA moved by more than 30 minutes | Flight status or guest update; host notified automatically |
| `arriving` | Guest within 500 m or within 15 minutes of ETA | Opt-in location, or guest tap "I am here" |
| `inside` | Guest has entered | Smart lock entry event matched to the reservation code, or guest tap "I am in" |
| `trouble` | Guest cannot get in | Guest tap "I cannot get in", or no `inside` 30 minutes after `arriving` |
| `rescued` | Guest is inside the original or a fallback property after trouble | System, from rescue outcome |

**Principles:**

- **Arrival time becomes a contract, not a guess.** The guest sets an ETA the day before (prefilled from linked flight or past behaviour); changes notify the host automatically. Hosts see a single "Today's arrivals" board across listings.
- **Location is opt-in and short-lived.** Location sharing is off by default, only active on arrival day within 30 km of the property, and stops at `inside` or after 6 hours. Hosts never see a precise location, only status and ETA.
- **Silence is not success.** A stay is only marked `inside` by an entry event or a guest confirmation. If neither arrives, the guest gets a gentle "Did you get in okay?" prompt 30 minutes after `arriving`; no response after a further 30 minutes is logged as `unconfirmed`, not as success.
- **Guest has one big button.** From `arriving` onward, the trip page shows a single primary action: "I cannot get in". This replaces typing a message into a thread and waiting.

### Pillar 3: Time-Boxed Rescue (automatic escalation with a fallback held in advance)

The **Rescue** replaces the support queue with a timed escalation ladder that starts the moment Live Arrival enters `trouble`.

| Time since `trouble` | Step | Owner |
|---|---|---|
| 0 min | Guest sees verified backup instructions (alternate code from lock API, photo guide, common fixes for this lock model); host and arrival-window contact get an urgent push and automated phone call | System |
| 0 min | Airbnb attempts a **remote unlock or fresh code** on integrated smart locks | System via lock provider |
| 5 min | If no host response, a **Rescue agent** (human or AI-first with human handoff) joins the guest in a priority channel with full context: plan, lock telemetry, ETA, messages | Community Support - arrival desk |
| 10 min | If guest is still not inside, Rescue offers the **pre-held fallback stay** with one tap; fallback is paid from escrow, guest pays nothing extra | System plus Rescue agent |
| 20 min | If guest prefers to wait, Rescue keeps trying the host; fallback hold extended to 60 minutes | Rescue agent |
| Resolution | `rescued` (original or fallback); original reservation refunded or partially refunded per AirCover; host outcome recorded | System |

**Fallback holds:**

- For arrivals after 8 pm local time, arrivals on high-risk listings (low check-in reliability score, recently changed plan, unconfirmed plan), and families with children, Airbnb places a **soft hold** on 1 to 3 comparable nearby options (Instant Book homes with high check-in reliability, or partner hotels) 2 hours before ETA.
- A soft hold is free to the guest and releases automatically at `inside`. Hold costs are funded from service fee and recovered from the host where the host caused the failure.
- The goal is that by minute 10 the guest is choosing between two ready options, not waiting while support searches a near-empty midnight market.

**Host accountability:**

- Failures are classified: `host_caused` (wrong code, unconfirmed plan, unreachable contact), `guest_caused` (wrong address, late beyond window without update), `device_failure` (lock offline, battery dead), `third_party` (building door, lost key at front desk).
- `host_caused` failures count against the listing's check-in reliability score and trigger AirCover cost recovery. `device_failure` counts at reduced weight, since hosts chose the device. `guest_caused` and `third_party` do not count against the host.
- A host can dispute a classification within 72 hours with evidence (lock logs, messages).

---

## 6) Data models

### `CheckinPlan`

```json
{
  "plan_id": "cip_7Rk2pQ",
  "listing_id": "l_552901",
  "method": "smart_lock | keypad | lockbox | in_person | front_desk",
  "verification_depth": "verified | host_confirmed",
  "lock": { "provider": "provider_a", "device_id": "dev_99812", "code_policy": "per_reservation", "integration_status": "connected" },
  "steps": [
    { "order": 1, "title": "Building entrance", "photo_id": "ph_1101", "note": "Blue door next to the bakery" },
    { "order": 2, "title": "Apartment door, 3rd floor", "photo_id": "ph_1102", "note": "Keypad is to the right" }
  ],
  "arrival_contacts": [
    { "user_id": "h_cohost_22", "role": "cohost", "phone_verified": true, "covers_local_hours": "00:00-24:00", "target_answer_min": 5 }
  ],
  "wifi": { "network": "string", "password_ref": "secret_ref_88" },
  "parking": "Street parking, free after 7 pm",
  "last_host_review": "2026-12-01T10:00:00Z",
  "reliability_score_90d": 0.991,
  "status": "active | needs_update | suspended"
}
```

### `ArrivalSession`

```json
{
  "arrival_id": "arr_3Hm8xB",
  "reservation_id": "r_HM3K92",
  "listing_id": "l_552901",
  "plan_id": "cip_7Rk2pQ",
  "checkin_date": "2027-04-10",
  "guest_eta_local": "2027-04-10T23:30:00",
  "eta_source": "linked_flight | guest_set | default_window",
  "status": "scheduled | on_the_way | delayed | arriving | inside | trouble | rescued | unconfirmed",
  "status_history": [
    { "status": "scheduled", "at": "2027-04-10T06:00:00Z" },
    { "status": "delayed", "at": "2027-04-10T19:10:00Z", "eta_delta_min": 75 }
  ],
  "plan_confirmation": { "state": "verified | host_confirmed | pending | failed", "at": "2027-04-10T17:30:00Z" },
  "location_sharing": "off | active | stopped",
  "risk_tier": "low | elevated | high",
  "fallback_hold_ids": ["fh_12a", "fh_12b"],
  "rescue_id": null
}
```

### `RescueCase`

```json
{
  "rescue_id": "rsc_5Pq1zT",
  "arrival_id": "arr_3Hm8xB",
  "trigger": "guest_button | no_entry_timeout | lock_offline_at_arrival",
  "opened_at": "2027-04-10T23:52:00Z",
  "steps": [
    { "step": "backup_instructions_shown", "at": "2027-04-10T23:52:05Z" },
    { "step": "remote_code_attempted", "at": "2027-04-10T23:52:10Z", "result": "lock_offline" },
    { "step": "host_called", "at": "2027-04-10T23:52:15Z", "result": "no_answer" },
    { "step": "agent_joined", "at": "2027-04-10T23:57:00Z", "agent_type": "human" },
    { "step": "fallback_offered", "at": "2027-04-11T00:02:00Z", "options": 2 },
    { "step": "fallback_accepted", "at": "2027-04-11T00:03:30Z", "fallback_hold_id": "fh_12a" }
  ],
  "outcome": "entered_original | moved_to_fallback | guest_self_resolved | abandoned",
  "time_to_door_min": 19,
  "fault_class": "host_caused | guest_caused | device_failure | third_party | undetermined",
  "aircover_action": { "type": "full_refund_and_fallback_paid", "host_recovery_usd": 180.00 },
  "closed_at": "2027-04-11T09:00:00Z"
}
```

### `FallbackHold`

```json
{
  "hold_id": "fh_12a",
  "arrival_id": "arr_3Hm8xB",
  "inventory_type": "airbnb_listing | partner_hotel",
  "inventory_ref": "l_610044",
  "distance_km": 1.2,
  "comparable_score": 0.86,
  "hold_starts": "2027-04-10T21:30:00Z",
  "hold_expires": "2027-04-11T01:00:00Z",
  "max_cost_usd": 260.00,
  "status": "held | released | converted | expired"
}
```

---

## 7) API contracts

Internal contracts between guest and host clients, the Check-in Plan service, the Arrival service, the Rescue service, lock provider adapters and AirCover.

### PUT /v1/listings/{listing_id}/checkin-plan

Creates or updates a listing's Check-in Plan.

```json
// Request
{
  "method": "smart_lock",
  "lock": { "provider": "provider_a", "device_id": "dev_99812", "code_policy": "per_reservation" },
  "steps": [{ "order": 1, "title": "Building entrance", "photo_id": "ph_1101" }],
  "arrival_contacts": [{ "user_id": "h_cohost_22", "covers_local_hours": "00:00-24:00" }]
}

// Response 200
{ "plan_id": "cip_7Rk2pQ", "verification_depth": "verified", "status": "active", "warnings": [] }

// Response 422 - plan incomplete
{ "error": "plan_incomplete", "missing": ["arrival_contacts", "step_photo"] }
```

### POST /v1/reservations/{reservation_id}/checkin-confirmation

Host one-tap confirmation for non-integrated methods. For integrated locks the system calls the equivalent internally.

```json
// Request
{ "plan_id": "cip_7Rk2pQ", "code_confirmed": true, "photo_id": "ph_2203", "contact_user_id": "h_cohost_22" }

// Response 200
{ "arrival_id": "arr_3Hm8xB", "plan_confirmation": "host_confirmed", "guest_details_released": true }
```

### PATCH /v1/arrivals/{arrival_id}

Guest status and ETA updates.

```json
// Request
{ "status": "on_the_way", "guest_eta_local": "2027-04-10T23:30:00", "location_sharing": "active" }

// Response 200
{ "arrival_id": "arr_3Hm8xB", "status": "on_the_way", "host_notified": true }
```

### POST /v1/arrivals/{arrival_id}/trouble

The "I cannot get in" button. Idempotent per arrival.

```json
// Request
{ "reason": "code_not_working | cannot_find_property | lockbox_empty | host_not_present | other", "note": "Keypad flashes red" }

// Response 201
{
  "rescue_id": "rsc_5Pq1zT",
  "backup_instructions": [{ "type": "fresh_code", "status": "attempting" }, { "type": "photo_guide", "url_ref": "guide_77" }],
  "agent_eta_min": 5,
  "fallback_available": true,
  "fallback_offer_at": "2027-04-11T00:02:00Z"
}

// Response 200 - rescue already open
{ "rescue_id": "rsc_5Pq1zT", "status": "open" }
```

### POST /v1/rescues/{rescue_id}/fallback/accept

```json
// Request
{ "hold_id": "fh_12a" }

// Response 200
{ "new_reservation_id": "r_FB9921", "address_released": true, "guest_charge_usd": 0.00, "original_reservation_action": "refund_pending" }

// Response 409 - hold expired
{ "error": "hold_expired", "alternatives": ["fh_12b"] }
```

### GET /v1/hosts/me/arrivals?date=today

Host "Today's arrivals" board: one row per arrival with status, ETA, plan confirmation state and any open rescue.

---

## 8) Core loops

### Loop D (updated) - Issue at arrival -> Timed rescue -> Resolution -> Ranking

```
Guest arrives; Live Arrival is "arriving" ->
Door does not open; guest taps "I cannot get in" (or 30 min pass with no entry) ->
Backup instructions and remote code in seconds; host called automatically ->
Rescue agent at 5 min; pre-held fallback offered at 10 min ->
Guest inside original or fallback; fault classified ->
Check-in reliability score updates; ranking and host cost recovery follow
```

**Reinforcement:** The rescue protects the guest's trust at the moment it is most at risk, and the classified outcome feeds the ranking model, so unreliable check-in setups lose visibility before the next guest books them. This closes the gap the teardown names: "a host who causes a failed check-in may still receive a 4-star review and keep their badge".

**Loop metric:** Median time-to-door for guests in `trouble`; share of rescues resolved in 10 minutes or less; repeat booking rate within 12 months for rescued guests.

**Key events:** `arrival_trouble_reported`, `rescue_step_completed`, `fallback_accepted`, `rescue_closed`, `checkin_reliability_updated`

### Loop I (new) - Verify -> Arrive -> Confirm -> Reliability -> Rank -> Verify

```
Host sets a Check-in Plan once ->
Before each stay, the plan is verified or host-confirmed ->
Guest arrives with confirmed details; entry confirmed by lock or tap ->
Verified success raises the listing's check-in reliability score ->
Reliable listings rank higher and earn a "Smooth check-in" signal ->
Hosts invest in integrations and accurate plans to keep it
```

**Reinforcement:** Each verified arrival adds a structured, review-independent signal. Hosts are paid back for setup effort in ranking and fewer refunds; guests learn that arrival is a solved problem, which supports the late-arrival and family segments the teardown says Airbnb wins.

**Loop metric:** Share of stays on Verified or Host-confirmed plans; check-in issue rate by verification depth; share of listings with reliability score above 0.98.

**Key events:** `checkin_plan_saved`, `checkin_confirmed`, `arrival_inside`, `checkin_reliability_updated`

---

## 9) Funnel

### Reservation -> Trusted first night

| Stage | Signal | Target |
|---|---|---|
| Eligible | Reservation on a listing in treatment with a Check-in Plan | 100% of treatment reservations |
| Plan confirmed | Verified or host-confirmed 48 hours before arrival | >95% |
| ETA set | Guest sets or confirms an ETA the day before | >70% |
| Arrival tracked | Live Arrival reaches `on_the_way` or `arriving` | >60% |
| Inside confirmed | `inside` via lock event or guest tap within 30 minutes of arriving | >90% of arrivals |
| Trouble | Enters `trouble` | <0.8% of arrivals |
| Rescued fast | `rescued` within 10 minutes of trouble | >70% of trouble cases |
| Trusted first night | No unresolved check-in issue at 24 hours after check-in | >99.5% of stays |

### Power calculation for the primary A/B test

- Primary metric: **check-in issue rate per stay** (share of stays with a guest-reported or detected failure to enter within 30 minutes of arrival). Estimated baseline ~1.5%. Minimum detectable effect -0.4 pp absolute (about 27% relative), alpha 0.05, power 0.8, two-sided.
- For two proportions at 1.5% vs. 1.1%, the required sample is about 12,600 stays per arm.
- **Unit of randomisation: listing**, not reservation, because the Check-in Plan and host behaviour are listing-level and hosts would otherwise see mixed experiences. With about 20 stays per listing over the test window and an intra-listing correlation of ~0.05, the design effect is about 1 + 19 x 0.05 = 1.95, so ~24,600 stays per arm. The plan targets **40,000 stays per arm** (about 2,000 listings per arm) to allow for listings that do not complete setup.
- Stratified by check-in method (smart lock, keypad, lockbox, in-person), host segment (individual, small portfolio, professional) and region. Professional operators' listings are randomised at the **host account** level to avoid one operator running two processes.
- Secondary metric (median time-to-door in `trouble`) is read on all trouble cases pooled across the test; it needs a few hundred trouble cases per arm, reached at about 30,000 stays per arm.
- The test runs **8 weeks** to cover weekday and weekend arrival patterns and at least one high-demand period. 12-month repeat booking is tracked as a long-term holdout readout.

---

## 10) User journeys

### Happy path - Family arrives late in Lisbon, door opens first time

1. Two days before, the trip page shows "Check-in confirmed - smart lock, code ready". The parent links their flight.
2. On arrival day the flight is delayed 75 minutes. Live Arrival moves to `delayed` and the host's "Today's arrivals" board updates; nobody sends a message.
3. Because arrival is after 8 pm with children, Airbnb places a soft hold on two nearby fallback homes. The family never sees this.
4. At 11:35 pm the taxi stops; the trip page shows the photo guide: blue door by the bakery, keypad on the right.
5. The code works; the lock reports an entry event at 11:41 pm; status moves to `inside`. Holds release.

**Value delivered:** A late, tired arrival with children that felt as safe as a hotel desk.

**Key events:** `checkin_confirmed`, `arrival_status_changed`, `fallback_hold_placed`, `arrival_inside`, `fallback_hold_released`

### Happy path - Professional operator runs 40 arrivals on a Saturday

1. The operator connects their lock provider once; every listing's plan becomes Verified, with per-reservation codes generated automatically.
2. Saturday morning the "Today's arrivals" board shows 40 arrivals; two flagged "lock battery low" 6 hours before ETA.
3. The cleaner replaces both batteries; the flags clear.
4. One guest taps "I cannot get in" at 10 pm; the system pushes a fresh code via the lock API; guest is inside 3 minutes later. No support case, no refund.

**Value delivered:** Arrivals across a portfolio without a human awake at 3 am, and an operational warning before a guest is stuck.

### Happy path - First-time guest with an in-person handover

1. A first-time guest books a private room; check-in is in person. The host confirms availability for an 8 to 9 pm window the day before.
2. The guest's train is delayed; they update the ETA to 9:45 pm. The host gets the update and replies "No problem".
3. The guest taps "I am in" after meeting the host.

**Value delivered:** No anxious "are you still there?" messages; the host does not wait around.

### Edge case 1 - The teardown's midnight lock failure, now with Rescue

**Scenario:** A couple arrives at 11:40 pm. The smart lock is offline (Wi-Fi bridge failed). The host is a remote operator; it is 3 am for them.

**Flow with Verified Arrival:**
1. At 6 hours before ETA the lock reported online, so the plan stayed Verified. At 11:20 pm the lock went offline; the Arrival service flagged `lock_offline_at_arrival` and pre-opened a watch.
2. At 11:44 pm the guest taps "I cannot get in". Remote code fails (offline). The host and on-call co-host are called automatically; no answer.
3. At 11:49 pm a Rescue agent joins with full context; tries the building's backup lockbox from the plan notes. No backup.
4. At 11:54 pm the guest gets two pre-held fallback homes 1.2 km and 2 km away; picks one; address released; paid from escrow.
5. Time-to-door: 19 minutes. Fault class: `device_failure`. Host recovery at reduced weight; the operator is prompted to add a mechanical backup.

**PM implication:** The teardown's 45-minute ordeal and off-platform hotel booking become a 19-minute on-platform recovery. The metric that moved is time-to-door, and the guest stays an Airbnb guest.

### Edge case 2 - Host does not confirm a lockbox plan

**Scenario:** A small host with a lockbox listing is travelling and ignores the 48-hour confirmation prompt.

**Flow:** At 24 hours the host and co-host get a second nudge. At 12 hours the guest sees "The host has not confirmed check-in details yet. We are on it." and a support watch opens. At 6 hours a support agent calls the host. If still unconfirmed at 3 hours, Airbnb offers the guest a free switch to a comparable listing or the option to keep the booking with a fallback hold.

**PM implication:** The failure is caught 12 hours before arrival instead of at the door. The guest gets a choice made in daylight, not at midnight.

### Edge case 3 - Guest goes to the wrong address

**Scenario:** A guest navigates to the building next door and taps "I cannot get in".

**Mitigation:** Backup instructions include a photo of the correct entrance and a map pin. If opt-in location shows the guest more than 150 m from the property, the first suggestion is "You may be at the wrong building" with walking directions. Fault class is `guest_caused` if resolved this way; it does not count against the host.

### Edge case 4 - Guest arrives and does not confirm entry

**Scenario:** A guest gets in without trouble but never taps "I am in"; the keypad is not integrated.

**Mitigation:** A single prompt 30 minutes after `arriving`, then status `unconfirmed`. Unconfirmed stays are not treated as failures, are excluded from reliability scoring, and are reported separately so the team can tune prompts. No repeated nagging.

### Edge case 5 - Location privacy concern

**Scenario:** A guest does not want a host to see where they are.

**Mitigation:** Location sharing is opt-in, arrival-day only, within 30 km, and stops at `inside` or after 6 hours. Hosts see only status and ETA, never coordinates. All Live Arrival functions work without location via manual taps and flight tracking.

### Edge case 6 - Host disputes a host-caused classification

**Scenario:** A host is charged for a failed arrival they believe was the guest's fault (guest used an old code from a previous stay).

**Mitigation:** 72-hour dispute window with lock logs and messages attached automatically. Per-reservation codes on integrated locks make this class of dispute rare. Dispute outcome adjusts the reliability score and cost recovery retroactively.

---

## 11) Requirements with acceptance criteria

### Req 1 - Check-in Plan

| ID | Requirement | Priority | Acceptance criteria | Testability |
|---|---|---|---|---|
| 1.1 | Hosts can create a structured Check-in Plan for all five methods on iOS, Android, web and the host API | P0 | Plan save succeeds for each method; validation rejects plans missing required fields | API contract and UI tests |
| 1.2 | Integrated smart lock plans generate or confirm a per-reservation code 72h and 6h before arrival | P0 | 99.5% of integrated reservations have an active code confirmed at 6h | `checkin_confirmed` with `verification_depth=verified` |
| 1.3 | Non-integrated plans require a host one-tap confirmation 48h before arrival | P0 | Prompt delivered to host and all co-hosts for 100% of eligible reservations | Notification delivery logs |
| 1.4 | Guest access details are released only after verification or confirmation | P0 | Zero reservations with access details shown while `plan_confirmation=pending` | Server reconciliation job |
| 1.5 | Unconfirmed plan at 12h triggers guest notice and support watch | P0 | Watch opened for 100% of reservations unconfirmed at T-12h | Rescue service audit |
| 1.6 | Every plan has an arrival-window contact with a verified phone | P0 | Plan cannot be activated without one | Validation test |
| 1.7 | Hosts can bulk-configure plans via API and channel managers | P1 | Partner API supports plan create, update and confirmation | Partner integration test |

### Req 2 - Live Arrival

| ID | Requirement | Priority | Acceptance criteria | Testability |
|---|---|---|---|---|
| 2.1 | Live Arrival status visible to guest, host and support on arrival day | P0 | Status renders on trip page, host board and support console within 10 seconds of change | End-to-end latency test |
| 2.2 | ETA changes over 30 minutes notify the host automatically | P0 | Host notified for 99% of qualifying changes within 2 minutes | `arrival_status_changed` and notification logs |
| 2.3 | Smart lock entry events mark `inside` automatically | P0 | Entry event to `inside` P95 under 60 seconds | Lock adapter telemetry |
| 2.4 | Location sharing is opt-in, arrival-day only, within 30 km, and stops at `inside` or 6h | P0 | Zero location samples stored outside those bounds | Privacy audit job |
| 2.5 | Hosts never receive precise guest coordinates | P0 | Zero coordinate fields in host-facing API payloads | API contract tests |
| 2.6 | "I cannot get in" is the primary action on the trip page from `arriving` onward | P0 | Button visible for 100% of arrivals in `arriving` | UI automation |

### Req 3 - Time-Boxed Rescue

| ID | Requirement | Priority | Acceptance criteria | Testability |
|---|---|---|---|---|
| 3.1 | Trouble triggers backup instructions, remote code attempt and host call within 15 seconds | P0 | P95 under 15 seconds | `rescue_step_completed` timestamps |
| 3.2 | A Rescue agent joins within 5 minutes if the guest is not inside | P0 | P90 agent join under 5 minutes, 24/7, in top 20 markets | Support SLO dashboard |
| 3.3 | Fallback options offered within 10 minutes of trouble when available | P0 | P90 under 10 minutes for arrivals with holds | `fallback_offered` timestamps |
| 3.4 | Soft holds placed for high-risk and late arrivals 2h before ETA | P1 | Holds present for 95% of qualifying arrivals | `fallback_hold_placed` audit |
| 3.5 | Guest pays nothing extra for an accepted fallback | P0 | Zero guest charges on fallback reservations created by Rescue | Payments reconciliation |
| 3.6 | Every rescue is classified with a fault class within 24h | P0 | 100% of closed rescues have `fault_class`; under 10% `undetermined` | Rescue service audit |
| 3.7 | Hosts can dispute classification within 72h with auto-attached evidence | P1 | Dispute flow live; P90 decision within 5 days | Dispute dashboard |
| 3.8 | Rescue flow works in degraded mode (lock provider down, messaging down) | P0 | Guest can still reach an agent by phone; fallback flow independent of lock APIs | Game-day test |

### Req 4 - Ranking and reliability

| ID | Requirement | Priority | Acceptance criteria | Testability |
|---|---|---|---|---|
| 4.1 | Listing check-in reliability score computed daily over 90 days from classified outcomes | P0 | Score present for all listings with 5+ tracked arrivals | Batch job test |
| 4.2 | Score is a ranking feature; bottom decile loses visibility within one ranking cycle | P1 | Offline ranking evaluation shows score contributes; online test in E4 | Ranking experiment |
| 4.3 | Hosts see their score, its drivers and how to improve it | P1 | Host dashboard module live with per-failure breakdown | UI tests |

---

## 12) Event schemas

### `checkin_plan_saved`

```json
{
  "event": "checkin_plan_saved",
  "properties": {
    "listing_id": "string",
    "host_id": "string",
    "plan_id": "string",
    "method": "string - smart_lock | keypad | lockbox | in_person | front_desk",
    "verification_depth": "string - verified | host_confirmed",
    "step_count": "integer",
    "arrival_contacts_count": "integer",
    "host_segment": "string - individual | small_portfolio | professional",
    "source": "string - app | web | api | channel_manager"
  }
}
```

### `checkin_confirmed`

```json
{
  "event": "checkin_confirmed",
  "properties": {
    "reservation_id": "string",
    "arrival_id": "string",
    "verification_depth": "string",
    "confirmed_by": "string - system_lock_api | host | cohost | support",
    "hours_before_arrival": "number",
    "lock_battery_pct": "integer or null"
  }
}
```

### `arrival_status_changed`

```json
{
  "event": "arrival_status_changed",
  "properties": {
    "arrival_id": "string",
    "reservation_id": "string",
    "from_status": "string",
    "to_status": "string",
    "source": "string - guest_tap | location | flight_status | lock_event | timeout | system",
    "eta_delta_min": "integer or null",
    "local_time": "string - HH:MM",
    "risk_tier": "string - low | elevated | high"
  }
}
```

### `arrival_trouble_reported`

```json
{
  "event": "arrival_trouble_reported",
  "properties": {
    "arrival_id": "string",
    "rescue_id": "string",
    "trigger": "string - guest_button | no_entry_timeout | lock_offline_at_arrival",
    "reason": "string - code_not_working | cannot_find_property | lockbox_empty | host_not_present | other",
    "method": "string",
    "local_time": "string - HH:MM",
    "fallback_holds_available": "integer",
    "party_has_children": "boolean"
  }
}
```

### `rescue_closed`

```json
{
  "event": "rescue_closed",
  "properties": {
    "rescue_id": "string",
    "outcome": "string - entered_original | moved_to_fallback | guest_self_resolved | abandoned",
    "time_to_door_min": "integer or null",
    "agent_joined": "boolean",
    "host_responded_min": "integer or null",
    "fault_class": "string - host_caused | guest_caused | device_failure | third_party | undetermined",
    "aircover_cost_usd": "number",
    "host_recovery_usd": "number"
  }
}
```

### `fallback_hold_placed`

```json
{
  "event": "fallback_hold_placed",
  "properties": {
    "arrival_id": "string",
    "hold_id": "string",
    "inventory_type": "string - airbnb_listing | partner_hotel",
    "reason": "string - late_arrival | high_risk_listing | unconfirmed_plan | family",
    "comparable_score": "number - 0 to 1",
    "max_cost_usd": "number"
  }
}
```

The ratio of `fallback_hold_placed` to `fallback_accepted` is the main cost-efficiency signal for holds; a ratio above the budget threshold triggers a tightening of hold eligibility.

---

## 13) Success metrics

### North Star

**Nights stayed with no unresolved issue (trusted nights)** - the teardown's proposed North Star. Verified Arrival targets its most common failure point, the first night.

### Feature-level primary metric

**Check-in issue rate per stay** for the A/B test, and **median time-to-door for guests in trouble** as the defining user outcome.

### Input metrics

| Metric | Estimated baseline | Target (6 months post-GA) | Instrumentation |
|---|---|---|---|
| Check-in issue rate per stay | ~1.5% | <0.8% | `arrival_trouble_reported` / stays |
| Median time-to-door in trouble | ~40 minutes | <10 minutes | `rescue_closed.time_to_door_min` |
| Stays with check-in confirmed 48h before arrival | ~80% (estimate) | >95% | `checkin_confirmed` |
| Share of self check-in listings on integrated locks | ~25% (estimate) | >45% | `checkin_plan_saved.method` |
| Arrivals with confirmed `inside` | Not measurable today | >90% | `arrival_status_changed` |
| Support contacts per 1,000 stays tagged check-in | Baseline from support data | -30% | Support case tagging |
| 12-month repeat rate, guests who hit trouble | ~25% (estimate) | +8 pp vs. control | Long-term holdout |

### Guardrail metrics

| Metric | Threshold | Window | Risk if breached |
|---|---|---|---|
| Host churn among listings in treatment | No rise above 1 pp vs. control (teardown guardrail) | 90-day | Setup burden or penalties push supply away |
| Listing deactivation within 14 days of plan prompt | No rise vs. control | 14-day | Hosts quit rather than configure |
| Instant Book share in treatment | No drop | 28-day | Hosts switch to Request to Book to regain control |
| Fallback hold cost per 1,000 stays | Within budget cap | Monthly | Holds become uneconomic |
| False `trouble` timeouts (guest was inside) | <0.5% of arrivals | 14-day | Annoys guests and wastes agent time |
| Location opt-in complaints and privacy tickets | No rise | 28-day | Erodes guest trust |
| Host dispute rate on fault class | <15% of host-caused classifications | 30-day | Classification unfair to hosts |

---

## 14) Experiment plan

| Experiment | Hypothesis | Arms | Primary metric | Decision rule |
|---|---|---|---|---|
| E1: Check-in Plan and confirmation | Structured, verified plans reduce check-in failures | Control (today) vs. Check-in Plan with confirmation and gated details | Check-in issue rate per stay | Ship if -0.3 pp or better and host churn guardrail holds |
| E2: Live Arrival | Shared arrival status and automatic ETA updates reduce host-unreachable failures | E1 winner vs. E1 plus Live Arrival | Share of issues with reason `host_not_present` | Ship if -25% relative and false-timeout rate under 0.5% |
| E3: Time-Boxed Rescue | Timed escalation with pre-held fallbacks cuts time-to-door | E2 winner vs. E2 plus Rescue | Median time-to-door in trouble | Ship if under 15 minutes and fallback cost within cap |
| E4: Reliability in ranking | Ranking on check-in reliability lowers issue rate across the marketplace | E3 winner vs. E3 plus ranking feature | Marketplace check-in issue rate; booking conversion guardrail | Ship if issue rate falls with conversion within -0.1 pp |
| E5: Hold eligibility tuning | Narrower hold rules keep most of the benefit at lower cost | Broad holds vs. risk-model holds | Hold cost per rescued guest | Choose the arm with lower cost where time-to-door differs by under 2 minutes |

Experiments are sequenced so the host-facing burden (E1) is tested first, because host churn is the riskiest assumption; each later pillar's lift is measured on top of the previous winner. A 5% long-term holdout without Verified Arrival is kept for 12 months to read repeat booking.

---

## 15) UX copy

**Host plan setup header:**
"Set up check-in once. We will confirm it before every guest arrives."

**Host confirmation prompt (48h):**
"Lena arrives Saturday around 9 pm. Is the lockbox code still 4821? Confirm in one tap."
Buttons: "Confirmed" / "Update code"

**Guest trip page (verified):**
"Check-in confirmed - smart lock. Your code will appear here on arrival day."

**Guest trip page (pending):**
"Check-in details will be confirmed by Friday 9 pm. We will let you know if anything changes."

**ETA prompt (day before):**
"When will you arrive? We will keep your host updated so you do not have to."

**Arriving state:**
"You are almost there. Follow the photo steps below."
Primary button: "I cannot get in"

**Trouble - first screen:**
"We are on it. Trying a fresh code now and calling your host. Someone from Airbnb will join you within 5 minutes if you are not in."

**Fallback offer:**
"Still not in? Here are two places ready for you tonight, 1.2 km and 2 km away. Airbnb covers the cost."
Buttons: "Go to this one" / "Keep waiting for the host"

**Inside confirmation prompt:**
"Did you get in okay?"
Buttons: "Yes, I am in" / "No, I need help"

**Host - classification notice:**
"Last night's check-in did not go as planned: the lock was offline. This counts toward your check-in reliability at reduced weight. Add a backup key to protect future guests."

---

## 16) Rollout plan

| Phase | Audience | Scope | Launch gate | Kill switch |
|---|---|---|---|---|
| 0 - Lock integrations and plan beta | 500 professional operators in 5 markets; internal Rescue desk | Check-in Plan for smart lock and keypad; per-reservation codes | Code confirmation success 99.5% at T-6h; host NPS on setup not below baseline | Lock adapter error rate above 2% disables auto-verification per provider |
| 1 - E1 | 10% of listings in 10 markets, stratified by method and host segment | Plans for all methods; confirmation; gated details | Host churn within 1 pp; plan completion over 70% | Host deactivation up more than 1 pp for 7 days pauses new prompts |
| 2 - E2 | Same markets, E1 treatment | Live Arrival, ETA, opt-in location | False-timeout rate under 0.5%; privacy audit clean | Location feature flag off globally on any privacy incident |
| 3 - E3 | Top 20 markets with 24/7 Rescue desk coverage | Time-Boxed Rescue, soft holds, fault classification | P90 agent join under 5 minutes; hold cost within cap | Hold cost above cap for 3 days narrows hold eligibility to high-risk only |
| 4 - E4 and GA | All markets with Rescue coverage | Reliability score in ranking; host dashboard | Booking conversion within -0.1 pp | Ranking feature weight set to zero by flag |

Each pillar has an independent server-side flag. Live Arrival and Rescue work without location; Rescue works without lock integrations; ranking can be switched off without affecting arrival flows.

---

## 17) Risks and trade-offs

| Risk / trade-off | Choice in this PRD | Cost | Mitigation |
|---|---|---|---|
| Host flexibility vs. guest certainty | Require a structured plan and pre-arrival confirmation | Setup effort; individual hosts may resent it | One-time setup; one-tap confirmation; zero-touch for integrated locks; ranking reward; E1 host churn gate |
| Verification depth vs. coverage | Accept host-confirmed methods alongside verified locks | Host-confirmed plans can still be wrong | Recent photo requirement; reliability score by method; nudges toward integration |
| Fallback holds vs. cost | Soft holds only for high-risk and late arrivals | Hold cost; partner hotel contracts | Risk model eligibility (E5); host cost recovery for host-caused failures |
| Speed vs. accuracy of fault classification | Classify within 24h from telemetry and messages | Some unfair classifications | Device failures at reduced weight; 72h dispute with auto-evidence |
| Location data vs. privacy | Opt-in, arrival-day only, no coordinates to hosts | Lower status accuracy for guests who decline | Manual taps and flight tracking as full alternatives |
| Automated rescue vs. human judgement | AI-first with human agent by minute 5 | Agent staffing at night across time zones | Arrival desk staffed by follow-the-sun model; AI handles first-line steps |
| Ranking penalty vs. supply | Bottom decile loses visibility | Some hosts lose bookings | Hosts see score drivers and fixes; minimum arrivals before scoring |
| Lock vendor dependency | Integrate with major lock providers via adapters | Vendor outages become Airbnb outages | Degraded mode skips remote unlock and goes straight to agent and fallback |

---

## 18) Open questions

1. **Should Verified Arrival become a requirement for Guest favourite status?** It would make the badge mean "this place reliably lets you in", but it would remove the badge from some well-reviewed in-person hosts. Recommendation: make check-in reliability a requirement, not the method, and test in E4.
2. **Who pays for fallback holds when the cause is undetermined?** Funding from service fee is simple but may not scale; splitting with hosts may feel unfair. What share of rescues will be `undetermined` in practice?
3. **Should guests see a listing's check-in reliability?** A "Smooth check-in" signal could help families and late arrivals choose, but it adds another badge and could penalise new listings with few arrivals.
4. **Can partner hotels be fallback inventory at scale?** Hotels have front desks at midnight, which solves thin home supply, but sending Airbnb guests to hotels may strengthen the competitor the teardown names.
5. **How far should AI agents go in the rescue?** An AI agent can try codes, call hosts and offer fallbacks in seconds; is a human always required before moving a guest to a fallback, or only when the guest asks?
6. **Should verified check-in outcomes replace the check-in review sub-score?** A structured outcome is more honest than a social rating, but guests still value saying how the arrival felt (welcome, clarity). Should the sub-score be kept, weighted down, or merged?

---

*All metrics are directional estimates based on publicly observable product behaviour and the source teardown, not internal Airbnb data.*
