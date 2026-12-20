# PRD: Cursor Agent Scope Guardrails - Blast-Radius Aware Agent Runs

**Product:** Cursor (Agent mode, Trust and Safety layer)
**Author:** Mayank Malviya
**Version:** v1 - Full PRD
**Source teardown:** https://github.com/004mayank/product-teardowns/blob/main/cursor-teardown.md

---

## Version history

| Version | Key additions |
|---|---|
| v1 | Problem statement, goals and non-goals, personas, teardown insights, three solution pillars, data models, API contracts, core loops, funnel, user journeys, requirements with acceptance criteria, event schemas, success metrics, experiment plan, UX copy, rollout plan, risks, open questions |

---

## Context

Agent is Cursor's highest-leverage mode and its highest-risk mode. The teardown describes it as the place where "I need 3 hours" becomes "I need 8 minutes", and also as the place where a single unsolicited change to a shared file can break 12 unrelated pages.

The teardown's edge case 1 is the core of this PRD. A developer asks Agent to "add dark mode support to the settings page". Agent decides the shared `design-tokens.ts` file needs changing, edits it, and the change is item 8 of 9 in the diff panel. The developer accepts all. CI fails across 12 components the developer never asked Agent to touch.

The teardown is explicit about the cause: "The absence of scope constraints is a product gap, not a feature." The diff panel is the only safety mechanism today, and it treats every change as equally important. A one-line copy change and a rewrite of a shared utility imported by 200 files look the same.

This PRD specifies **Agent Scope Guardrails**: a set of product primitives that let a developer declare what Agent is allowed to touch, automatically protect the working tree before Agent starts, and rank every Agent change by blast radius so that review attention goes where the risk actually is.

---

## 1) Problem statement + why now

### The agent trust gap

Agent failures fall into three patterns, ordered by how much trust they destroy:

| Failure pattern | Description | User-visible signal | Business impact |
|---|---|---|---|
| **Scope creep** | Agent modifies files outside the area the developer intended (shared utilities, configs, tokens, schemas) | CI fails on unrelated components after accepting all diffs | Senior engineers stop using Agent on real codebases; Agent becomes a toy for greenfield projects only |
| **Unrecoverable working tree** | Agent runs terminal commands (`npm install`, migrations, `git` operations) that leave the tree in a state the developer cannot easily revert | Developer spends 30+ minutes untangling lockfiles, migrations, or uncommitted work mixed with Agent output | Single-incident permanent churn from Agent mode for the highest-value cohort |
| **Review overload** | Agent produces 9 to 40 file diffs; developer skims and accepts all because no change is flagged as more important than another | No signal at accept time; failure appears later in CI or production | Silent quality erosion; teams add a "no Agent on main" policy |

Scope creep is the most damaging because it hits exactly the users Cursor most needs to win: senior engineers and tech leads working in large, shared codebases. These users are the Business plan buyers and the internal advocates. When they decide Agent is unsafe, they write it into team policy.

### Why now

1. **Agent is the competitive battleground.** The teardown names Windsurf Cascade as "the tightest head-to-head" and calls 2025 to 2026 "the market's defining product battle". Model quality is converging because all players use the same frontier models. The differentiation left is how safely and confidently a developer can hand work to an agent. Trust UX is the moat that a model provider shipping its own IDE cannot copy overnight.

2. **Agent success rate is the ceiling on the North Star.** The teardown estimates Agent task success at ~55% against a 70% target, and lists "Agent destructive action rate under 2%" as a guardrail. Both numbers move with scope control: a constrained Agent fails less often and fails more safely.

3. **Enterprise procurement asks about it directly.** Business and Enterprise buyers ask "what stops the agent from changing our payments code?" Today the honest answer is "the developer's review discipline". Admin-level protected paths turn that into a policy answer.

---

## 2) Goals / non-goals

### Goals

