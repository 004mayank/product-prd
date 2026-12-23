# PRD: Spotify Taste Profile Controls - Listening Modes, a Visible Taste Profile and One-Tap Recovery

**Product:** Spotify (Personalisation platform, Home and Made For You surfaces)
**Author:** Mayank Malviya
**Version:** v1 - Full PRD
**Source teardown:** https://github.com/004mayank/product-teardowns/blob/main/spotify-teardown.md

---

## Version history

| Version | Key additions |
|---|---|
| v1 | Problem statement, goals and non-goals, personas, teardown insights, three solution pillars, data models, API contracts, core loops, funnel with power calculation, user journeys, requirements with acceptance criteria, event schemas, success metrics, experiment plan, UX copy, rollout plan, risks, open questions |

---

## Context

The teardown's thesis is that "the catalog is a commodity and personalisation is the product". Every Made For You surface (Discover Weekly, Release Radar, Daily Mix, Daylist, DJ, Smart Shuffle, the Home feed) is an expression of one asset: a taste profile inferred from implicit signals - plays, skips, saves and queue adds, each tagged with context.

The teardown also names that asset's biggest failure. Edge case 1 describes a parent who plays nursery rhymes and white noise for a toddler on their own account every night while a partner uses the same account in the car. Within a month Discover Weekly is half children's songs, Daily Mix 3 is "Sleep", and Wrapped reports "Baby Shark" as a top track. The teardown's verdict: "This is the single largest gap between Spotify's personalisation promise and the lived experience of a big segment of listeners (parents, couples, anyone who lends their phone)."

Today the only tool for this is "Exclude from your taste profile", a per-playlist toggle buried in a playlist menu. It is reactive (the damage is done before the user finds it), coarse (it does not cover albums, artist radio, search plays, or a friend using the phone for an hour), and invisible (the user cannot see what the model believes about them, so they cannot tell what to fix).

This PRD specifies **Taste Profile Controls**: three product primitives that keep non-owner and non-preference listening out of the profile, show the user what the model believes, and let them repair it in one action instead of weeks of aggressive skipping.

---

## 1) Problem statement + why now

### The taste pollution problem

Taste pollution happens when plays that are not the account owner's real preferences are logged as if they were. It falls into four patterns:

| Pollution pattern | Description | User-visible signal | Business impact |
|---|---|---|---|
| **Functional audio** | Sleep sounds, white noise, rain, study beats played for hours with no skips | Daily Mixes turn into "Sleep" and "Focus"; Discover Weekly fills with ambient tracks | The strongest implicit signal (long unskipped play) is the least meaningful one; model confidence rises on the wrong things |
| **Kids' listening** | Children's songs on a parent's account, often on loop | Kids' content dominates Home, Daylist, DJ and Wrapped | Parents are a large, high-LTV Family and Premium segment; they experience Spotify as "broken" |
| **Shared device / guest** | Partner in the car, friend at a party, colleague on a shared office speaker | Unfamiliar genres appear in mixes; Release Radar tracks artists the user never chose | Erodes the "Spotify knows me" moment that drives retention and Premium value |
| **Out-of-character self** | The user's own atypical listening: a wedding playlist, a one-off workout, researching a genre for work | One weekend shifts recommendations for weeks | Users learn to avoid exploring on their own account, which kills discovery |

Functional and kids' audio are the most damaging because they are high-volume and long-duration, so they outweigh weeks of genuine listening. A 10-hour night of rain sounds produces more "positive" listening time than a week of commutes.

### The cost of today's workaround

The teardown's failure pattern is precise: the user does not know the exclude toggle exists, or the listening came from albums and artist radio rather than a playlist they can exclude; recommendations degrade across every surface; the user tries skipping aggressively, "which only partly works and takes weeks". There is no undo and no way to see the problem's shape.

### Why now

1. **Personalisation is the moat, and bundles are attacking the margin.** The teardown's competitive section says the decisive question is "whether Spotify can keep personalisation quality improving for long-tenured and shared-account users before bundles (Apple One, YouTube Premium, Prime) make good enough free at the margin". A polluted profile reduces Spotify to a catalog, and on catalog alone Spotify loses to bundles.

2. **Competitors already expose lightweight explicit controls.** The benchmark table shows Apple Music has "Love / suggest less" and YouTube Music has "Like / dislike, taste preferences", while Spotify has "per-playlist exclude; hide on some surfaces". Spotify leads on recommendation quality but trails on user control.

3. **Generative and voice surfaces amplify bad signal.** DJ and AI Playlist speak with confidence ("here is something you will love"). When the profile is polluted, a voice confidently introducing a lullaby to an adult is a much worse failure than a wrong tile on Home.

4. **Wrapped turns pollution into a public embarrassment.** Wrapped is the largest organic acquisition moment. Every "my Wrapped is ruined by my kid" post is negative marketing on Spotify's biggest stage, and it recurs every December.

---

## 2) Goals / non-goals

### Goals

