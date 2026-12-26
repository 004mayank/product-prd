# PRD: Duolingo Skill Check-ins - Honest Proficiency, Skill Gap Plans and Real-World Readiness

**Product:** Duolingo (Language courses - Path, Practice Hub, Duolingo Score and Max AI surfaces)
**Author:** Mayank Malviya
**Version:** v1 - Full PRD
**Source teardown:** https://github.com/004mayank/product-teardowns/blob/main/duolingo-teardown.md

---

## Version history

| Version | Key additions |
|---|---|
| v1 | Problem statement, goals and non-goals, personas, teardown insights, three solution pillars, data models, API contracts, core loops, funnel with power calculation, user journeys, requirements with acceptance criteria, event schemas, success metrics, experiment plan, UX copy, rollout plan, risks, open questions |

---

## Context

The teardown's thesis is that Duolingo treats learning "as a habit-formation problem first and a pedagogy problem second", and that the habit machine works. It also names the cost of that ordering: "the engine optimises for the thing it can measure (daily return) rather than the thing the learner actually hired it for (being able to hold a conversation)."

Edge case 1 makes the failure concrete. A user with a 400-day French streak, in Section 4 of the course, freezes in a Paris cafe. They understand almost nothing at native speed and cannot form sentences beyond set phrases. Most of their practice was recognition (tap the words, choose the translation), listening used slow, clean TTS audio, months of streak protection used easy practice lessons, and the Duolingo Score suggested roughly B1. The user concludes "Duolingo does not work" and churns, often loudly on social media.

The teardown's verdict on that journey: "The product has no feedback loop that tells a learner, before the real-world test, that their speaking and listening lag behind their streak." The activation section calls the same thing the hidden cliff between "habit formed" and "learning felt": a user can be fully activated by every engagement metric "while never having produced an unprompted sentence", and the cliff "never shows up in the activation dashboard."

This PRD specifies **Skill Check-ins**: a short, recurring, AI-graded measurement of the four skills (speaking, listening to natural audio, writing from scratch, reading), a visible **Skill Profile** that shows each skill separately instead of one blended score, and a **Gap Plan** that shifts daily practice toward the weakest skill without breaking the three-minute habit. The goal is to make Duolingo honest about outcomes early, while the learner can still do something about it, rather than letting the real world deliver the verdict.

---

## 1) Problem statement + why now

### The outcome blind spot

Duolingo measures and rewards activity. The learner is told their streak, XP, league rank, section and a single Duolingo Score. None of these separates what the learner can **recognise** from what they can **produce** or **understand at natural speed**, which is where the plateau lives.

| Blind spot | Description | User-visible signal today | Business impact |
|---|---|---|---|
| **Recognition masquerading as ability** | Exercises mostly ask the learner to assemble given words or pick a translation | High accuracy; fast lessons; rising score | Learners overestimate ability; expectations break in the real world |
| **Clean audio vs. natural speech** | Listening uses slow TTS; real speech is faster, accented and overlapping | Listening exercises feel easy | Comprehension cliff on first native conversation; "I understood nothing" posts |
| **Streak protection displacing progress** | Long-streak users protect the number with easy practice lessons | Streak grows; path position stalls | Teardown estimates only ~60% of lessons are on new material |
| **One blended score** | Duolingo Score averages skills into one number roughly mapped to CEFR | A "B1" label the learner trusts | False confidence, then sharp churn when the label is disproven |
| **No plan for the weakest skill** | The linear path offers "one next thing" regardless of which skill lags | Same lesson mix for everyone at the same path node | Goal-driven learners leave for tutors (italki, Preply) or Speak |