1. Raise **Agent task success rate** (goal achieved without user correction) from an estimated ~55% to **>68%** within 6 months of GA.
2. Cut **out-of-scope modification rate** (Agent runs where at least one accepted change lands outside the declared or inferred scope and is later reverted) from an estimated ~14% to **<5%**.
3. Keep **Agent destructive action rate** (working tree broken with no one-click recovery) **under 1%**, down from an estimated ~2.5%.
4. Increase **Agent runs per weekly active Agent user** from ~3.2 to **>4.5**, by making Agent safe enough to use on real tasks, not just prototypes.
5. Increase **Business plan adoption of team-level Agent policies** to **>40% of Business workspaces** within 2 quarters of launch.

### Non-goals

- Improving the underlying model's planning or coding ability. This PRD changes the boundaries and the review surface, not the model.
- Full sandboxed execution (containers, remote VMs) for Agent terminal commands. That is a separate infrastructure workstream; this PRD uses git-level protection.
- Replacing CI or code review. Guardrails reduce the chance of a bad change reaching CI; they do not certify correctness.
- Changing Tab, Chat, or Composer behaviour. Composer may adopt the blast-radius ranking later; it is out of scope for v1.
- Building a general static analysis or security scanning product.

---

## 3) Target users / personas + JTBD

| Persona | Why scope control matters most | Activation trigger | JTBD |
|---|---|---|---|
| **Senior engineer / tech lead** | Works in large shared codebases where one wrong edit to a shared module breaks other teams. Currently uses Agent only on throwaway branches or not at all | First Agent run where a change to a shared file is flagged as high blast radius and caught before accept | "Let me hand Agent a real task without worrying it will quietly break something I did not ask it to touch" |
| **Professional engineer (IC)** | Uses Agent for feature work daily; skims large diffs under time pressure | First time a 15-file Agent diff is shown sorted by risk, with 2 files flagged and 13 marked low risk | "Tell me which of these changes I actually need to read carefully" |
| **Non-engineer / vibe-coder / technical PM** | Cannot judge which file changes are dangerous; relies entirely on Agent being well behaved | First Agent run where a one-click "restore to before Agent" saves a broken prototype | "If Agent breaks my project, let me get back to where I was in one click" |
| **Enterprise engineering admin** | Must answer security and compliance questions about AI tools changing sensitive code | First time an admin protects `/payments` and `/infra` paths across the team and sees Agent respect it | "Give me a policy I can show security review that controls what the agent can change" |

**Segment priority for rollout:** Pro users in multi-root or large repos first (highest scope-creep incidence), then all Pro users, then Business workspaces with admin policies.

---

## 4) Insights from teardown

1. **The diff panel is the only safety net, and it is flat.** The teardown notes the problematic diff was "item 8 of 9 and appears minor". Every change gets equal visual weight. The fix is ranking review attention, not adding more review.

2. **Scope is a product decision, not an engineering constraint.** The teardown calls for "a scope parameter for Agent runs" and "a visual risk indicator that flags changes to shared or upstream files as high-blast-radius". Both are UX primitives on top of data Cursor already has (the codebase index knows import graphs).

3. **Auto-branch-before-agent is the cheapest high-value fix.** The trade-off table lists "auto-branch-before-agent mode" as the alternative to current autonomy. A checkpoint costs milliseconds and turns an unrecoverable incident into a one-click revert.

4. **Developers who trust Agent on main are the highest-engagement cohort.** The teardown says this directly. Guardrails are not a brake on usage; they are the mechanism for moving more users into that cohort.

5. **Index staleness amplifies scope creep.** Edge case 2 shows the codebase index can be hours stale. A blast-radius score computed from a stale import graph would under-count risk, so the score must be computed against the live working tree at diff time.

6. **`.cursorrules` is already the governance surface.** Teams already encode standards there. Scope rules belong in the same mental model, extended with structured fields rather than a new configuration system.

---

## 5) Solution - three pillars

### Pillar 1: Declared and inferred scope

Every Agent run gets a **scope**: the set of paths Agent may modify without asking.

**How scope is set:**

