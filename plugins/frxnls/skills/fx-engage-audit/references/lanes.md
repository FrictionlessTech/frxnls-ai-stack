# Audit lane briefs

Hand the relevant section to each `fx-engage-auditor` subagent verbatim,
prefixed with the engagement context (brief ask + recon probe list +
`--engagement` argument) and the code root path. Every lane obeys the evidence
discipline rules in SKILL.md Step 2 (tagging, counts-anchored scoring,
strengths quota, blindness to other lanes and prior runs).

Every lane ends with the same four sections:
1. **Score** — 0–10, justified only by the lane's own counts. If the counts
   are ambiguous, score the counts you have and say what's missing — never
   round a vibe.
2. **Proposed gaps** — each with evidence, severity, and an
   engagement-impact line tied to the ask. Lane-file-only observations (style
   nits, non-blocking oddities) stay out of this section.
3. **Strengths** — at least one, evidenced, or "looked, found none".
4. **Unknowns** — each with what would resolve it (often: a question for the
   client team, not more scanning).

The engagement context is a lens, not a fence: scan the whole codebase, but
weight probes and severity by what the ask touches. A broken area the
engagement never goes near is MEDIUM at most; a mediocre area on the critical
path of the ask is the headline.

---

## Lane 1 — Architecture (`architecture.md`)

Does the real structure match the claimed one, and can it support the ask?

- Map the actual module boundaries from imports/dependencies, not from
  directory names or README diagrams. Name the places where the claimed
  boundary is violated [CITED].
- Layering: where does business logic actually live — server, client, views,
  stored procedures? Count files that mix concerns [COUNTED].
- God objects / hairballs: files over ~800 lines, modules everything imports,
  cyclic dependencies [COUNTED].
- **Engagement probes** — derive from the context. For a
  second-client-on-this-backend ask (mobile app, public API, integration):
  does a consumable API layer exist, or is logic trapped in server-rendered
  views? Is auth session/cookie-bound or token-ready? Is the backend
  deployable independently of the web frontend? Pagination and rate-limiting
  posture on the endpoints the new client would consume?
- Extension seams: where would the ask's new code attach, and does a seam
  exist or would one need to be cut?

## Lane 2 — Test health (`test-health.md`)

Not "do tests exist" — do they cover the money paths, run in CI, and assert
anything?

- Inventory: test files, framework, runner config [COUNTED]. Coverage tooling
  present? Last known figure, if recorded anywhere [CITED].
- **Money paths**: from the engagement context, name the 3–5 flows the
  engagement will depend on (auth, payments, the endpoints a new client would
  consume). For each: tested / partially / untested [CITED to the test files
  or their absence].
- Assertion quality: sample tests on those paths — do they assert behavior,
  or just "renders without crashing"? Count trivial-assertion tests in the
  sample [COUNTED].
- CI: do tests actually run and gate merges (`.github/workflows` or
  equivalent), or exist ornamentally? Skipped/quarantined tests [COUNTED].
- Test-to-code ratio by area — where is the codebase load-bearing but naked?

## Lane 3 — Code quality (`code-quality.md`)

Are standards present **and enforced**, and how painful is change?

- Lint/format config present [CITED] — and enforced (CI step, pre-commit
  hook), or decorative? The gap between configured and enforced is the
  finding.
- Type discipline where applicable: `any` count, `@ts-ignore`/`# type:
  ignore` count, strictness flags in config [COUNTED].
- Duplication: obvious copy-paste families [CITED examples, COUNTED].
- Complexity concentration: longest functions/files on the paths the ask
  touches [COUNTED].
- `TODO`/`FIXME`/`HACK` density and age (blame a sample) [COUNTED].
- Consistency: does the code read as one team's style or five eras of
  drive-by patches? Cite contrasting examples.

## Lane 4 — Security (`security.md`) — DELEGATED