The most valuable segment pays the highest price. The teardown sizes **goal-driven learners** (travel, relocation, a partner's family, heritage) at ~25% of MAU, the highest LTV tier and "most likely to pay for Max", with "highest outcome expectations". These are exactly the users who will one day test themselves in a real conversation.

### The cost of today's workaround

Learners who suspect a gap today have to diagnose it themselves. They take an external placement test, book a tutor trial, or try ChatGPT conversation and discover they cannot keep up. Each of those paths leads out of Duolingo. Max subscribers can use Video Call, but nothing tells them they need it, nothing measures whether it is working, and nothing feeds the result back into the path.

### Why now

1. **AI makes production grading cheap enough to run inside a habit app.** The teardown's competitive section names general assistants and Speak as "the biggest long-term threat; conversation is becoming a commodity". The same models that threaten Duolingo can grade free speech and free writing at a cost that fits a monthly check-in for every active learner, which was not true when the path was designed.

2. **The teardown's proposed North Star requires it.** The teardown recommends "weekly active learners who made measurable proficiency progress in the last 30 days". That metric cannot be computed honestly without a per-skill proficiency measure that easy practice cannot inflate.

3. **Max needs a reason that is about outcomes.** The teardown targets Max at >20% of new subscriptions (from ~10%). Explain My Answer, Roleplay and Video Call are features; a measured speaking gap with a plan that uses Video Call is a reason.

4. **Plateau churn is public churn.** Long-streak learners who fail in the real world tell the story on social media, which is Duolingo's main acquisition channel. A product that warned them at day 120 instead of letting them discover it at day 400 turns a viral complaint into a retention save.

---

## 2) Goals / non-goals

### Goals

1. Raise **weekly active learners with measured proficiency progress in the last 30 days** (the teardown North Star) among check-in eligible learners by **+15% relative** within 6 months of GA.
2. Cut **churn within 60 days for learners in Section 3 and above with a 100+ day streak** (the plateau cohort) by **20% relative** versus control.
3. Raise **speaking exercises attempted per active learner per week** from ~6 toward the teardown target of **>10** among check-in users.
4. Raise **share of lessons on new material** among long-streak check-in users from ~60% toward the teardown target of **>70%**.
5. Raise **Max share of new subscriptions** among learners who complete a check-in by **+5 pp**, without a drop in free-tier retention.
6. Narrow the **self-assessment gap**: the share of learners whose post-check-in self-rating ("I could hold a 5-minute conversation") matches their measured speaking band rises from an estimated ~35% to **>60%**.

### Non-goals

- Replacing the Duolingo English Test or issuing a certificate. Check-ins are a learning signal, not a credential, and are labelled as such.
- Rebuilding Birdbrain or the path curriculum. This PRD adds a measurement layer and a practice mix layer on top of the existing path and learner model.
- Removing or redesigning streaks. Streak health is a separate PRD (teardown edge case 2); this PRD only makes sure check-ins count as a streak day and never threaten one.
- Making check-ins mandatory or gating path progress on them. A check-in can suggest; it never blocks a node.
- Math, Music and Chess courses. v1 covers language courses with CEFR-aligned sections.
- Pacing mechanics (hearts and energy). Check-ins never cost hearts, but the broader pacing question is out of scope.

---

## 3) Target users / personas + JTBD

| Persona | Why a check-in matters most | Activation trigger | JTBD |
|---|---|---|---|
| **Goal-driven traveller or relocator** | Has a date and a real conversation waiting; highest cost of false confidence | First Readiness check before a trip date they entered | "Tell me honestly whether I will be able to manage, and what to practise before I go" |
| **Long-streak plateau learner** | 200+ day streak, Section 3+, rising frustration; protects the streak with easy lessons | First Skill Profile showing speaking two bands below reading | "I have done this every day for a year; show me that I am actually improving" |
| **Heritage or partner's-family learner** | Needs speaking and listening with real people far more than reading | First natural-audio listening check that feels like their family talking | "Help me understand my grandparents at normal speed" |
| **Max subscriber not using AI features** | Pays for Video Call but does not know when or why to use it | First Gap Plan that schedules a Video Call as the fix for a measured gap | "Make the features I pay for part of a plan, not a menu" |
| **Casual self-improver** | Low stakes; enjoys progress signals | First "You improved" result on a monthly check-in | "Give me proof my few minutes a day are adding up" |

**Segment priority for rollout:** Long-streak plateau learners and goal-driven learners first (highest churn risk and highest LTV), then Max subscribers, then all learners in Section 2 and above.

---

## 4) Insights from teardown

1. **The funnel measures habit, not outcome.** The teardown's activation cliff: "The funnel measures habit, not outcome, so this cliff never shows up in the activation dashboard." The first job of this PRD is instrumentation: make the outcome cliff visible to the team and to the learner.

2. **Recognition vs. production is a named trade-off with a named alternative.** The trade-offs table lists "Recognition (tap words, multiple choice)" as the current bias, with cost "weak speaking and writing transfer", and the alternative "More free-production exercises graded by AI; speaking-first modes". Check-ins are the measurement half of that alternative; the Gap Plan is the practice half.

3. **The teardown already sketches the solution.** Edge case 1's implication: "periodic check-ins that measure production (speaking and writing from scratch) and comprehension of natural audio, with a plan that shifts practice towards the weakest skill." This PRD specifies exactly that.

4. **The learner model exists but is invisible.** Birdbrain "predicts the probability a learner answers each exercise correctly" and is "the main pedagogical engine and is largely invisible". Check-in results become a new, high-quality label for Birdbrain, and the Skill Profile is the first visible expression of what the model believes, per skill.

5. **"One next thing" is a strength to preserve.** The path's single glowing node "removes the most common reason people do not start". The Gap Plan must not add a menu. It changes the content of the next node, not the number of choices.

6. **The open question is whether honesty retains.** Open question 1 asks whether "showing users an honest proficiency gap [would] increase or reduce retention". This is the central risk of the PRD, so the experiment plan tests the honest Skill Profile against a progress-only framing before the full system ships.

7. **AI conversation is expensive; measurement can be cheap.** Open question 3 flags Video Call serving cost. A 6 to 8 minute monthly check-in costs a small fraction of weekly Video Calls, so the measurement can reach the free tier even if unlimited conversation cannot.

---

## 5) Solution - three pillars

### Pillar 1: Skill Check-ins (measure)

A **Skill Check-in** is a short, adaptive assessment that measures four skills separately and is designed to fit inside the habit, not interrupt it.

| Check-in type | Length | What it measures | Cadence and trigger | Tier |
|---|---|---|---|---|
| **Monthly check-in** | 6 to 8 minutes, 4 short parts | Speaking (free response to a prompt), natural-audio listening, writing from scratch, reading | Offered every 30 days to learners in Section 2+; appears as a special node on the path | Free and paid |
| **Unit check-in** | 2 to 3 minutes | The weakest skill only, on the just-finished unit's material | After every second unit review, if a skill gap is open | Free and paid |
| **Readiness check** | 10 minutes | Speaking and listening in a scenario tied to the learner's goal (ordering food, a work call, a family dinner) | Learner-initiated, or offered 30 and 7 days before a goal date the learner entered | Free once per goal; unlimited on Max |
| **Baseline check** | 5 minutes | All four skills, shortened | Once, when a learner first reaches Section 2 or first enables check-ins | Free and paid |

**Part design (monthly check-in):**

| Part | Task | Grading | Why it resists inflation |
|---|---|---|---|
| Speak | Answer a spoken question in 20 to 40 seconds with no word bank ("Tell me about your weekend") | ASR plus an LLM rubric grader: task completion, range, accuracy, fluency; mapped to a CEFR-aligned band | No given words to assemble; easy practice cannot train it |
| Listen | Two clips of recorded native-speed speech (not TTS) with comprehension questions | Deterministic answer key | Natural audio closes the TTS gap named in the teardown |
| Write | Write 2 to 4 sentences in reply to a message, no word bank | LLM rubric grader with human-calibrated anchors | Production from scratch |
| Read | One short authentic-style text with questions | Deterministic answer key | Anchors the profile against the skill Duolingo already teaches well |

**Behaviour rules:**

- **A check-in counts as a lesson for the streak and earns XP**, so it is never a cost to the habit. It never costs hearts or energy.
- **Check-ins are adaptive.** Each part starts at the learner's current estimated band and moves one band up or down after the first item, so a check-in is never humiliatingly hard or pointlessly easy.
- **Results are bands, not percentages.** Each skill is reported on a 6-band scale aligned with CEFR (Pre-A1 to B2 for v1), with a confidence indicator. Bands avoid false precision from a few minutes of data.
- **Skippable and snoozable.** A learner can skip the speaking part ("I cannot talk right now") and complete it later the same day; the check-in completes without it and the speaking band is marked "not measured this month".
- **Grader confidence gates the result.** If the speaking grader's confidence is below threshold (noisy audio, very short answer), the band is not updated and the learner is asked to retry later, rather than showing a wrong number.
- **Privacy by default.** Audio is used to grade and is deleted after 30 days unless the learner opts in to keep recordings for their own progress playback ("Hear yourself then and now").

### Pillar 2: Skill Profile (show)

A **Skill Profile** replaces the single blended view on the learner's profile and course screen with four skill bars and an honest summary.

**What it shows:**

| Section | Content | User action |
|---|---|---|
| **Four skill bands** | Speaking, Listening, Writing, Reading, each with current band, change since last check-in and confidence | Tap a skill to see examples of what that band can do ("At A2 speaking you can describe your day in simple sentences") |
| **Your gap** | The largest gap between skills, stated plainly ("Your reading is about two levels ahead of your speaking") | "Show me my plan" opens the Gap Plan |
| **Path position vs. skills** | Where the learner is on the path alongside measured bands ("Section 4 content, A2 speaking") | Explains why the path alone does not equal ability |
| **Progress over time** | Band history per skill across check-ins | Optional "Hear yourself then and now" playback for opted-in learners |
| **Goal readiness** | For learners with a goal and date: readiness for that scenario on a 3-step scale (Not yet, Getting there, Ready) | "Take a Readiness check" |

**Principles:**

- **Honest, not harsh.** The profile always pairs a gap with progress ("Your listening went up one band since September") and a concrete next step. A gap is never shown without a plan attached.
- **Duolingo Score stays, but is decomposed.** The existing score remains as the headline for continuity; the Skill Profile shows the four bands underneath it, and the score becomes a weighted function of measured bands rather than path position.
- **Bands are labelled as estimates.** Every band shows "Estimated from your check-ins" and is never presented as a certificate.
- **No public comparison.** Skill bands are private by default and are never used in leagues. Leaderboards on proficiency would recreate the XP-farming problem with higher stakes.

### Pillar 3: Gap Plan (act)

The **Gap Plan** turns a measured gap into a change in daily practice, while keeping "one next thing".

| Mechanism | What it does | Where it shows up |
|---|---|---|
| **Path mix shift** | For the next 14 days, path lessons for this learner draw a higher share of exercises from the weakest skill (for example 40% speaking production instead of ~10%) | Inside normal path lessons; the node looks the same |
| **Gap-focused practice** | When a learner picks practice to protect a streak, the default practice lesson targets the weakest skill instead of the easiest review | Practice Hub default; late-night streak-save practice |
| **Natural audio stories** | Listening gaps unlock recorded native-speed stories and clips placed on the path | Story nodes on the path |
| **AI conversation prescription** | Speaking gaps on Max schedule Video Call or Roleplay sessions as path nodes; on free, one short AI speaking drill per week | Path node "Talk to Lily (5 min)" |
| **Plan check-point** | A unit check-in on the gap skill after 14 days shows whether the plan is working | Unit check-in node |

**Design constraint:** The plan must keep lessons at 3 to 5 minutes and must not raise first-try error rates beyond a set threshold, because harder lessons that cause failure break the habit. The mix shift is capped so that path lesson completion rate stays within 2 pp of control.

**Guardrail on streak protection:** Gap-focused practice must be completable in the same time as today's easiest practice lesson. A learner saving a streak at 11:45 pm gets a 2-minute speaking or listening drill, not a 10-minute task. The streak never depends on doing the hard thing; the default simply nudges toward it.

---

## 6) Data models

### `SkillCheckin`

```json
{
  "checkin_id": "chk_8Fq2mK",
  "user_id": "u_7dQ2mK",
  "course_id": "fr_from_en",
  "checkin_type": "monthly | unit | readiness | baseline",
  "goal_id": "goal_paris_trip",
  "started_at": "2026-12-26T07:40:00Z",
  "completed_at": "2026-12-26T07:47:30Z",
  "parts": [
    { "skill": "speaking", "status": "graded", "item_ids": ["spk_1102"], "band_before": "A2_low", "band_after": "A2_low", "grader_confidence": 0.84 },
    { "skill": "listening", "status": "graded", "item_ids": ["lst_331", "lst_332"], "band_before": "A2_high", "band_after": "B1_low", "grader_confidence": 1.0 },
    { "skill": "writing", "status": "skipped", "item_ids": [], "band_before": "A2_high", "band_after": null, "grader_confidence": null },
    { "skill": "reading", "status": "graded", "item_ids": ["rd_88"], "band_before": "B1_low", "band_after": "B1_low", "grader_confidence": 1.0 }
  ],
  "counted_for_streak": true,
  "xp_earned": 30,
  "rubric_version": "skr-v1",
  "audio_retention": "delete_after_30d | keep_for_progress"
}
```

### `SkillProfile`

```json
{
  "user_id": "u_7dQ2mK",
  "course_id": "fr_from_en",
  "profile_version": 7,
  "bands": {
    "speaking": { "band": "A2_low", "confidence": "medium", "last_measured": "2026-12-26", "trend_90d": 0 },
    "listening": { "band": "B1_low", "confidence": "high", "last_measured": "2026-12-26", "trend_90d": 1 },
    "writing": { "band": "A2_high", "confidence": "medium", "last_measured": "2026-11-25", "trend_90d": 1 },
    "reading": { "band": "B1_low", "confidence": "high", "last_measured": "2026-12-26", "trend_90d": 0 }
  },
  "largest_gap": { "strong_skill": "reading", "weak_skill": "speaking", "band_distance": 2 },
  "path_position": { "section": 4, "unit": 22 },
  "duolingo_score": 54,
  "score_method": "measured_bands_v1"
}
```

### `GapPlan`

```json
{
  "plan_id": "gp_3Lm9xR",
  "user_id": "u_7dQ2mK",
  "course_id": "fr_from_en",
  "target_skill": "speaking",
  "source_checkin_id": "chk_8Fq2mK",
  "starts_on": "2026-12-26",
  "ends_on": "2027-01-09",
  "mix_policy": { "speaking_share": 0.4, "listening_share": 0.2, "other_share": 0.4, "max_mix_shift": 0.3 },
  "prescriptions": [
    { "type": "ai_conversation", "tier": "max", "frequency_per_week": 2, "duration_min": 5 },
    { "type": "speaking_drill", "tier": "free", "frequency_per_week": 1, "duration_min": 2 }
  ],
  "checkpoint": { "type": "unit_checkin", "due_on": "2027-01-09" },
  "status": "active | completed | paused | abandoned"
}
```

### `LearnerGoal`

```json
{
  "goal_id": "goal_paris_trip",
  "user_id": "u_7dQ2mK",
  "course_id": "fr_from_en",
  "scenario": "travel_dining | travel_logistics | work_call | family_conversation | exam",
  "target_date": "2027-03-14",
  "readiness": "not_yet | getting_there | ready",
  "readiness_checks_used": 1,
  "created_at": "2026-12-01T18:00:00Z"
}
```

---

## 7) API contracts

Internal contracts between clients, the check-in service, the grading service, the learner model and the session generator.

### POST /v1/checkins

Starts a check-in and returns the first adaptive item for each part.

```json
// Request
{ "course_id": "fr_from_en", "checkin_type": "monthly", "goal_id": null, "surface": "path_node" }

// Response 201
{
  "checkin_id": "chk_8Fq2mK",
  "parts": [
    { "skill": "speaking", "first_item_id": "spk_1102", "starting_band": "A2_low" },
    { "skill": "listening", "first_item_id": "lst_331", "starting_band": "A2_high" },
    { "skill": "writing", "first_item_id": "wr_440", "starting_band": "A2_high" },
    { "skill": "reading", "first_item_id": "rd_88", "starting_band": "B1_low" }
  ],
  "estimated_minutes": 7,
  "counts_for_streak": true
}

// Response 409 - monthly check-in already completed in the last 25 days
{ "error": "checkin_cooldown", "next_available": "2027-01-20" }
```

### POST /v1/checkins/{checkin_id}/responses

Submits a response. Speaking and writing responses are graded asynchronously; listening and reading synchronously.

```json
// Request (speaking)
{ "item_id": "spk_1102", "skill": "speaking", "audio_upload_id": "aud_5Tn1aC", "duration_ms": 31200 }

// Response 202
{ "grading_job_id": "grd_2Qx9aB", "next_item_id": "spk_1107", "estimated_grade_ms": 2500 }

// Response 422 - audio unusable
{ "error": "audio_unusable", "reason": "too_short | too_noisy | no_speech", "retry_allowed": true }
```

### POST /v1/checkins/{checkin_id}/complete

```json
// Response 200
{
  "checkin_id": "chk_8Fq2mK",
  "profile_version": 7,
  "bands_changed": [{ "skill": "listening", "from": "A2_high", "to": "B1_low" }],
  "pending_grades": [],
  "largest_gap": { "strong_skill": "reading", "weak_skill": "speaking", "band_distance": 2 },
  "gap_plan_offered": true,
  "xp_earned": 30,
  "streak_extended": true
}
```

### GET /v1/me/courses/{course_id}/skill-profile

Returns the Skill Profile view, including band descriptors in the learner's UI language.

### POST /v1/me/gap-plans

```json
// Request
{ "course_id": "fr_from_en", "source_checkin_id": "chk_8Fq2mK", "accept": true }

// Response 201
{ "plan_id": "gp_3Lm9xR", "target_skill": "speaking", "ends_on": "2027-01-09", "first_prescription_node": "node_ai_talk_1" }
```

### GET /v1/sessions/next (existing, extended)

The session generator reads the active `GapPlan.mix_policy` when assembling the next path lesson or default practice lesson. New response field:

```json
{ "session_id": "ses_9aB", "mix_applied": { "plan_id": "gp_3Lm9xR", "speaking_share": 0.4 }, "estimated_minutes": 4 }
```

---

## 8) Core loops

### Loop A (updated) - Reminder -> Lesson -> Streak -> Identity, with an outcome checkpoint

```
Reminder lands at the usual time ->
User opens the app; the path shows one next lesson (now mixed toward the weakest skill) ->
Completes a 3-5 minute lesson; streak extends ->
Every 30 days the next node is a Skill Check-in that also counts for the streak ->
Skill Profile shows measured progress per skill ->
Streak identity is joined by a second identity: "my speaking went up a level"
```

**Reinforcement:** The streak keeps the habit; check-ins give the habit a measurable point. A learner who sees a band rise has a reason to continue that does not depend on loss aversion, which is the reason most likely to survive a broken streak.

**Key events:** `lesson_completed`, `checkin_started`, `checkin_completed`, `skill_band_changed`

### Loop H (new) - Measure -> See the gap -> Practise the gap -> Measure again

```
Monthly check-in measures four skills ->
Skill Profile shows the largest gap, paired with progress ->
Learner accepts a 14-day Gap Plan ->
Path lessons and default practice shift toward the weak skill; Max prescribes AI conversation ->
Unit check-in at day 14 shows whether the gap narrowed ->
Next plan targets the new weakest skill
```

**Reinforcement:** Each turn of the loop produces evidence of progress on the skill that matters most for the learner's real goal, and each turn trains Birdbrain with a high-quality production label. The loop metric is median band gain on the target skill per completed plan.

**Key events:** `skill_profile_viewed`, `gap_plan_accepted`, `gap_plan_prescription_completed`, `gap_plan_checkpoint_completed`

---

## 9) Funnel

### Eligible learner -> Measured progress

| Stage | Signal | Target |
|---|---|---|
| Eligible | Learner in treatment, Section 2+, active in the last 7 days | 100% of treatment cohort |
| Offered | Sees a check-in node on the path within 14 days | >90% |
| Started | Starts a baseline or monthly check-in within 30 days | >45% |
| Completed | Completes at least 3 of 4 parts, including speaking | >70% of starters |
| Viewed profile | Opens the Skill Profile result screen past the first card | >80% of completers |
| Plan accepted | Accepts a Gap Plan | >40% of completers with a gap of 2+ bands |
| Plan completed | Completes the day-14 checkpoint | >50% of plan acceptors |
| Outcome | Target-skill band rises by 1+ at the next monthly check-in | >35% of plan completers |

### Power calculation for the primary A/B test

- Primary metric: 60-day churn rate in the plateau cohort (Section 3+, 100+ day streak at assignment). Estimated baseline ~14% churn within 60 days. Minimum detectable effect -2 pp absolute (about 14% relative), alpha 0.05, power 0.8, two-sided.
- For two proportions at 14% vs. 12%, the required sample is about 4,400 learners per arm. Because only ~45% of treatment learners are expected to start a check-in, the intent-to-treat effect is diluted; the plan targets **25,000 eligible learners per arm** to detect an ITT effect of about -0.9 pp.
- Secondary metric (speaking exercises per learner per week) is continuous and reaches significance at a much smaller sample, so it is read at day 28 as an early signal while churn is read at day 60.
- Unit of randomisation: **user**, stratified by course, section and subscription tier. Family-plan members are randomised independently because they use separate accounts and courses.
- The test runs **60 days** so that every treated learner receives two monthly check-ins and at least one full Gap Plan cycle.

---

## 10) User journeys

### Happy path - Plateau learner finds the gap at day 410, not in Paris

1. A learner with a 410-day French streak opens the app. The next path node is "Monthly check-in - 7 min, counts for your streak".
2. Speak part: "What did you do last weekend?" They manage two short sentences in 30 seconds. Listen part: two native-speed clips from a cafe and a train station.
3. Result screen, first card: "Your listening went up since last month." Second card: "Your reading is about two levels ahead of your speaking. That is common after lots of tap-the-words practice."
4. They tap **Show me my plan**. For 14 days, path lessons include more speaking from scratch; their late-night streak-save practice becomes a 2-minute speaking drill.
5. Day 14 unit check-in: speaking moves from A2 low to A2 high. The Skill Profile shows the change. The learner books the trip with an honest picture of where they are.

**Value delivered:** The exact failure in teardown edge case 1 is surfaced months before the real-world test, with a plan attached.

**Key events:** `checkin_completed`, `skill_band_changed`, `gap_plan_accepted`, `gap_plan_checkpoint_completed`

### Happy path - Traveller with a date runs a Readiness check

1. While setting up, a learner entered "Trip to Mexico, 14 March". 30 days before, the path shows "Readiness check: ordering food and getting around".
2. A 10-minute scenario: order at a market stall, ask for directions, understand a recorded announcement.
3. Result: "Getting there. You can order and ask questions. Native-speed announcements are still hard."
4. Gap Plan prescribes natural-audio stories and two Roleplays per week (Max). Seven days before the trip, a second Readiness check shows "Ready" for dining and "Getting there" for announcements.

**Key events:** `goal_created`, `readiness_check_completed`, `gap_plan_accepted`

### Happy path - Max subscriber turns features into a plan

1. A Max subscriber has opened Video Call once in three months.
2. Their check-in shows speaking as the weakest skill. The Gap Plan places "Talk to Lily (5 min)" as a path node twice a week.
3. Video Call usage rises to 8 sessions in 14 days; speaking band rises one level at the checkpoint.

**Value delivered:** Max's AI features become the fix for a measured problem, which is a better retention reason than a feature list.

### Edge case 1 - Honest result demotivates a long-streak learner

**Scenario:** A learner with a 600-day streak sees speaking at A1 high despite being in Section 5. They feel the past 600 days were wasted.

**Failure pattern:** A blunt gap message lands as a judgement on the learner, not on the practice mix, and the learner quits.

**Mitigation:** The result screen always leads with measured strengths and progress, explains the gap as a property of the practice type ("tap-the-words practice builds reading and vocabulary fast; speaking needs its own practice"), and never shows a band without a concrete next step. The Skill Profile shows path progress and vocabulary size alongside bands. Experiment E1 tests honest framing against progress-only framing before any gap message ships widely, with a guardrail on 14-day churn after a check-in.

### Edge case 2 - Learner cannot speak aloud (commute, office, shared room)

**Scenario:** A learner does most lessons on a crowded train and always taps "Cannot speak now".

**Mitigation:** The speaking part can be deferred within the same day via a reminder at the learner's quieter time (inferred from past speaking exercise timing). If speaking is never measured, the profile says "Speaking not measured" instead of guessing, and the Gap Plan offers whisper-friendly shadowing drills. The check-in still completes and counts for the streak.

### Edge case 3 - Grader is wrong on an accent or a noisy recording

**Scenario:** A heritage learner with a regional accent gets a low speaking band because ASR misrecognises their speech.

**Mitigation:** Results with grader confidence below threshold are not applied. Learners can tap "This does not seem right" on any band, which triggers a re-grade by a second model and, for a sample, human review. Speaking bands require two consistent measurements before a drop of more than one band is shown. Rubric calibration includes accent-diverse anchor sets per course, and grader agreement is reported by accent group as a launch gate.

### Edge case 4 - Learner games the check-in

**Scenario:** A learner retakes check-ins or uses a translation tool to write answers, to see a higher band.

**Mitigation:** Monthly check-ins have a 25-day cooldown. Bands are private and carry no league, XP multiplier or status reward beyond a normal lesson's XP, so there is little incentive to game. Writing responses that match machine translation patterns lower grader confidence rather than raising the band.

### Edge case 5 - Thin AI-generated course with no recorded native audio

**Scenario:** A Portuguese speaker learning Japanese is on a long-tail course that has no recorded native-speed audio bank.

**Mitigation:** Check-ins launch per course only when the course meets an item bank bar (recorded listening items, calibrated rubric anchors). Courses below the bar show a "Skill check-ins coming to this course" message rather than a lower-quality check-in. This avoids moving the teardown's long-tail quality risk into the outcome layer.

---

## 11) Requirements with acceptance criteria

### Req 1 - Skill Check-ins

| ID | Requirement | Priority | Acceptance criteria | Testability |
|---|---|---|---|---|
| 1.1 | Monthly check-in completes in 8 minutes or less for 90% of learners | P0 | P90 duration under 8 minutes in beta | `checkin_completed.duration_ms` |
| 1.2 | Every completed check-in counts for the streak and never costs hearts or energy | P0 | Zero hearts lost during check-ins; streak extended on 100% of completed check-ins | Automated client and server tests |
| 1.3 | Speaking grader agrees with trained human raters within one band on at least 85% of responses | P0 (launch gate) | Agreement measured on 2,000 rated responses per launch course | Offline evaluation gate |
| 1.4 | Grader agreement does not vary by more than 5 pp across accent groups in the calibration set | P0 (launch gate) | Per-group agreement report signed off before each course launch | Offline evaluation gate |
| 1.5 | Results below grader confidence threshold are not applied to the profile | P0 | Zero band changes recorded with `grader_confidence` below threshold | Server reconciliation job |
| 1.6 | Speaking part can be deferred and completed later the same day | P1 | Deferred speaking completion within 24h available on iOS, Android, web | UI automation |
| 1.7 | Listening items use recorded native-speed audio, not TTS | P0 | 100% of listening check-in items tagged `audio_source=recorded` | Item bank validation |
| 1.8 | Speaking audio is deleted after 30 days unless the learner opts in | P0 | Retention job deletes 100% of non-opted-in audio by day 31 | Daily retention audit |

### Req 2 - Skill Profile

| ID | Requirement | Priority | Acceptance criteria | Testability |
|---|---|---|---|---|
| 2.1 | Profile shows four skill bands with confidence and change since last check-in | P0 | Renders for 100% of learners with a completed check-in | API contract and UI tests |
| 2.2 | Every gap message is paired with at least one progress statement and a next step | P0 | Content lint rejects any result template with a gap and no progress or next step | Template validation in CI |
| 2.3 | Skill bands are never exposed in leagues, friends' profiles or public share cards by default | P0 | Zero band fields in league and social API payloads | API contract tests |
| 2.4 | "This does not seem right" triggers a re-grade within 10 minutes | P1 | P95 re-grade latency under 10 minutes | Production SLO dashboard |
| 2.5 | Band descriptors rated "clear and accurate" by at least 70% of a learner research panel | P1 | 400-person panel across 4 UI languages | Pre-GA research gate |

### Req 3 - Gap Plan

| ID | Requirement | Priority | Acceptance criteria | Testability |
|---|---|---|---|---|
| 3.1 | Session generator applies the active plan's mix policy to path and default practice lessons | P0 | Measured skill share in plan users' lessons within 5 pp of policy | Offline session audit |
| 3.2 | Plan lessons stay within the normal 3 to 5 minute range | P0 | Median lesson duration for plan users within 10% of control | `lesson_completed.duration_ms` |
| 3.3 | Path lesson completion rate for plan users within 2 pp of control | P0 (guardrail) | 7-day rolling comparison | Experiment dashboard |
| 3.4 | Default streak-save practice for plan users is completable in 2 minutes | P0 | P50 duration of gap-focused practice under 2.5 minutes | `lesson_completed` with `lesson_type=practice_gap` |
| 3.5 | Max prescriptions place AI conversation nodes on the path; free learners get one AI speaking drill per week | P1 | Nodes present for 100% of eligible plan users | Integration test |
| 3.6 | Learner can pause or end a plan at any time from the Skill Profile | P1 | Pause and end available; path reverts to default mix within one session | UI automation |

---

## 12) Event schemas

### `checkin_started`

```json
{
  "event": "checkin_started",
  "properties": {
    "user_id": "string",
    "checkin_id": "string",
    "course_id": "string",
    "checkin_type": "string - monthly | unit | readiness | baseline",
    "surface": "string - path_node | profile | goal_reminder | notification",
    "section": "integer",
    "streak_length": "integer",
    "subscription_tier": "string - free | super | max"
  }
}
```

### `checkin_completed`

```json
{
  "event": "checkin_completed",
  "properties": {
    "user_id": "string",
    "checkin_id": "string",
    "checkin_type": "string",
    "duration_ms": "integer",
    "parts_completed": "array of string - speaking | listening | writing | reading",
    "parts_skipped": "array of string",
    "speaking_deferred": "boolean",
    "bands_changed_count": "integer",
    "largest_gap_bands": "integer",
    "streak_extended": "boolean"
  }
}
```

### `skill_band_changed`

```json
{
  "event": "skill_band_changed",
  "properties": {
    "user_id": "string",
    "course_id": "string",
    "skill": "string",
    "band_before": "string",
    "band_after": "string",
    "grader_confidence": "number - 0 to 1",
    "source": "string - monthly | unit | readiness | baseline | regrade",
    "rubric_version": "string"
  }
}
```

### `gap_plan_accepted`

```json
{
  "event": "gap_plan_accepted",
  "properties": {
    "user_id": "string",
    "plan_id": "string",
    "target_skill": "string",
    "band_distance": "integer",
    "prescriptions": "array of string - ai_conversation | speaking_drill | natural_audio_story | writing_prompt",
    "subscription_tier": "string"
  }
}
```

### `gap_plan_checkpoint_completed`

```json
{
  "event": "gap_plan_checkpoint_completed",
  "properties": {
    "user_id": "string",
    "plan_id": "string",
    "target_skill": "string",
    "band_change": "integer - -1 | 0 | 1 | 2",
    "plan_lessons_completed": "integer",
    "prescriptions_completed": "integer",
    "days_active_in_plan": "integer"
  }
}
```

### `band_dispute_submitted`

```json
{
  "event": "band_dispute_submitted",
  "properties": {
    "user_id": "string",
    "checkin_id": "string",
    "skill": "string",
    "regrade_result": "string - unchanged | raised | lowered | pending_human_review"
  }
}
```

The `band_dispute_submitted` rate by course and accent group is the main live signal for grader fairness; a rise in one group is investigated before any expansion.

---

## 13) Success metrics

### North Star

**Weekly active learners who made measurable proficiency progress in the last 30 days** (the teardown's proposed North Star). Skill Check-ins make the metric computable for the first time, and the Gap Plan is the main lever to move it.

### Feature-level primary metric

**60-day churn in the plateau cohort** (Section 3+, 100+ day streak), because preventing the real-world plateau discovery is the core user problem.

### Input metrics

| Metric | Estimated baseline | Target (6 months post-GA) | Instrumentation |
|---|---|---|---|
| Check-in start rate among eligible learners (30-day) | 0 | >45% | `checkin_started` |
| Learners with a measured band gain in 30 days (eligible) | Not measurable today | +15% relative vs. control on the North Star | `skill_band_changed` |
| Speaking exercises attempted per active learner per week (check-in users) | ~6 | >10 | `speaking_exercise_result` |
| Share of lessons on new material (long-streak check-in users) | ~60% | >70% | `lesson_completed.lesson_type` |
| Gap Plan acceptance (completers with 2+ band gap) | 0 | >40% | `gap_plan_accepted` |
| Max share of new subscriptions among check-in completers | ~10% | +5 pp vs. control | `subscription_started` |
| Self-assessment match rate | ~35% (research estimate) | >60% | Post-check-in survey |

### Guardrail metrics

| Metric | Threshold | Window | Risk if breached |
|---|---|---|---|
| Churn within 14 days of seeing a check-in result | No rise vs. control | 14-day | Honest results demotivate learners |
| DAU/MAU among treated learners | No drop beyond -0.3 pp vs. control | 28-day | Check-ins or plans disrupt the habit |
| Path lesson completion rate for plan users | Within 2 pp of control | 7-day | Gap lessons too hard; habit breaks |
| Band dispute rate | <5% of graded speaking parts; no accent group above 1.5x the course average | 14-day | Grader unfair or inaccurate |
| Free-to-paid conversion for treated free learners | No drop | 30-day | Free check-ins replace a reason to subscribe |
| AI grading cost per monthly active check-in user | Within budget cap | Monthly | Measurement becomes uneconomic at scale |

---

## 14) Experiment plan

| Experiment | Hypothesis | Arms | Primary metric | Decision rule |
|---|---|---|---|---|
| E1: Framing test | Honest per-skill gaps paired with progress retain at least as well as progress-only results | Progress-only Skill Profile vs. honest gap profile (both with check-ins) | 14-day churn after result | Ship honest framing if churn is not worse by more than 0.3 pp and plan acceptance is higher |
| E2: Check-ins plus profile | Measuring skills and showing them reduces plateau churn | Control (no check-ins) vs. check-ins plus E1 winner | 60-day plateau-cohort churn | Ship if -0.8 pp ITT and DAU/MAU guardrail holds |
| E3: Gap Plan | Shifting practice toward the weakest skill produces measurable band gains | E2 treatment vs. E2 plus Gap Plan | Target-skill band gain at next monthly check-in | Ship if +8 pp share of learners gaining a band and lesson completion within 2 pp |
| E4: Streak-save redirect | Defaulting streak-save practice to the gap skill raises new-material share without hurting streaks | E3 vs. E3 plus gap-focused streak practice | Share of lessons on new material | Ship if +5 pp and streak loss rate unchanged |
| E5: Readiness checks and goals | Goal-linked checks raise Max conversion among goal-driven learners | E3 vs. E3 plus Readiness and goal dates | Max share of new subscriptions | Ship if +3 pp with no drop in free retention |

Experiments are sequenced so that the riskiest assumption (honesty retains) is tested first, and each later pillar's lift is measured on top of the previous winner.

---

## 15) UX copy

**Path node:**
"Monthly check-in - 7 min. Counts for your streak."

**Check-in intro:**
"Four quick parts: speak, listen, write, read. No hearts lost. We will show you each skill separately."

**Speaking prompt:**
"Answer out loud in your own words. There is no wrong answer - just say what you can."
Secondary: "Cannot speak right now? Do it later today."

**Result - progress card:**
"Your listening went up a level since last month."

**Result - gap card:**
"Your reading is about two levels ahead of your speaking. That is normal after lots of tap-the-words practice. Two weeks of short speaking practice usually closes part of the gap."
Buttons: "Show me my plan" / "Not now"

**Gap Plan confirmation:**
"For the next 14 days your lessons will include more speaking. Same length, same streak. We will check in on day 14."

**Low-confidence result:**
"We could not hear you clearly enough to update your speaking level. Try again somewhere quieter today."

**Band disclaimer:**
"Estimated from your check-ins. This is a learning guide, not a certificate."

**Readiness result:**
"Getting there. You can order food and ask questions. Native-speed announcements are still hard - here is a plan for the next 30 days."

---

## 16) Rollout plan

| Phase | Audience | Scope | Launch gate | Kill switch |
|---|---|---|---|---|
| 0 - Calibration | Internal learners and paid human raters | Speaking and writing graders on 3 flagship courses (Spanish, French, German from English) | Req 1.3 and 1.4 pass; rubric anchors approved by learning scientists | Grader agreement below 85% on any course |
| 1 - Framing beta | 5% of Section 2+ learners on the 3 courses | Check-ins plus Skill Profile, E1 framing test | 14-day post-result churn not worse than control | Post-result churn up more than 0.5 pp for 3 days |
| 2 - Check-ins | 25% of eligible learners, 3 courses plus Japanese and Korean from English | E2 (check-ins plus winning profile) | Dispute rate below 5% and no accent group above 1.5x | Dispute rate above 8% on any course disables speaking bands for that course |
| 3 - Gap Plan and streak redirect | All eligible learners on launched courses | E3 and E4 | Lesson completion within 2 pp; streak loss rate unchanged | Lesson completion down more than 3 pp disables mix shift only |
| 4 - Readiness and expansion | Top 20 courses by MAU that pass the item bank bar | E5; per-course launch | Per-course calibration and item bank bar | Per-course flag |

Each pillar has an independent server-side flag: speaking bands can be disabled per course without removing listening and reading, and the Gap Plan mix shift can be turned off without removing check-ins.

---

## 17) Risks and trade-offs

| Risk / trade-off | Choice in this PRD | Cost | Mitigation |
|---|---|---|---|
| Honesty vs. motivation | Show per-skill gaps, always paired with progress and a plan | Some learners will feel worse at first | E1 framing test first; 14-day churn guardrail; never a gap without a next step |
| Measurement precision vs. session length | 6 to 8 minute monthly check-in, reported in bands | Bands are coarse; a few minutes of data cannot match a full exam | Confidence indicators; two consistent measurements before large drops; "estimate, not certificate" labelling |
| AI grading fairness | LLM and ASR graders with accent-diverse calibration | Risk of systematic bias against some accents | Per-group agreement launch gate; dispute flow; human review sample |
| Free tier generosity vs. Max value | Monthly check-ins free; unlimited Readiness and AI conversation prescriptions on Max | Some free learners get enough value not to upgrade | Free-to-paid conversion guardrail; Max positioned as the fix, not the measurement |
| Practice mix vs. habit ease | Cap mix shift; keep lesson length; 2-minute streak-save drills | Slower gap closure than an aggressive plan | Mix cap tuned in E3; optional "intensive plan" later |
| Linear path vs. learner choice | Keep one next node; change its content | Learners who want to choose a skill cannot | Pause and end controls; skill-focused Practice Hub entry remains |
| Grading cost at scale | Monthly cadence, short responses | Inference cost grows with MAU | Cost-per-user guardrail; smaller grader model for unit check-ins; cache rubric prompts |
| Duolingo Score continuity | Keep the headline score, recompute from measured bands | Some learners' scores will drop on switch-over | One-time explanation; show the old score history; no drop applied without a measured check-in |

---

## 18) Open questions

1. **Should the Duolingo Score switch to measured bands for everyone at once?** Recomputing the score from bands makes it honest but will lower it for many long-streak learners overnight. Recommendation: switch only after a learner's first completed check-in, with a one-time explanation, tested in E2.
2. **How should check-in results feed Birdbrain?** Check-in production labels are higher quality than in-lesson recognition answers. Should they reweight Birdbrain's per-skill estimates directly, or only inform the session mix through the Gap Plan?
3. **Can friends see progress without seeing bands?** A "my speaking went up a level" share card could become a healthier social loop than streak milestones, but it risks turning bands into status. Should progress be shareable while absolute bands stay private?
4. **What is the right cadence for heavy learners?** Learners who practise 30+ minutes a day may move a band within two weeks. Should cadence adapt to practice volume, or stay monthly for comparability?
5. **Should check-ins extend to Math and Music?** The outcome blind spot exists there too, but the skill taxonomy differs. Is a shared "check-in" primitive worth designing now, or after language courses prove it?
6. **How does this interact with the Duolingo English Test?** Learners with good check-in bands may ask for a certificate. Should strong check-in results recommend the DET, and does that create a conflict between a free learning signal and a paid credential?

---

*All metrics are directional estimates based on publicly observable product behaviour and the source teardown, not internal Duolingo data.*