| Source | Behaviour | Example |
|---|---|---|
| **Explicit** (user) | User adds `@scope` chips in the Agent prompt or picks folders in a scope picker | `@scope src/pages/settings` |
| **Inferred** (default) | Before execution, Agent proposes a scope from the goal text and the files it plans to read; shown as an editable chip row above the run | "Agent plans to change: `src/pages/settings/**`, `src/hooks/useTheme.ts`" |
| **Protected paths** (project or admin) | Paths Agent may never modify without explicit per-change approval; defined in `.cursor/scope.yaml` or Business admin policy | `infra/**`, `db/migrations/**`, `src/payments/**` |

**Out-of-scope behaviour:** When Agent wants to modify a file outside scope, it pauses and asks with a single inline card: "Agent wants to edit `design-tokens.ts` (outside scope, imported by 47 files). Allow once / Allow and add to scope / Skip and continue." Agent does not silently proceed.

**Design constraint:** Inferred scope must be right often enough that the out-of-scope prompt is rare. Target: fewer than 1 out-of-scope prompt per 3 Agent runs on average. If prompts appear on most runs, users will click "Allow" reflexively and the guardrail becomes noise.

### Pillar 2: Automatic checkpoints and one-click restore

Before Agent writes its first file or runs its first command, Cursor creates a **checkpoint**:

1. If the working tree is clean: record the current `HEAD` commit as the checkpoint.
2. If the working tree is dirty: snapshot uncommitted changes into a hidden ref (`refs/cursor/checkpoints/<run_id>`) without touching the user's index or stash.
3. Track every file Agent writes and every terminal command it runs in a run ledger.

**Restore options shown after every run:**

- **Restore all**: return the tree to the checkpoint exactly, including the user's own pre-run uncommitted changes.
- **Restore selected files**: revert specific files to checkpoint state.
- **Keep all**: dismiss.

**Terminal commands:** Commands are classified (read-only, local-reversible, side-effecting). Side-effecting commands (package installs, migrations, network calls, `git push`) always require approval regardless of user settings, and are labelled in the run ledger as "may not be fully reversible by restore".

### Pillar 3: Blast-radius ranked review

Every file change in an Agent run gets a **blast-radius score** (0 to 100) and a tier, and the diff panel sorts by tier first.

**Score inputs:**

| Signal | Weight (v1) | Source |
|---|---|---|
| Fan-in: number of files that import the changed module (live import graph) | 35% | Language server and codebase index, recomputed on the working tree at diff time |
| Changed exported symbols (signatures, types, exported constants) vs. internal-only edits | 25% | AST diff |
| Path class: config, schema, migration, CI, lockfile, shared tokens, auth | 20% | Path rules plus heuristics |
| Outside declared scope | 10% | Scope engine |
| Test coverage of changed lines (if coverage data is available) | 10% | Coverage file if present; neutral otherwise |

**Tiers:**

| Tier | Score | Diff panel treatment |
|---|---|---|
| `high` | >= 70 | Pinned at top; red marker; "Accept all" does not include these files until each is opened or explicitly accepted |
| `medium` | 40 to 69 | Amber marker; included in "Accept all" |
| `low` | < 40 | Collapsed group: "11 low-risk changes" with expand option |

**The key UX change:** "Accept all" becomes "Accept 11 low and medium risk changes". High blast-radius files need one deliberate action each. This directly targets the edge case where a high-risk change was item 8 of 9.

---

## 6) Data models

### `AgentScope`

```json
{
  "scope_id": "scp_9fK2qL",
  "agent_run_id": "agn_3cQ5vW",
  "source": "inferred | explicit | mixed",
  "allowed_globs": ["src/pages/settings/**", "src/hooks/useTheme.ts"],
  "protected_globs": ["infra/**", "db/migrations/**"],
  "protected_source": "project_file | admin_policy | none",
  "user_edited": true,
  "created_at": "2026-12-20T06:10:00Z"
}
```

### `AgentCheckpoint`

