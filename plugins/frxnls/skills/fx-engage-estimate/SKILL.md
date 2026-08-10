---
name: "fx-engage-estimate"
description: "User-initiated only — run solely when the user explicitly invokes $fx-engage-estimate or asks for it by name; never auto-trigger. Step 3 of the consulting engagement loop: turn the audit's gap register into effort scenarios (solo+AI baseline, +N devs modeled from the real dependency graph), wall-clock timelines with the client-dependency tax, and a suggested price range (T&M and fixed framings) built on an interviewed per-prospect rate card. Calibrates against the ledger's estimate-vs-actual history. Produces decision inputs — the bid decision and the final price are the user's."
---

## Codex execution

Before running this workflow, read `../../references/runtime.md` and apply its
Codex-specific delegation, interaction, and model-selection rules. Those rules
override any provider-specific wording that remains below.

# /fx-engage-estimate: gap register + rate card → scenarios + price range

Step 3 of three. Everything here is a **decision input**. The skill computes
scenarios and a defensible range with its reasoning shown; whether to bid and
what to quote are the user's calls. Never present a single number as "the
price".

## Paths — resolve before anything else

Same resolution as the other engagement skills: `$FX_ENGAGEMENT_HOME` → the
path in `~/.frxnls/engagement-home` → first-run setup. All reads and writes
stay under `$ENGAGEMENT_HOME/<slug>/engagement/`; the client's code is not
read at all — if the evidence isn't in the register, the answer is a re-audit,
not an ad-hoc scan that bypasses the evidence discipline.

Templates are read from `../../templates/`.

## Arguments

- `<slug>` — the prospect (ask if ambiguous)
- `--scope "<label>: <gap IDs / description>"` — estimate a reduced or
  alternative scope (the "can we do it for less?" loop). Produces a new dated
  file; never overwrites a previous estimate

## Step 0 — Preconditions

Require `engagement/brief.md`, `engagement/gap-register.md`, and at least one
run report under `engagement/runs/`. Missing → stop and name the step to run
first (`fx-engage-recon` / `fx-engage-audit`). An estimate without the audit
behind it is exactly the guesswork this loop exists to replace.

Read: the brief (the ask + decision inputs), the latest run's report and
scorecard (friction multiplier, strengths — strengths lower effort and belong
in the model too), the gap register, and `$ENGAGEMENT_HOME/_ledger.md` for
calibration history.

## Step 1 — Rate card (interview with suggested defaults)

If `engagement/rates.md` exists: confirm it's still current with one direct
question, and move on.

If not, interview field by field via a direct question to the user — every question
carries a **suggested default** the user accepts or overrides:

- Defaults come from the most recently modified `rates.md` of any *other*
  prospect under `$ENGAGEMENT_HOME` (carry pricing knowledge forward, name the
  source), else from neutral starting points that the user must confirm —
  never invent a plausible-sounding rate silently.
- Fields, from `../../templates/engagement-rates.md`: day
  rate, effective floor, realistic billable days/week, target margin,
  risk-buffer appetite, structure preference.
- Write the answers to `engagement/rates.md` with the defaults' source noted.

## Step 2 — Scope model

Build the work breakdown from the ask and the register — every line traces or
tags:

- **Enablement work** — closing the gaps that block the ask (each line cites
  its gap IDs). Separated out deliberately: it's the risky part, and often the
  part the client can fund, staff, or descope independently.
- **The build proper** — the thing they're actually buying.
- **Integration & coordination** — the work between your code and their team,
  reviews, handoffs.

Each line: best / expected / worst in **AI-assisted dev-days** — estimated
natively, not "traditional days ÷ N" — plus a leverage tag:

- `AI-leveraged` — CRUD, API clients, tests, boilerplate, migrations: heavily
  compressed.
- `human-bound` — design decisions, client coordination, integration
  debugging, store/review processes, waiting on their team: barely compressed
  at all. Estimates that miss this split are systematically wrong in both
  directions.

A line item not grounded in a gap ID or the brief is `[ASSUMED]` and says so.
Count the `[ASSUMED]` lines — the count feeds the risk buffer.

## Step 3 — Scenarios from the dependency graph

Extract dependencies from the scope model (enablement blocks build; UI work
parallelizes; their-team items serialize on their availability). Then:

- **Solo + AI (baseline)** — critical path through the graph; effort total
  and wall-clock separately. Wall-clock carries the **client-dependency tax**
  explicitly: review cycles, approvals, external processes, their team's
  merge latency. Name what you'd be waiting on; on solo consulting
  engagements the calendar is usually dominated by waiting, not building.
- **+1 dev** — only where the graph shows a genuinely parallel track (e.g.
  they staff enablement while you build). Report the honest gain ("~15%, not
  50%") and the coordination overhead added. AI leverage already compressed
  the writing-code part — an extra person mostly parallelizes what was
  already fast and adds meetings to what wasn't.
- **+N devs** — model only if the graph supports it; otherwise one line:
  "does not help; the critical path is serial through <items>."

## Step 4 — Calibration

From the ledger, collect completed engagements with actuals recorded. Compute
the personal estimate-vs-actual multiplier and apply it to the expected
values, stating the sample size. No actuals yet → multiplier 1.0, widen the
best/worst band, and say the estimate is uncalibrated — that sentence is what
makes estimate #4 better than estimate #1, because it creates the incentive
to record actuals.

## Step 5 — Pricing

Cost basis = calibrated expected effort × day rate (from `rates.md`). Then
both framings:

- **T&M** — range from best/worst × rate, your risk ≈ 0, client carries the
  uncertainty. Note the floor.
- **Fixed** — calibrated expected + risk buffer. Buffer scales with the
  audit's friction multiplier band, the `[ASSUMED]`-line count, and the rate
  card's buffer appetite. List the **top 3 assumptions that void the price**
  — these become the proposal's assumptions section verbatim.
- **Value sanity-check** — one paragraph: what is the deliverable plausibly
  worth to this client (revenue enabled, cost displaced, risk retired)?
  If cost-plus lands far below plausible value, flag probable underpricing;
  far above, flag that the bid likely fails on value, whatever the costs say.
  `[ASSUMED]` tags apply here too.
- **Suggested range** — with the reasoning chain visible: effort → calibration
  → cost basis → buffer → range. The user picks the number.

## Step 6 — Write + ledger

Write `engagement/estimates/<YYYY-MM-DD>-<scope-label|full-scope>.md`
containing Steps 2–5 plus a one-page summary up top (scenarios table, range,
void-if assumptions) that can be lifted into a proposal.

Update the ledger entry: stage `estimated`, expected effort, and later
`quoted` once the user decides. Remind — once, briefly — that recording
actuals at completion is what feeds Step 4 next time.

`--scope` re-runs write a new dated file beside the old one; the negotiation
trail is part of the record.

## Anti-patterns

- A single point figure anywhere a range belongs.
- Effort lines that cite no gap ID and carry no `[ASSUMED]` tag.
- "N devs → timeline ÷ N" — scenarios come from the graph or they're
  fiction.
- Scanning the client's code from this skill — evidence gaps go back through
  `fx-engage-audit`.
- Inventing a rate or a market benchmark instead of interviewing.
- Presenting the suggested range as the decision. Bid and price are the
  user's; the skill's job is to make the choice well-informed and the
  reasoning auditable.
