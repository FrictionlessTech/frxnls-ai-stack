# Gap register: <client name>

**Baseline run:** <date of first audit run>
**Last updated:** <date of latest audit run>

The living spine of the engagement. Audit runs update statuses on **stable
IDs**; estimates cite IDs as line items; monthly reports diff statuses for
attribution. IDs are never renumbered and never reused — a fixed gap keeps its
ID and its history.

**ID format:** `<LANE>-<NN>` — ARCH, TEST, QUAL, SEC, DEPS, OPS, HIST, DOCS.
**Status:** `open` | `fixed` | `accepted` (client chose to live with it) |
`regressed` (was fixed, broke again) | `new` (first seen this run — becomes
`open` next run).

## Summary

| ID | Title | Sev | Size | Status | First seen | Last change |
|---|---|---|---|---|---|---|
| ARCH-01 | <short title> | HIGH | L | open | <run date> | <run date> |

## Gaps

### <ID>: <title>
- **Lane:** <lane file that found it>
- **Severity:** CRITICAL | HIGH | MEDIUM | LOW
- **Size:** S | M | L | XL — <AI-assisted effort to close, sized by the
  estimate step; the audit only proposes>
- **Status:** <status> (as of <run date>)
- **Evidence:** <verbatim path:line and/or [COUNTED] figures — a gap without
  evidence doesn't enter the register>
- **Engagement impact:** <what this blocks, taxes, or risks for the ask
  specifically — not generic code criticism>
- **Attribution trail:** <on status changes: what changed, per git history —
  "fixed in <sha> (ours)" / "regressed in <sha> (client team)">