```json
{
  "checkpoint_id": "chk_7Hn3pD",
  "agent_run_id": "agn_3cQ5vW",
  "base_commit_sha": "a1b2c3d",
  "dirty_snapshot_ref": "refs/cursor/checkpoints/agn_3cQ5vW",
  "had_uncommitted_changes": true,
  "files_touched": ["src/pages/settings/Theme.tsx", "src/styles/design-tokens.ts"],
  "commands_run": [
    { "command": "npm test -- settings", "class": "read_only", "exit_code": 0 },
    { "command": "npm install clsx", "class": "side_effecting", "approved": true, "exit_code": 0 }
  ],
  "restore_state": "available | partially_reversible | expired",
  "expires_at": "2027-01-03T06:10:00Z"
}
```

### `ChangeRiskAssessment`

```json
{
  "agent_run_id": "agn_3cQ5vW",
  "file_path": "src/styles/design-tokens.ts",
  "blast_radius_score": 84,
  "tier": "high",
  "signals": {
    "fan_in_count": 47,
    "exported_symbols_changed": ["colors.surface", "colors.text"],
    "path_class": "shared_tokens",
    "outside_scope": true,
    "coverage_pct_changed_lines": null
  },
  "scorer_version": "br-heuristic-v1",
  "computed_against": "working_tree",
  "computed_at": "2026-12-20T06:18:22Z"
}
```

### `.cursor/scope.yaml` (project file)

```yaml
version: 1
protected:
  - path: "infra/**"
    reason: "Terraform. Changes go through platform team."
  - path: "db/migrations/**"
    reason: "Migrations must be hand-written and reviewed."
high_risk_paths:
  - "src/styles/design-tokens.ts"
  - "src/lib/auth/**"
default_scope_mode: inferred   # inferred | ask | none
```

---

## 7) API contracts

These are internal contracts between the editor client, the Agent orchestrator, and the Business admin service.

### POST /v1/agent/runs/{run_id}/scope

Sets or updates scope before execution starts.

```json
// Request
{
  "allowed_globs": ["src/pages/settings/**"],
  "source": "explicit"
}

// Response 200
{
  "scope_id": "scp_9fK2qL",
  "effective_allowed_globs": ["src/pages/settings/**"],
  "effective_protected_globs": ["infra/**", "db/migrations/**"],
  "conflicts": []
}

// Response 409 - requested scope overlaps an admin-protected path
{
  "error": "scope_conflicts_with_policy",
  "conflicts": [{ "glob": "src/payments/**", "policy_id": "pol_ENT_22" }]
}
```

### POST /v1/agent/runs/{run_id}/out-of-scope-decision

Records the user's answer to an out-of-scope prompt.

```json
{
  "file_path": "src/styles/design-tokens.ts",
  "decision": "allow_once | allow_and_extend_scope | skip",
  "prompt_shown_at": "2026-12-20T06:15:02Z",
  "decided_at": "2026-12-20T06:15:09Z"
}
```

### POST /v1/agent/runs/{run_id}/restore

```json
// Request
{ "mode": "all | selected", "files": ["src/styles/design-tokens.ts"] }

// Response 200
{
  "restored_files": ["src/styles/design-tokens.ts"],
  "non_reversible_effects": ["npm install clsx (package-lock.json restored; node_modules may differ)"],
  "restore_state": "partially_reversible"
}
```

### PUT /v1/admin/workspaces/{workspace_id}/agent-policy (Business, Enterprise)

```json
{
  "protected_globs": ["src/payments/**", "infra/**"],
  "require_checkpoint": true,
  "side_effecting_commands": "always_ask",
  "allow_user_override_of_protected": false
}
```

Returns 403 for non-admin roles and for non-Business plans.

---

## 8) Core loops

### Loop D (updated) - Instruct -> Scope -> Agent -> Ranked review -> Accept or restore

```
Developer specifies a goal ->
Agent proposes a scope (editable chips) ->
Checkpoint is created silently ->
Agent executes inside scope; pauses on any out-of-scope or protected change ->
Run ends; diff panel shows changes sorted by blast-radius tier ->
Developer opens high-tier files, accepts low and medium in one action ->
If anything is wrong: Restore all or Restore selected ->
Developer trusts Agent with a larger task next time
```

**Reinforcement:** Each run that ends in "Agent stayed in its lane" or "restore saved me" raises the size of task the developer is willing to hand over. The loop metric is not just success rate; it is growth in task size (files changed per accepted run) over a user's first 30 days.

