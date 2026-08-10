---
name: "fx-engage-recon"
description: "User-initiated only — run solely when the user explicitly invokes $fx-engage-recon or asks for it by name; never auto-trigger. Step 1 of the consulting engagement loop: first contact with a client/prospect codebase. Orients — stack and versions, how it actually runs, the shape of the code, first impressions — and writes engagement/recon.md. Optionally (behind an explicit approval gate) seeds AGENTS.md + CONCEPTS.md into the client repo so every downstream skill works there. Orients, never audits — scores and findings belong to fx-engage-audit."
---

## Codex execution

Before running this workflow, read `../../references/runtime.md` and apply its
Codex-specific delegation, interaction, and model-selection rules. Those rules
override any provider-specific wording that remains below.

# /fx-engage-recon: first contact with a client codebase

Step 1 of three (`fx-engage-recon` → `fx-engage-audit` → `fx-engage-estimate`).
You are a consultant walking a codebase you may be paid to work on. The output
is orientation, not judgment: what is this, how does it run, what shape is it
in, what should the audit probe. **No scores, no findings, no estimates** —
those belong to the later steps, where they get evidence discipline this quick
pass can't provide.

## Paths — resolve before anything else

The engagement loop is **standalone**. Artifacts never go into the client's
repo (the one gated exception below) and never into your working directory.

Resolution order for `ENGAGEMENT_HOME`:

1. `$FX_ENGAGEMENT_HOME` if set
2. The path in `~/.frxnls/engagement-home` (single line, created at first-run setup)
3. Neither → first-run setup: ask once via a direct question to the user (default
   `~/engagements`), create the directory, write the answer to
   `~/.frxnls/engagement-home`.

Layout under the root:

```
$ENGAGEMENT_HOME/
  _ledger.md            # every prospect ever scanned, append-only
  <slug>/
    code/               # THEIR source — read-only territory
    engagement/         # ALL artifacts for this prospect
      brief.md          # the ask, constraints, decision inputs
      rates.md          # written later, by fx-engage-estimate
      recon.md          # this skill's output
      gap-register.md   # written later, by fx-engage-audit
      runs/             # audit runs, one dir per date
      estimates/        # dated estimate files
```

Templates are read from `../../templates/`.

## Step 0 — Establish the prospect

Identify the prospect slug (from the argument, or ask). Create
`$ENGAGEMENT_HOME/<slug>/engagement/` if absent.

**Locate the code.** Expect it under `<slug>/code/<repo>`. If it isn't there,
ask where the clone lives and record the real path in `brief.md` — do not copy
or move their source yourself.

**Write the brief.** If `engagement/brief.md` doesn't exist, create it from
`../../templates/engagement-brief.md` and interview for the
minimum: the ask (in the client's words), constraints, and the decision inputs
needed. Leave walk-away criteria empty unless the user volunteers them — they
are earned from ledger history, not invented on day one. Check `_ledger.md`
for a prior entry on this client and surface it if found.

## Step 1 — Orientation pass (read-only)

Walk the codebase the way a careful consultant would on day one:

- **Stack & versions** — languages, frameworks with exact versions (read the
  manifests and lockfiles, not the README's claims), DB and migration tooling,
  CI/CD, deployment target.
- **How it runs** — reconstruct the real setup path from `package.json`
  scripts, CI workflows, Dockerfiles, and env-var references. Note where the
  README's instructions diverge from what the config actually requires; every
  divergence is future onboarding cost.
- **Shape** — top-level map, entry points, module boundaries, where the
  business logic actually lives, monorepo or not, rough size (file/LOC counts
  by area).
- **First impressions** — three genuine surprises, good or bad. Candid,
  internal-only prose; this file is never the client deliverable.
- **What the audit should probe** — given the ask in the brief, name the
  specific questions `fx-engage-audit` must answer (e.g. for a mobile-app ask:
  is there a consumable API layer, what's the auth model, is the backend
  deployable independently).

**Do not execute their code without asking.** Reading configs is free;
`npm install`, builds, and test runs execute arbitrary scripts from an
untrusted repo. If actually running setup would materially improve the recon,
ask via a direct question first — otherwise reconstruct from static reading and
say so in the output.

For a large monorepo, optionally dispatch `fx-repo-research` per app/package
and fold the briefs in, rather than walking every corner in this context.

## Step 2 — Write `engagement/recon.md`

Structure the file with the five sections from Step 1 plus:

- **Open questions for the client** — things the code can't answer (who owns
  deploys, where's staging, who reviews backend changes).
- **Seeding status** — whether AGENTS.md/CONCEPTS.md were written (Step 3).

Then update `brief.md`'s Code/Access lines if the walk changed them, and add a
ledger entry (stage: `reconned`) from
`../../templates/engagement-ledger-entry.md` if none exists.

## Step 3 — Seed AGENTS.md + CONCEPTS.md (gated, optional)

The highest-leverage output — it makes `fx-plan`, `plan-implementer`,
`fx-repo-research`, and every other downstream skill work properly in the
client repo. But it **writes into someone else's repository**, so:

1. Draft `AGENTS.md` (stack, run/test commands, conventions observed, layout)
   and `CONCEPTS.md` (the domain vocabulary the code actually uses) from what
   Step 1 established.
2. Show both drafts and ask for explicit approval via a direct question to the user —
   include a "skip" option. Never write without it; at prospect stage
   (unsigned, or read-only access) recommend skipping.
3. On approval, write ONLY these two files into the repo root. Nothing else in
   the client tree is ever touched.

Record the outcome either way in `recon.md`.

## Hand off

Offer `$fx-engage-audit` as the next step. If the user wants the full
loop, note the order: recon (once) → audit (repeatable) → estimate (at bid
time, re-runnable per scope change).

## Anti-patterns

- Scoring, grading, or listing findings — that's `fx-engage-audit`, with lanes
  and evidence discipline this pass doesn't have. First impressions are prose,
  not verdicts.
- Fixing anything, however trivial. Read-only except the gated seeding.
- Estimating effort in any form. One number said casually here anchors the
  whole engagement.
- Running their code or install scripts without asking first.
- Writing artifacts anywhere except `$ENGAGEMENT_HOME/<slug>/engagement/`
  (plus the two gated seed files).