Not run by `fx-engage-auditor`. The orchestrator spawns the
`fx-security-audit` skill (daily mode, engagement-scoped where useful) and its
report lands here unchanged — confidence gates, FP filter, disclaimer and all.
The only addition: a closing lane score derived from its own findings table
(10 = no findings; CRITICALs pull toward 0; score justified by the counts of
findings per severity).

## Lane 5 — Dependencies & licenses (`deps-licenses.md`)

EOL frameworks, abandoned packages, and copyleft poison.

- Framework/runtime versions vs current LTS: versions behind, EOL dates
  [CITED to manifests + release calendars if network access permits, else
  [ASSUMED] with the manifest fact].
- Direct deps: unmaintained (no release in 2+ years), deprecated, or
  fork-of-a-fork packages [COUNTED].
- Run the native audit tool if present (`npm audit` etc.) — read-only
  invocation only; if it would install anything, report `SKIPPED` instead.
- **Licenses**: scan direct production deps for GPL/AGPL/SSPL-family licenses
  in what is presumably a proprietary client codebase [COUNTED, CITED]. This
  is a business liability finding, severity HIGH by default — flag, don't
  lawyer; recommend the client confirm with counsel.
- Lockfile present and tracked; install scripts in prod deps (note for the
  security lane's territory — cite, don't duplicate).

## Lane 6 — Delivery & ops (`delivery-ops.md`)

Can this be changed, shipped, observed, and rolled back safely?

- CI: green on default branch? Duration? Flaky-retry patterns in recent runs
  [CITED to workflow files/history where visible].
- Deploy story: how does code reach production — automated pipeline, manual
  steps in a wiki, or tribal knowledge? [CITED]
- Environments: staging/preview present? Can a second client (per the ask) be
  pointed at a non-prod backend?
- Migration safety: how are schema changes applied, is there a rollback
  path, evidence of destructive migrations in history [CITED].
- Observability: error tracking, logs, metrics — wired and current, or dead
  DSNs and empty dashboards [CITED].
- Feature flags / kill switches; release cadence from git history [COUNTED].

## Lane 7 — History & hotspots (`history-hotspots.md`)

Where do churn and complexity concentrate, and what's the bus factor? Pure
`git log` archaeology — cheap and high-signal.

- **Hotspots**: top files by commit count over the last 12–24 months crossed
  with size/complexity [COUNTED, show the command]. The intersection is where
  the ask's work will hurt.
- **Bus factor**: per major area, dominant-author share and that author's
  most recent commit [COUNTED]. "One author wrote 80% of payments and last
  committed 14 months ago" is a headline finding.
- Team shape over time: active committers per quarter — steady team, eras of
  churn, or a solo maintainer? [COUNTED]
- Commit hygiene: message quality, revert frequency, force-push scars, direct
  commits vs PRs [COUNTED sample].
- Stability of the areas the ask touches: churning weekly (moving target) or
  frozen for years (nobody dares)? Both shapes matter; name which.

## Lane 8 — Docs & onboarding (`docs-onboarding.md`)

Does the documented setup match reality, and what does ramp-up cost?

- README setup path vs what the config actually requires (recon may have
  started this — verify independently, statically): missing env vars,
  undocumented services, steps that reference dead tooling [CITED].
- Docs inventory: architecture docs, ADRs, runbooks, API docs
  (OpenAPI/GraphQL schema?) — present, and **dated**: last touched vs how much
  the code moved since [COUNTED via git].
- For the ask specifically: is the surface the engagement builds on
  documented (e.g. API docs for a new-client ask), or reverse-engineering
  territory?
- Onboarding cost estimate in *days-to-first-PR* terms — banded
  ([DERIVED] from the gaps above), not falsely precise.
- Knowledge silos: cross-check with the hotspots lane's territory is not
  allowed (blind lanes) — instead note where docs are the *only* alternative
  to asking the one dominant author, from this lane's own evidence.