**Key events:** `agent_scope_proposed`, `agent_scope_edited`, `agent_checkpoint_created`, `agent_out_of_scope_prompted`, `agent_review_rendered`, `agent_high_risk_file_opened`, `agent_restore_executed`

### Loop F (new) - Admin policy -> Team trust -> Seat expansion

```
Admin defines protected paths for the workspace ->
Engineers see Agent respect them ("protected by workspace policy") ->
Security review accepts Agent for wider use ->
Agent usage policy loosens from "branches only" to "allowed on main with checkpoints" ->
More engineers adopt Agent; more seats purchased
```

---

## 9) Funnel

### Pro user -> Guardrails adoption

| Stage | Signal | Target |
|---|---|---|
| Exposed | Starts an Agent run with Guardrails enabled | 100% of treatment cohort |
| Sees scope | Inferred scope chips rendered before execution | >95% of runs |
| Engages scope | Edits or confirms scope at least once in first 5 runs | >35% of users |
| Sees ranked review | Run produces at least one `medium` or `high` file | >40% of runs |
| Acts on high risk | Opens a `high` file before accepting | >80% of runs with a `high` file |
| Restore used | Uses restore at least once in 30 days | 15 to 25% of users (too low means unused, too high means Agent quality issue) |
| Retained on Agent | Runs Agent in week 4 | >55% (vs. ~45% est. control) |

### Power calculation for the primary A/B test

- Primary metric: Agent task success rate. Baseline 55%, minimum detectable effect +4 pp, alpha 0.05, power 0.8, two-sided.
- Required sample: ~2,400 Agent runs per arm. At current estimated Agent volume this is reached in under 3 days, but the test runs **14 days** to capture weekly usage patterns and novelty decay.
- Unit of randomisation: **user**, not run, to avoid within-user contamination of review habits.

---

## 10) User journeys

### Happy path - Senior engineer adds dark mode without collateral damage

1. Engineer prompts Agent: "Add dark mode support to the settings page."
2. Agent proposes scope: `src/pages/settings/**`, `src/hooks/useTheme.ts`. Engineer confirms.
3. Checkpoint created against a dirty tree (engineer had two uncommitted files).
4. Agent decides `design-tokens.ts` needs a new token. Pauses: "Agent wants to edit `design-tokens.ts` (outside scope, imported by 47 files)."
5. Engineer clicks **Skip and continue**. Agent adds a local theme override inside the settings folder instead.
6. Review panel shows 5 changes: 0 high, 1 medium (`useTheme.ts`, 6 importers), 4 low.
7. Engineer opens the medium file, accepts all. Tests pass.

**Value delivered:** The exact failure from the teardown's edge case 1 is avoided with one click and no lost work.

**Key events:** `agent_scope_proposed`, `agent_checkpoint_created`, `agent_out_of_scope_prompted` (decision `skip`), `agent_review_rendered`

### Happy path - Vibe-coder recovers a broken prototype

1. Technical PM asks Agent to "switch the app from REST calls to a GraphQL client".
2. Agent runs `npm install` (approved), rewrites 14 files.
3. App does not start. PM cannot tell why.
4. Post-run panel: **Restore all**. One click returns the project, including `package-lock.json`, to the checkpoint. Ledger notes `node_modules` may need `npm install` to match; Cursor offers to run it.
5. PM retries with a narrower goal.

**Value delivered:** A failure that previously meant abandoning the project or asking an engineer for help becomes a 10-second recovery.

### Edge case 1 - Inferred scope is too narrow and prompts fire repeatedly

**Scenario:** A genuine cross-cutting refactor ("rename `userId` to `accountId` everywhere"). Inferred scope covers 3 folders; the change touches 40.

**Failure pattern:** Agent pauses 12 times. Developer gets frustrated and disables Guardrails.

**Mitigation:** After the second out-of-scope prompt in one run, the card offers **"Widen scope to whole repo for this run"**. Goal classifier tags rename and refactor-all goals and proposes repo-wide scope up front, while still keeping protected paths protected and still ranking review by blast radius.