1. Cut the **polluted-profile rate** (active Premium and Free users whose top-20 taste clusters include at least one functional or kids' cluster they did not explicitly save or follow) from an estimated ~18% to **<9%** within 6 months of GA.
2. Lower **first-30-second skip rate in Made For You contexts** for users who had a polluted profile from an estimated ~31% to **<24%**, closing most of the gap to the ~25% overall baseline in the teardown.
3. Cut **taste-related support contacts and in-app "recommendations are wrong" feedback** by **40%**, protecting the teardown guardrail "taste-pollution complaints must not rise quarter over quarter".
4. Raise **D90 retention of users who experienced a pollution event** by **+3 pp** versus control.
5. Grow **saves per 100 recommended tracks** among exposed users from ~3 toward the teardown target of **>4**, by restoring the signal that discovery depends on.

### Non-goals

- Rebuilding the recommendation models. This PRD controls which signals reach the models and how the user sees and edits the result. Ranking model changes are out of scope.
- Separate profiles on a shared individual account (Netflix-style profile pickers). Family and Duo plans already provide per-person accounts; the problem here is the shared moment, not the shared subscription.
- Automatic, silent reclassification of a user's listening without their knowledge. Detection may suggest a mode; it never silently drops a user's real plays.
- Changing royalty accounting. A play in Kids or Sleep mode is still a play for rights holders; modes only affect personalisation signal.
- An exploration dial for discovery fatigue (teardown edge case 2). Related, but a separate PRD.

---

## 3) Target users / personas + JTBD

| Persona | Why taste control matters most | Activation trigger | JTBD |
|---|---|---|---|
| **Parent on Premium or Family** | Plays kids' songs and sleep audio daily on their own account and phone | First time they turn on Kids mode at bedtime and Discover Weekly stays theirs the next Monday | "Let me play my kid's music without it taking over my recommendations" |
| **Couple sharing a car or speaker** | Partner's listening blends into their profile through a shared phone or Connect device | First "Is this you?" prompt after a car session, answered with "Not me" | "When someone else is choosing the music, do not count it as me" |
| **Functional listener (sleep, focus, study)** | Hours of rain, white noise or lo-fi per day dominate the listening graph | First time Sleep mode auto-suggests at 11 pm and their mornings stay musical | "I use Spotify as a utility at night; keep that separate from what I actually like" |
| **Long-tenured enthusiast** | Eight years of history; one bad month makes mixes feel generic | First visit to "Your Taste" where they remove a cluster and see Daily Mixes refresh | "Show me what you think I like, and let me correct it" |
| **Host / lender** | Hands the phone to friends at a party or on a road trip | First Guest mode session started from the Jam or Connect sheet | "Let my friends play anything tonight without changing my Spotify" |

**Segment priority for rollout:** Parents and functional listeners first (highest pollution incidence and clearest signal), then shared-device couples, then all users for the Your Taste page.

---

## 4) Insights from teardown

1. **Implicit signals are the moat and the weak point.** The teardown's Loop A quality dependency: "Background listening (a sleeping child, a dinner party, a shared car) produces plays that look like preference but are not. Because the product leans on implicit signals, contaminated sessions degrade the model silently." The fix is to label sessions, not to ask users to rate tracks.

2. **The existing exclude toggle proves the team knows the problem.** The teardown describes it as existing "because the product team knows profiles get polluted ... but it is buried in a playlist menu and is reactive rather than preventive". The primitive is right; the scope (one playlist), placement (buried) and timing (after the damage) are wrong.

3. **Skip is doing too much work.** The teardown notes the product "exposes almost no other lightweight negative feedback for music", so skips carry most of the negative signal. A user cannot skip their way out of 10 hours of white noise; a skip is a per-track signal and pollution is a per-session problem.

4. **Context already exists on every play.** Every play carries `context_type` and `context_id` (teardown event schema `track_play_ended`). Modes are a new context dimension on the same event, not a new pipeline.

5. **Server-side playback state makes session labelling cheap.** The teardown's Connect primitive keeps queue and context server-side. A mode set on any device can apply to the whole session, including a car or speaker the user is controlling remotely.

6. **Taste transparency is an open question the teardown wants answered.** Open question 1: "Showing it builds trust and enables repair, but it may expose how crude parts of the model are and invite manipulation." This PRD answers it with a cluster-level view (genres, moods, artists) rather than raw model features.

7. **Household identity is a primitive problem.** Open question 2 asks whether the answer is "session modes, guest mode, or automatic detection of non-owner listening". This PRD ships all three, layered: explicit modes first, guest mode for hand-offs, detection as a suggestion only.

---

## 5) Solution - three pillars

### Pillar 1: Listening modes (prevent)

A **listening mode** is a session-level label that controls how plays in that session reach the taste profile.

| Mode | Who it is for | Signal policy | Where it lives in the UI |
|---|---|---|---|
| **Normal** (default) | The account owner | Full signal | Implicit |
| **Kids** | Children listening on the owner's account | Zero weight to taste profile; plays feed a separate "Kids" shelf only; explicit content filter on | Now Playing mode chip; Kids shelf on Home |
| **Sleep and focus** | Functional audio (sleep, noise, study) | Zero weight to music taste; plays feed a separate functional-audio memory used only for functional recommendations | Mode chip; auto-suggested on known functional content |
| **Guest** | Someone else is choosing (party, car, lending the phone) | Zero weight; no history entries in Recently Played; excluded from Wrapped | Mode chip; offered when starting a Jam or connecting to a new car or speaker |
| **Just this once** | The owner, listening out of character | Reduced weight (0.2x) for 7 days, then decays to zero unless the user saves or replays | Mode chip; one-tap from a track's menu ("Do not let this shape my taste") |

**Behaviour rules:**

- A mode applies to the playback session across devices via server-side playback state. Turning on Kids mode on the phone while playing to a speaker applies to the speaker session.
- Modes end automatically: Kids and Guest after 3 hours of inactivity or when playback context changes to the owner's Liked Songs; Sleep and focus at 8 am local time; Just this once applies to the single track or context selected.
- **Royalties are unaffected.** A mode never changes the play log used for rights reporting; it only changes the personalisation signal weight.
- **Detection suggests, never decides.** A classifier flags likely pollution sessions (long unskipped runs of functional or kids' content, a Connect session to a car not normally used, genre distance far outside the user's clusters). On a flag, the product shows a one-tap prompt ("Is this you listening?") at the next natural break. If the user does not answer, plays get full weight, as today, with a 14-day retroactive window to relabel via Pillar 3.

**Design constraint:** Prompts must be rare. Target fewer than 1 detection prompt per user per week on average, and never more than 1 per session. A prompt that appears every evening becomes noise and gets dismissed reflexively.

### Pillar 2: Your Taste - a visible, editable taste profile (inspect)

A new **Your Taste** page, reached from Profile, from Home's Made For You shelf, and from any "Why this recommendation" sheet.

**What it shows:**

| Section | Content | User action |
|---|---|---|
| **Your top clusters** | 8 to 12 human-readable clusters (for example "Indie folk", "90s Bollywood", "Late-night lo-fi") with representative artists and a relative strength bar | "Less of this", "Not me" (removes), "More of this" |
| **Recently influencing** | Clusters that grew in the last 30 days, with the sessions that caused them ("Rain sounds - 41 hours in 30 days") | "Not me" relabels those sessions retroactively |
| **Artists shaping your mixes** | Top 20 artists by influence, not by play count | Remove an artist from taste (does not unfollow) |
| **Modes summary** | Hours in Kids, Sleep and focus, and Guest this month, kept out of taste | Link to mode settings |
| **Why this recommendation** | Per-track sheet from any Made For You surface: "Because you listen to X and Y" | "Not for me" on the reason, not just the track |

**Principles:**

- Show clusters, not model internals. The page uses the same cluster taxonomy already used for Daylist titles and Wrapped genres, so labels are familiar and coarse enough not to expose model features.
- Every edit has a visible effect within one refresh. Removing a cluster re-ranks Home and regenerates Daily Mixes within 15 minutes; Discover Weekly reflects it at the next Monday drop, and the page says so.
- Edits are reversible from an "Edit history" list for 90 days.

### Pillar 3: One-tap recovery (repair)

Recovery handles damage that already happened, which modes alone cannot fix.

| Recovery action | What it does | Entry points |
|---|---|---|
| **Relabel sessions** | Mark past sessions (last 90 days) as Kids, Sleep and focus or Guest; their signal is removed and the profile recomputed | Your Taste "Recently influencing"; Recently Played long-press; detection follow-up |
| **Rewind taste** | Restore the profile to a daily snapshot from up to 90 days ago; plays since then are reweighted, not deleted | Your Taste overflow menu; support flows; "Recommendations feel off?" feedback |
| **Remove an artist or cluster** | Zero-weight a specific artist or cluster across history | Your Taste; artist page overflow ("Do not use for my recommendations") |
| **Fix my Wrapped (preview)** | During the Wrapped prep window, exclude relabelled sessions before Wrapped is generated | Banner in November for users with detected pollution |

**Design constraint:** Recovery must be fast and honest about timing. A rewind recomputes the profile within 1 hour; Home and Daily Mixes refresh within 1 hour; Discover Weekly and Release Radar follow at their next scheduled drop. The confirmation copy states this plainly rather than implying instant change.

**Guardrail on rewind:** Rewind keeps all explicit library actions (saves, follows, playlist adds) made after the snapshot date. It only reweights implicit signal. A user never loses a liked song by rewinding.

---

## 6) Data models

### `ListeningModeSession`

```json
{
  "mode_session_id": "lms_7Kd2pQ",
  "user_id": "u_8fK2pQ",
  "mode": "kids | sleep_focus | guest | just_once | normal",
  "source": "user_chip | detection_prompt_accepted | jam_start | connect_new_device | retroactive_relabel",
  "playback_session_id": "sess_3mN7xR",
  "devices": ["smartphone", "smart_speaker"],
  "started_at": "2026-12-23T14:30:00Z",
  "ended_at": "2026-12-23T16:05:00Z",
  "end_reason": "inactivity | manual | context_change | scheduled",
  "signal_weight": 0.0
}
```

### `TasteSignalWeight` (per play, written by the signal gate)

```json
{
  "play_id": "ply_2Qx9aB",
  "user_id": "u_8fK2pQ",
  "track_id": "trk_4uY1aB",
  "context_type": "album",
  "mode": "kids",
  "base_weight": 1.0,
  "applied_weight": 0.0,
  "weight_reason": "mode_kids",
  "royalty_eligible": true,
  "gated_at": "2026-12-23T14:33:10Z",
  "gate_version": "tsg-v1"
}
```

### `TasteProfileSnapshot`

```json
{
  "snapshot_id": "tps_2026-12-23_u_8fK2pQ",
  "user_id": "u_8fK2pQ",
  "snapshot_date": "2026-12-23",
  "clusters": [
    { "cluster_id": "clu_indie_folk", "label": "Indie folk", "strength": 0.81 },
    { "cluster_id": "clu_rain_noise", "label": "Rain and nature sounds", "strength": 0.64, "flag": "functional" }
  ],
  "top_influencing_artists": ["art_1aB", "art_7cD"],
  "profile_version": 412,
  "retention_days": 90
}
```

### `TasteEdit`

```json
{
  "edit_id": "ted_9Lm3xR",
  "user_id": "u_8fK2pQ",
  "edit_type": "cluster_remove | cluster_less | cluster_more | artist_remove | session_relabel | rewind",
  "target": { "cluster_id": "clu_kids_songs" },
  "rewind_to_snapshot": null,
  "relabelled_sessions": [],
  "surface": "your_taste | recently_played | why_sheet | detection_prompt | support",
  "created_at": "2026-12-23T09:12:00Z",
  "reverted_at": null,
  "recompute_job_id": "rcj_5Tn1aC"
}
```

---

## 7) API contracts

Internal contracts between clients, the playback service, the taste signal gate and the profile service.

### PUT /v1/me/playback/mode

Sets the mode on the current playback session.

```json
// Request
{ "mode": "kids", "source": "user_chip" }

// Response 200
{
  "mode_session_id": "lms_7Kd2pQ",
  "mode": "kids",
  "applies_to_devices": ["smartphone", "smart_speaker"],
  "auto_ends_at": "2026-12-23T17:30:00Z",
  "explicit_filter": true
}

// Response 409 - no active playback session
{ "error": "no_active_session", "hint": "Mode will apply when playback starts" }
```

### GET /v1/me/taste

Returns the Your Taste view.

```json
{
  "profile_version": 412,
  "clusters": [
    { "cluster_id": "clu_indie_folk", "label": "Indie folk", "strength": 0.81, "trend_30d": 0.02, "sample_artists": ["art_1aB", "art_3eF"] }
  ],
  "recently_influencing": [
    { "cluster_id": "clu_rain_noise", "label": "Rain and nature sounds", "hours_30d": 41.5, "session_ids": ["sess_a1", "sess_b2"] }
  ],
  "mode_hours_30d": { "kids": 22.0, "sleep_focus": 38.5, "guest": 3.0 },
  "pending_recompute": false
}
```

### POST /v1/me/taste/edits

```json
// Request
{
  "edit_type": "session_relabel",
  "session_ids": ["sess_a1", "sess_b2"],
  "relabel_as": "sleep_focus",
  "surface": "your_taste"
}

// Response 202
{
  "edit_id": "ted_9Lm3xR",
  "recompute_job_id": "rcj_5Tn1aC",
  "estimated_home_refresh_minutes": 15,
  "next_discover_weekly": "2026-12-28"
}
```

### POST /v1/me/taste/rewind

```json
// Request
{ "to_snapshot_date": "2026-11-20" }

// Response 202
{
  "edit_id": "ted_4Pq8sW",
  "preserved_explicit_actions": 37,
  "reweighted_plays": 1820,
  "estimated_completion_minutes": 60
}

// Response 422 - snapshot outside retention window
{ "error": "snapshot_unavailable", "oldest_available": "2026-09-24" }
```

### DELETE /v1/me/taste/edits/{edit_id}

Reverts a prior edit within 90 days. Returns 202 with a new recompute job, or 410 if the edit has aged out.

---

## 8) Core loops

### Loop A (updated) - Press play -> Labelled session -> Clean signal -> Better next track

```
User presses play (or hands the phone to a child or guest) ->
Mode is set explicitly, by an entry point (Jam, new car), or suggested by detection ->
Signal gate weights each play by mode before it reaches the profile ->
Taste profile updates only from genuine owner listening ->
Made For You surfaces stay on-taste ->
User trusts recommendations and explores more on their own account
```

**Reinforcement:** Clean signal compounds the same way polluted signal decays. A parent who uses Kids mode every evening keeps a Discover Weekly that improves weekly instead of drifting toward lullabies. The loop metric is skip rate in Made For You contexts for mode users versus matched non-mode users with similar listening patterns.

**Key events:** `listening_mode_set`, `pollution_detection_prompted`, `taste_signal_gated`, `made_for_you_track_skipped`

### Loop G (new) - Notice drift -> Inspect -> Repair -> Trust

```
User notices a wrong recommendation ("why is this here?") ->
Opens Why this recommendation, sees the cause ("because you listen to Rain sounds") ->
Taps through to Your Taste; relabels the sessions or removes the cluster ->
Home and Daily Mixes refresh within the hour; next Discover Weekly is on-taste ->
User learns that the model is fixable and keeps investing in it
```

**Reinforcement:** Today a wrong recommendation is a dead end that ends in skipping or churn. Loop G converts it into a repair moment, and the user who repairs once is more likely to label sessions proactively next time (Loop A).

**Key events:** `why_sheet_opened`, `your_taste_viewed`, `taste_edit_submitted`, `taste_recompute_completed`

---

## 9) Funnel

### Exposed user -> Taste control adoption

| Stage | Signal | Target |
|---|---|---|
| Exposed | User in treatment opens the app with modes available | 100% of treatment cohort |
| Aware | Sees a mode chip, detection prompt or Your Taste entry point in first 14 days | >70% |
| First mode use | Sets any non-normal mode at least once in 30 days | >20% of all exposed; >45% of detected-pollution users |
| Habitual mode use | Uses a mode in 3+ separate weeks within 60 days | >50% of first-mode users |
| Your Taste visit | Opens Your Taste at least once in 30 days | >15% |
| Repair action | Submits at least one taste edit in 30 days | >30% of Your Taste visitors |
| Outcome | Made For You skip rate improves by 3+ pp vs. pre-period | >40% of repairing users |

### Power calculation for the primary A/B test

- Primary metric: first-30-second skip rate in Made For You contexts among users with a detected pollution event in the 60 days before assignment. Baseline ~31%, minimum detectable effect -2 pp absolute, alpha 0.05, power 0.8, two-sided.
- Skips are clustered within users, so the analysis unit is user-level mean skip rate. With a user-level standard deviation of roughly 12 pp, the required sample is about 5,700 users per arm. Allowing a design effect for uneven listening volume, the plan targets **15,000 eligible users per arm**.
- At an estimated 18% polluted-profile rate this is a small fraction of a single market's weekly actives. The test runs **28 days** so that four Discover Weekly drops are observed per user, which is required because the largest effect shows up on the weekly drop, not on day-one Home.
- Unit of randomisation: **account**, with all Family-plan members assigned together to avoid household cross-contamination through shared devices.

---

## 10) User journeys

### Happy path - Parent keeps Discover Weekly through a month of bedtimes

1. 8:00 pm. Parent opens Spotify on their phone, picks a children's album and taps play to the nursery speaker.
2. Because the album is classified as kids' content, a one-time sheet appears: "Playing for a child? Turn on Kids mode so this does not shape your recommendations." Parent taps **Turn on Kids mode**.
3. Mode chip in Now Playing shows "Kids". Explicit filter is on. Playback continues; nothing else changes.
4. The parent sets Kids mode as the default for that speaker ("Always use Kids mode on Nursery speaker").
5. Following Monday, Discover Weekly contains no children's songs. Kids' plays appear only in a new Kids shelf on Home.

**Value delivered:** The exact failure in the teardown's edge case 1 is prevented with one tap on day one.

**Key events:** `listening_mode_set` (source `content_classifier_sheet`), `mode_device_default_set`, `taste_signal_gated` (weight 0.0)

### Happy path - Enthusiast repairs a polluted profile in two minutes

1. User sees a Daily Mix titled "Rain and calm" and opens "Why this mix".
2. Sheet reads: "Because you listened to Rain Sounds and Deep Sleep Noise for 41 hours in the last 30 days."
3. User taps **This was sleep audio, not my taste**. The sessions are relabelled as Sleep and focus.
4. Confirmation: "Got it. Your Home and Daily Mixes will update within the hour. Discover Weekly updates on Monday."
5. Within the hour the Rain Daily Mix is gone, replaced by an indie mix; Sleep mode is now auto-suggested when rain sounds start after 10 pm.

**Value delivered:** Weeks of skip-based repair replaced by one tap with a clear timeline.

**Key events:** `why_sheet_opened`, `taste_edit_submitted` (session_relabel), `taste_recompute_completed`

### Happy path - Road trip in Guest mode

1. User connects to a rental car for the first time. Prompt: "Is someone else picking music on this trip? Use Guest mode."
2. User taps **Use Guest mode** and starts a Jam with three friends.
3. Five hours of mixed listening; none of it appears in Recently Played, taste or Wrapped.
4. Guest mode ends automatically when the car disconnects and the user plays their own Liked Songs on headphones.

### Edge case 1 - Detection misfires on genuine taste

**Scenario:** A user genuinely loves ambient and drone music and listens for hours without skipping. Detection flags it as functional sleep audio.

**Failure pattern:** Repeated "Is this you listening?" prompts on music the user actually loves feel accusatory, and an accidental "Not me" would remove their real taste.

**Mitigation:** Detection uses saves and follows as strong counter-evidence: content from followed artists or saved albums is never flagged. One "Yes, this is me" answer suppresses detection for that cluster for 90 days. Relabelling from a prompt is reversible from Edit history, and the confirmation sheet names what was removed.

### Edge case 2 - User forgets to turn Kids mode off

**Scenario:** Parent turns on Kids mode at bedtime, then listens to their own music on the same device an hour later without noticing.

**Mitigation:** Kids mode ends automatically when the context changes to the owner's library (Liked Songs, their own playlists) or after 3 hours idle. If owner-library listening is detected while a mode is active, a small banner offers "Back to you?" Any owner plays logged during a mode can be reclaimed from Recently Played ("This was me") within 14 days.

### Edge case 3 - Rewind on an account with a lot of genuine new taste

**Scenario:** User rewinds 60 days to undo a month of a partner's listening, but in that window they also discovered a new genre and saved 30 tracks.

**Mitigation:** Rewind preserves all explicit actions (saves, follows, playlist adds) and their associated plays at full weight. Before confirming, the sheet previews what will change: "Your saves and follows since 24 Oct will be kept. 1,820 plays will stop shaping your taste." If more than 40% of reweighted plays are from saved items, the sheet suggests "Relabel specific sessions instead" as a gentler fix.

### Edge case 4 - Family plan child on a parent's device

**Scenario:** A child on the Family plan has their own account but uses the parent's phone because their own device is unavailable.

**Mitigation:** Kids mode offers "Switch to <child's name>'s account for this session" when a Family plan has a member flagged as a child account, so the plays land on the right profile instead of being discarded.

---

## 11) Requirements with acceptance criteria

### Req 1 - Listening modes and signal gate

| ID | Requirement | Priority | Acceptance criteria | Testability |
|---|---|---|---|---|
| 1.1 | User can set a mode from Now Playing on every client (iOS, Android, desktop, web) in two taps or fewer | P0 | Mode chip present on all clients; two-tap path verified | UI automation per client |
| 1.2 | Every play is weighted by the signal gate before reaching any taste profile consumer | P0 | Zero plays reach the profile service without a `TasteSignalWeight` record; gate adds <50ms P95 to event ingestion | Ingestion reconciliation job; load test at peak event volume |
| 1.3 | Modes never change royalty reporting | P0 | Royalty play counts identical between gated and ungated pipelines on a 7-day replay | Daily reconciliation against rights reporting pipeline |
| 1.4 | A mode set on one device applies to the server-side playback session on all connected devices | P0 | Mode propagates to Connect targets within 2s P95 | Integration test across phone, speaker, desktop, car |
| 1.5 | Modes auto-end per the rules in Pillar 1 | P0 | No Kids or Guest session lasts beyond 3h idle; context change to owner library ends Kids mode | Automated session tests |
| 1.6 | Detection prompts appear no more than once per session and less than once per user-week on average | P0 (guardrail) | 7-day rolling average from `pollution_detection_prompted` | Production dashboard with alert |
| 1.7 | Content from followed artists and saved albums is never flagged by detection | P0 | Zero prompts on followed or saved content in a 10,000-session test set | Offline evaluation gate |

### Req 2 - Your Taste page

| ID | Requirement | Priority | Acceptance criteria | Testability |
|---|---|---|---|---|
| 2.1 | Your Taste shows 8 to 12 clusters with human-readable labels from the shared taxonomy | P0 | 100% of users with 30+ days of history see at least 8 clusters; zero raw model feature IDs rendered | UI and API contract tests |
| 2.2 | "Why this recommendation" is available on every Made For You track and mix | P0 | Sheet renders in <500ms P95 on Discover Weekly, Release Radar, Daily Mix, Daylist, DJ and Home shelves | Production latency on `why_sheet_opened` |
| 2.3 | Removing a cluster or artist re-ranks Home and regenerates Daily Mixes within 15 minutes | P0 | P95 time from `taste_edit_submitted` to `taste_recompute_completed` under 15 minutes | Production SLO dashboard |
| 2.4 | Every edit is reversible from Edit history for 90 days | P1 | Revert restores the prior profile version; verified on 1,000 randomized edit sequences | Automated property test |
| 2.5 | Cluster labels rated "accurate" by at least 70% of users in a research panel | P1 | 500-person panel across 5 markets | Pre-GA research gate |

### Req 3 - Recovery

| ID | Requirement | Priority | Acceptance criteria | Testability |
|---|---|---|---|---|
| 3.1 | Users can relabel any session from the last 90 days | P0 | Relabel available from Recently Played and Your Taste; recompute completes in <1h P95 | Automated tests; SLO dashboard |
| 3.2 | Rewind preserves all explicit library actions made after the snapshot date | P0 | Zero liked songs, follows or playlist adds lost in 1,000 randomized rewind tests | Automated property test |
| 3.3 | Daily taste snapshots retained 90 days | P0 | Snapshot exists for every active user for every day in the window | Daily completeness job |
| 3.4 | Rewind preview shows preserved and reweighted counts before confirmation | P0 | Counts match post-rewind recompute within 1% | Automated comparison |
| 3.5 | Sessions relabelled before the Wrapped cutoff are excluded from Wrapped | P1 | Zero relabelled sessions contribute to Wrapped stats in a staging run | Wrapped pipeline test |

---

## 12) Event schemas

### `listening_mode_set`

```json
{
  "event": "listening_mode_set",
  "properties": {
    "user_id": "string",
    "mode_session_id": "string",
    "mode": "string - kids | sleep_focus | guest | just_once | normal",
    "source": "string - user_chip | detection_prompt_accepted | content_classifier_sheet | jam_start | connect_new_device | device_default",
    "device_type": "string",
    "connect_target_type": "string - none | speaker | car | tv | console",
    "plan": "string - free | individual | duo | family | student"
  }
}
```

### `pollution_detection_prompted`

```json
{
  "event": "pollution_detection_prompted",
  "properties": {
    "user_id": "string",
    "detector_reason": "string - functional_run | kids_content | new_device | genre_distance",
    "detector_confidence": "number - 0 to 1",
    "suggested_mode": "string",
    "response": "string - accepted | this_is_me | dismissed | no_response",
    "response_latency_ms": "integer",
    "prompts_this_week": "integer"
  }
}
```

### `taste_signal_gated`

Sampled at 1% for analytics; full volume goes to the profile pipeline.

```json
{
  "event": "taste_signal_gated",
  "properties": {
    "user_id": "string",
    "play_id": "string",
    "mode": "string",
    "applied_weight": "number",
    "weight_reason": "string - mode_kids | mode_sleep_focus | mode_guest | just_once | relabel | normal",
    "gate_version": "string"
  }
}
```

### `taste_edit_submitted`

```json
{
  "event": "taste_edit_submitted",
  "properties": {
    "user_id": "string",
    "edit_id": "string",
    "edit_type": "string - cluster_remove | cluster_less | cluster_more | artist_remove | session_relabel | rewind",
    "surface": "string - your_taste | why_sheet | recently_played | detection_prompt | support",
    "sessions_affected": "integer",
    "plays_reweighted": "integer",
    "days_since_first_affected_play": "integer"
  }
}
```

### `taste_recompute_completed`

```json
{
  "event": "taste_recompute_completed",
  "properties": {
    "user_id": "string",
    "edit_id": "string",
    "duration_ms": "integer",
    "profile_version_before": "integer",
    "profile_version_after": "integer",
    "clusters_changed": "integer",
    "surfaces_refreshed": "array of string - home | daily_mix | daylist | dj"
  }
}
```

The `days_since_first_affected_play` field is the main diagnostic for Pillar 1: if most edits fix pollution that started weeks earlier, prevention and detection are not catching it early enough.

---

## 13) Success metrics

### North Star

**Weekly listening hours from users who saved at least one new-to-them item in the week** (unchanged from the teardown). Taste controls move it by keeping discovery surfaces on-taste for users whose profiles would otherwise degrade, so more of them keep saving new items.

### Feature-level primary metric

**Polluted-profile rate:** share of active users whose top-20 taste clusters include a functional or kids' cluster with no explicit save or follow behind it.

### Input metrics

| Metric | Estimated baseline | Target (6 months post-GA) | Instrumentation |
|---|---|---|---|
| Polluted-profile rate | ~18% | <9% | Daily profile scan job |
| Made For You first-30s skip rate (previously polluted users) | ~31% | <24% | `track_skipped` joined with pollution cohort |
| Saves per 100 recommended tracks (exposed users) | ~3 | >4 | `track_saved` with Made For You source context |
| Share of kids' and functional listening hours carried by a mode | ~0% (only playlist exclude) | >50% | `taste_signal_gated` |
| Your Taste monthly visitors | 0 | >15% of MAU in markets launched | `your_taste_viewed` |
| D90 retention for users with a pollution event | Baseline TBD | +3 pp vs. control | Retention cohort |

### Guardrail metrics

| Metric | Threshold | Window | Risk if breached |
|---|---|---|---|
| Total listening hours per user | No drop beyond -0.5% vs. control | 28-day | Modes or prompts discourage listening |
| Detection prompts per user-week | <1 average; <=1 per session | 7-day | Prompt fatigue; feels like surveillance |
| "This is me" rate on detection prompts | <35% | 14-day | Detector precision too low; accusing users of not being themselves |
| Royalty play count parity | 100% match with ungated pipeline | Daily | Rights holder trust; contractual risk |
| Taste-related support contacts | Must fall, never rise, vs. pre-period | 30-day | Controls confuse more than they fix |
| Playback start latency P95 | Stays <1s | 7-day | Signal gate or mode sync slows the core action |

---

## 14) Experiment plan

| Experiment | Hypothesis | Arms | Primary metric | Decision rule |
|---|---|---|---|---|
| E1: Recovery only (Why sheet + relabel) | Making pollution visible and fixable at the moment of a wrong recommendation lowers skip rate | Control vs. Why sheet with relabel | Made For You skip rate, polluted cohort | Ship if -1.5 pp and no listening-hours breach |
| E2: Explicit modes | Mode chips with content-triggered sheets prevent pollution | E1 treatment vs. E1 + modes | Polluted-profile rate at day 28 | Ship if -25% relative and mode adoption >20% |
| E3: Detection prompts | Suggesting modes catches pollution users would not label themselves | E2 vs. E2 + detection | Share of functional and kids' hours under a mode | Ship if +15 pp and "this is me" rate <35% |
| E4: Your Taste page | A full taste view drives proactive repair among enthusiasts | E3 vs. E3 + Your Taste | Saves per 100 recommended tracks | Ship if +0.3 and Your Taste visit >10% |
| E5: Rewind | Rewind fixes severe pollution faster than relabel alone | Your Taste without vs. with rewind | Time to skip-rate recovery after pollution | Ship if median recovery time halves and zero explicit-action loss incidents |

Experiments are sequenced so that recovery (the cheapest, lowest-risk pillar) ships first, and each later pillar's lift is measured on top of it.

---

## 15) UX copy

**Content-triggered sheet (kids' content):**
"Playing for a child? Turn on Kids mode so this music does not change your recommendations."
Buttons: "Turn on Kids mode" / "No, this is for me"

**Mode chip (Now Playing):**
"Kids mode - not shaping your taste"

**Detection prompt (after a long functional run):**
"Using this for sleep? We can keep it separate from what you like."
Buttons: "Keep it separate" / "This is my taste"

**New car or speaker prompt:**
"Is someone else picking music here? Guest mode keeps it out of your recommendations and Wrapped."

**Why this recommendation:**
"Because you listened to Rain Sounds and Deep Sleep Noise for 41 hours this month."
Action: "This was sleep audio, not my taste"

**Edit confirmation:**
"Got it. Home and your Daily Mixes will update within the hour. Discover Weekly updates on Monday."

**Rewind preview:**
"Go back to your taste from 20 November? Your saves and follows since then stay. 1,820 plays will stop shaping your recommendations."

**Your Taste header:**
"This is what Spotify thinks you like. Tap anything that is not you."

---

## 16) Rollout plan

| Phase | Audience | Scope | Launch gate | Kill switch |
|---|---|---|---|---|
| 0 - Dogfood | Spotify employees | All pillars; royalty parity reconciliation running | 7 consecutive days of 100% royalty parity; Req 2.5 panel passes | Any royalty parity mismatch |
| 1 - Recovery beta | 5% of Premium users in 3 markets (SE, US, IN) | Why sheet and relabel (E1) | Recompute SLO met; support contacts not rising | Listening hours down more than 0.5% vs. control |
| 2 - Modes | Expand to 25% of Premium and Free in those markets | Explicit modes and content-triggered sheets (E2), then detection (E3) | Prompt rate under 1 per user-week; "this is me" rate under 35% | "This is me" rate above 45% for 3 days disables detection only |
| 3 - Your Taste and rewind | All users in launched markets | Your Taste page (E4), rewind (E5) | Zero explicit-action loss in rewind property tests and beta | Any confirmed liked-song or follow loss from rewind |
| 4 - Global and Wrapped | All markets; Wrapped prep window integration | Fix my Wrapped preview in November | Wrapped staging run excludes 100% of relabelled sessions | Wrapped pipeline mismatch |

Each pillar has an independent server-side flag, so detection can be turned off without removing modes, and rewind can be turned off without removing relabel.

---

## 17) Risks and trade-offs

| Risk / trade-off | Choice in this PRD | Cost | Mitigation |
|---|---|---|---|
| Implicit vs. explicit signal | Keep implicit signal as the default, add explicit session labels | Some pollution still slips through when users do not label | Detection suggestions and a 90-day retroactive relabel window |
| Transparency vs. model exposure | Show clusters and reasons, not model features | Coarse view may not explain every recommendation | Use the existing Daylist and Wrapped taxonomy; iterate on labels with research |
| Detection helpfulness vs. surveillance feel | Suggest only, rate-limited, never silent | Lower coverage than automatic reclassification | Strong counter-evidence (saves, follows); "this is me" suppresses for 90 days |
| Manipulation of taste via edits | Allow "more of this" boosts | Users or third parties could try to game artist exposure via mass account edits | Edits only affect the user's own profile; boosts are capped and not fed into global popularity signals |
| Rewind power vs. data loss fear | Reweight, never delete; preserve explicit actions | More complex recompute logic | Preview counts; property tests; 90-day undo |
| Modes vs. per-user profiles | Session modes, not profile pickers | Heavy shared-account users still need care | Family plan switch-account option in Kids mode; profiles remain a separate future option |
| Engagement vs. signal purity | Accept that excluded plays reduce training data volume | Less data for some models | Functional and kids' memories still power their own recommendations |

---

## 18) Open questions

1. **Should Guest mode be the default on Jam?** A Jam is inherently a group choice. Defaulting to Guest would keep party listening clean but may remove useful signal for the host's own adds. Recommendation: Guest for participants' adds, normal for the host's own adds, tested in E3.
2. **How should DJ handle mode changes mid-session?** DJ narration assumes a single listener. In Kids mode, should DJ switch to a kids-appropriate voice and sequence, or pause?
3. **Do advertisers and Free-tier ad targeting respect modes?** Kids-mode sessions on Free raise ad suitability questions. Policy and ads teams need to define whether Kids mode on Free changes ad eligibility.
4. **Should the Your Taste page be shareable?** A shareable taste card could become a mini-Wrapped growth loop, but it also changes what users are willing to admit to.
5. **What is the right snapshot retention?** 90 days covers most pollution incidents seen in support data, but heavy Wrapped-season repair may need the full calendar year. Storage cost versus coverage needs sizing.
6. **Podcasts and audiobooks.** A partner's podcast listening also pollutes show recommendations. v1 modes cover all formats in the signal gate, but Your Taste shows music clusters only. When should podcast and audiobook taste become visible and editable?

---

*All metrics are directional estimates based on publicly observable product behaviour and the source teardown, not internal Spotify data.*