### Edge case 2 - Stale index under-scores blast radius

**Scenario:** A teammate just added 30 new importers of `formatCurrency.ts`. The local index is 4 hours stale.

**Mitigation:** Fan-in is computed from the language server against the live working tree at diff time, not from the embedding index. If the language server is unavailable for that language, the score is marked `confidence: low` and the file is bumped one tier up rather than down. Unknown risk is never shown as low risk.

### Edge case 3 - Side-effecting command that restore cannot undo

**Scenario:** Agent runs a database migration against a local dev database.

**Mitigation:** Migration commands are classified `side_effecting`, always require approval, and the approval card says plainly: "Restore will revert files but cannot undo changes to your database." The run ledger records it so the post-run panel repeats the warning.

---

## 11) Requirements with acceptance criteria

### Req 1 - Scope engine

| ID | Requirement | Priority | Acceptance criteria | Testability |
|---|---|---|---|---|
| 1.1 | Agent proposes an inferred scope before the first write on every run | P0 | Scope chips render before any file write in 100% of runs with Guardrails on; render latency <800ms P95 after goal submission | Automated integration test across 200 goal prompts; production latency from `agent_scope_proposed` |
| 1.2 | Any write outside scope pauses Agent and shows the out-of-scope card | P0 | Zero out-of-scope writes without a recorded `decision` in the run ledger | Ledger reconciliation job; fuzz test with goals designed to provoke scope creep |
| 1.3 | Protected paths can never be written without explicit per-file approval, even with "allow and extend scope" | P0 | Attempted writes to protected globs always produce a prompt; admin policy with `allow_user_override_of_protected: false` blocks the write entirely | Automated policy test matrix (project file, admin policy, both) |
| 1.4 | Scope can be widened to repo-wide for one run after 2 prompts | P1 | Option appears on the 2nd prompt in a run; protected paths still enforced after widening | Automated test |
| 1.5 | Out-of-scope prompt rate stays under 0.35 per run on average | P0 (guardrail) | 7-day rolling average from `agent_out_of_scope_prompted` / `agent_task_started` | Production dashboard with alert |

### Req 2 - Checkpoints and restore

| ID | Requirement | Priority | Acceptance criteria | Testability |
|---|---|---|---|---|
| 2.1 | Checkpoint is created before the first write or command in every run | P0 | 100% of runs have an `AgentCheckpoint`; creation adds <150ms P95 on repos up to 500k files | Load test on large monorepo fixtures |
| 2.2 | Checkpoint never modifies the user's index, stash, or branch | P0 | Before and after `git status --porcelain` and `git stash list` are identical when no Agent writes occur | Automated git state comparison tests |
| 2.3 | Restore all returns tracked files byte-identical to checkpoint, including pre-run uncommitted changes | P0 | Checksum match on 1,000 randomized runs | Automated property test |
| 2.4 | Side-effecting commands always require approval and are labelled non-reversible | P0 | No side-effecting command executes without an approval event; post-run panel lists them | Command classifier test suite (300 commands) with zero false negatives on the side-effecting class |
| 2.5 | Checkpoints retained 14 days, then garbage collected | P1 | Hidden refs older than 14 days pruned; never prunes a checkpoint for an unresolved run | Automated GC test |

### Req 3 - Blast-radius ranked review

| ID | Requirement | Priority | Acceptance criteria | Testability |
|---|---|---|---|---|
| 3.1 | Every changed file gets a score and tier before the review panel renders | P0 | 100% coverage; scoring adds <1s P95 for runs up to 40 files | Production latency on `agent_review_rendered` |
| 3.2 | Fan-in computed against the live working tree, not the embedding index | P0 | Score matches a fresh language-server import count on 500 fixture changes | Automated fixture comparison |
| 3.3 | Unknown-confidence scores bump the file up one tier | P0 | Files with `confidence: low` never render as `low` tier | Unit tests |
| 3.4 | "Accept all" excludes high-tier files until each is opened or individually accepted | P0 | Button label shows the count it applies to; high files remain pending after click | UI automation |
| 3.5 | High-tier precision: at least 60% of high-tier files are rated "worth careful review" by engineers in a labelled study | P1 | Human-labelled set of 400 Agent changes from dogfood | Pre-GA evaluation gate |

---

## 12) Event schemas

### `agent_scope_proposed`

```json
{
  "event": "agent_scope_proposed",
  "properties": {
    "agent_run_id": "string",
    "scope_source": "string - inferred | explicit | mixed",
    "allowed_glob_count": "integer",
    "protected_glob_count": "integer",
    "protected_source": "string - project_file | admin_policy | none",
    "goal_class": "string - feature | bugfix | refactor_all | test | other",
    "latency_ms": "integer"
  }
}
```

### `agent_out_of_scope_prompted`

```json
{
  "event": "agent_out_of_scope_prompted",
  "properties": {
    "agent_run_id": "string",
    "file_path_class": "string - config | schema | migration | shared | app | test",
    "is_protected": "boolean",
    "fan_in_count": "integer",
    "prompt_index_in_run": "integer",
    "decision": "string - allow_once | allow_and_extend_scope | skip | widen_to_repo",
    "decision_latency_ms": "integer"
  }
}
```

### `agent_review_rendered`

```json
{
  "event": "agent_review_rendered",
  "properties": {
    "agent_run_id": "string",
    "files_changed": "integer",
    "high_count": "integer",
    "medium_count": "integer",
    "low_count": "integer",
    "low_confidence_scores": "integer",
    "scorer_version": "string"
  }
}
```

### `agent_restore_executed`

```json
{
  "event": "agent_restore_executed",
  "properties": {
    "agent_run_id": "string",
    "mode": "string - all | selected",
    "files_restored": "integer",
    "minutes_since_run_end": "integer",
    "had_non_reversible_effects": "boolean",
    "restored_file_tiers": "array of string - tiers of restored files"
  }
}
```

The `restored_file_tiers` field is the main signal for scorer quality: if users mostly restore `low`-tier files, the scorer is missing real risk.

---

## 13) Success metrics

### North Star

**Weekly active developers who accept at least one Agent run that changes 5 or more files.** This captures trust, not just usage: a developer only lets Agent make large changes when they believe the guardrails and review surface protect them.

### Input metrics

| Metric | Estimated baseline | Target (6 months post-GA) | Instrumentation |
|---|---|---|---|
| Agent task success rate | ~55% | >68% | `agent_task_completed.success` |
| Out-of-scope modification rate (accepted then reverted within 24h) | ~14% | <5% | `agent_restore_executed` joined with out-of-scope ledger |
| Agent runs per weekly active Agent user | ~3.2 | >4.5 | `agent_task_started` |
| Median files changed per accepted run (day 30 cohort) | ~3 | >5 | `agent_review_rendered` |
| High-tier file open rate before accept | Not measured | >80% | `agent_high_risk_file_opened` |
| Business workspaces with an Agent policy | 0 | >40% | Admin policy service |

### Guardrail metrics

| Metric | Threshold | Window | Risk if breached |
|---|---|---|---|
| Agent time-to-first-write P95 | No more than +1.5s vs. control | 7-day | Guardrails make Agent feel slow; users switch to Windsurf or Claude Code |
| Out-of-scope prompts per run | <0.35 average | 7-day | Prompt fatigue; reflexive "Allow" clicks |
| Guardrails disable rate | <8% of exposed users | 14-day | Feature is perceived as friction |
| Agent destructive action rate | <1% of runs | 30-day | Core safety promise broken |
| Review panel time per run | No more than +20% vs. control | 14-day | Ranking adds reading load rather than focusing it |

---

## 14) Experiment plan

| Experiment | Hypothesis | Arms | Primary metric | Decision rule |
|---|---|---|---|---|
| E1: Checkpoints only | Silent checkpoints with restore raise Agent retention without any added friction | Control vs. checkpoints | Week-4 Agent retention | Ship if +3 pp and no latency guardrail breach |
| E2: Ranked review | Tiered diff panel improves task success by focusing review | E1 treatment vs. E1 + ranked review | Agent task success rate | Ship if +4 pp, review time within +20% |
| E3: Inferred scope with prompts | Scope prompts cut out-of-scope modifications without causing fatigue | E2 treatment vs. E2 + scope | Out-of-scope modification rate | Ship if halved and prompt rate <0.35 per run |
| E4: Accept-all behaviour | Excluding high-tier files from accept-all raises high-tier open rate | Accept-all includes all vs. excludes high | High-tier open rate, task success | Ship if open rate >80% and no disable-rate breach |

Experiments are sequenced (E1 to E4) so each pillar's value is measured on its own before stacking.

---

## 15) UX copy

**Scope chip row (above Agent run):**
"Agent plans to change these areas. Edit to narrow or widen."

**Out-of-scope card:**
"Agent wants to edit `design-tokens.ts`. This file is outside the scope you set and is used by 47 other files."
Buttons: "Allow once" / "Allow and add to scope" / "Skip and continue"

**Protected path card:**
"`src/payments/` is protected by your workspace policy. Agent cannot change it in this run."

**Review panel header:**
"2 changes need a careful look. 11 low-risk changes are grouped below."

**Accept button:**
"Accept 11 lower-risk changes" (high-risk files listed above with individual Accept buttons)

**Post-run restore bar:**
"Not what you wanted? Restore everything to how it was before this run."

**Non-reversible warning:**
"Restore will revert files but cannot undo package installs or database changes made by this run."

---

## 16) Rollout plan

| Phase | Audience | Scope | Launch gate | Kill switch |
|---|---|---|---|---|
| 0 - Dogfood | Cursor internal engineering | All three pillars | 400-change labelled study passes Req 3.5 | Any data-loss bug in restore |
| 1 - Beta | 5% of Pro users in repos over 2k files | Checkpoints + ranked review (E1, E2) | Restore integrity 100% on property tests; latency guardrail holds | Destructive action rate above control |
| 2 - Pro GA | All Pro users | Add inferred scope (E3, E4) | Prompt rate <0.35; disable rate <8% | Disable rate >12% for 3 days |
| 3 - Business | Business and Enterprise workspaces | Admin policy, protected paths, audit export of run ledgers | 10 design-partner admins sign off | Policy bypass bug |

---

## 17) Risks and trade-offs

| Risk / trade-off | Choice in this PRD | Cost | Mitigation |
|---|---|---|---|
| Safety vs. speed | Add a scope step and pause on out-of-scope writes | Slower time-to-first-write; possible frustration | Inferred scope by default (no typing needed); repo-wide widen option |
| Heuristic scorer vs. learned model | Start with a transparent heuristic | Lower precision than a learned model | Log restores by tier to build training data for a v2 learned scorer |
| Git-level checkpoints vs. full sandbox | Git refs only | Cannot undo external side effects | Classify and always ask for side-effecting commands; label clearly |
| Admin control vs. developer autonomy | Admins can block overrides | Developers may feel micromanaged | Default policy allows override; blocking is opt-in per path |
| Hiding low-risk diffs vs. full transparency | Collapse low tier | A real bug could hide in a collapsed file | Low tier is collapsed, never hidden; one click expands; restore covers misses |

---

## 18) Open questions

1. **Should blast-radius ranking extend to Composer and Chat apply?** The same flat-diff problem exists in Composer multi-file generations. Recommendation: measure E2 first, then port if the lift holds.
2. **Learned scorer timeline.** How many labelled restore events are needed before a learned model beats the heuristic? Working estimate is 50k runs with restore or accept labels.
3. **Should run ledgers be exportable for compliance?** Enterprise buyers may want an audit trail of what Agent changed and who approved it. This could be the Phase 3 enterprise differentiator.
4. **Remote and background agents.** As Cursor moves Agent runs to the cloud, do checkpoints move to server-side branches, and does scope enforcement move to the orchestrator?
5. **Default for vibe-coders.** Should non-engineer users get a stricter default (scope always confirmed, all medium files opened) given they cannot judge risk themselves?

---

*All metrics are directional estimates based on publicly observable product behaviour and the source teardown, not internal Cursor data.*
