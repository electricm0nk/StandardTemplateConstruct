# Construct file skeletons

`handover.md`, `workflow-instruction.md` and `intake.md` have their own templates in this folder.
This file gives the skeleton of every other file in a construct: the headings it needs and what goes
under each.

Use the headings as they are. Fill them from what the operator and the predecessor documents
already say — filling a construct is transcription and organisation, not invention. A heading with
nothing to say gets the word "None" and one line that says why.

Files are listed in the order they are written.

---

## `forward-scope-register.md`

Written first when a predecessor construct or release exists. The operator accepts it before
`scope-draft.md` is written. A first construct writes "No predecessor" under each inherited heading.

```markdown
# <construct-id> — Forward-scope register

## Prerequisites
<Committed items that block every cycle until resolved. The first cycle resolves them.>

## Committed
<Work the predecessor handed over by name. Goes straight into scope-draft.md.>

## Structurally implied
<Work the predecessor's shipped surface requires but did not name.>

## Candidates
<Deferred items, backlog entries, open reviews that touch this surface. Not in scope until the
operator picks them.>

## Excluded
<Items the operator deliberately passed over. Listed so nobody re-opens them by accident.>

## Operator picks
<The decisions the operator must make before scope-draft.md: one line per decision, with the
options and a recommendation.>

## Pushed forward from this construct
<Filled during the run. Only an operator ruling adds a row here. Each row names the ruling.>
```

An item the predecessor is still working on is not this construct's until the predecessor hands it
over explicitly.

## `scope-draft.md`

The canonical *what*. Operator sign-off on this file gates every file after it.

```markdown
# <construct-id> — <Construct Title> — Scope draft

> **Operating method:** this construct is run by <dispatch mechanism>. See workflow-instruction.md.

## 0. Preamble
<Why this construct exists, in one paragraph.>

## 1. Intent
<What is true when the construct closes.>

## 2. Definition of Done
<The list everything is judged against. Anything on this list at launch that is not finished is a
blocker — never a deferral.>

## 3. Epics and acceptance criteria
<Criteria numbered 1..N, grouped by epic. Each one can be checked by a command.>

## 4. Out of scope
<What this construct will not do.>

## 5. Planned deferrals
<Each one with its revisit condition, the checker, and the accepted cost.>

## 6. Dispatch model
<Live session or timer. Serial or parallel, in outline. Where the operator gates the run.>

## 7. Sign-off
<Operator, date.>
```

## `decisions.md`

The one place that answers "why did we do X?".

```markdown
# <construct-id> — Decisions

## Decision <N> — <Title>
**Status:** pending operator confirmation | decided <date> by <operator | lead>
**Decision:** <what was decided>
**Why:** <the reason, and the options that lost>
**Revisit:** <deferrals only: condition, checker, accepted cost>
```

Number decisions in order. A changed decision gets a new entry that names the one it replaces; the
old entry stays. A decision still marked *pending* blocks every file that depends on it.

## `technical-design.md`

```markdown
# <construct-id> — Technical design

## 1. Architectural surface
<Data shapes, component and API boundaries.>

## 2. Cross-cutting patterns
<How conflicts and shared concerns are resolved.>

## 3. Files and modules touched
<Real paths. Every path here is checked against the repo before launch.>
```

## `technical-requirements.md`

```markdown
# <construct-id> — Technical requirements

## 1. Pre-launch prerequisites
<What must be true before the first cycle: branch, access, tools, test machines.>

## 2. Normative requirements
<The "must" statements the work is held to.>

## 3. Out of scope
<Technical work this construct does not do.>
```

## `epic-breakdown.md`

Leads with the parallel/serial map. The operator reads the map first; do not bury it in prose.

```markdown
# <construct-id> — Epic breakdown

## Parallel/serial map

| Epic / Cycle | Parallel? | Gated on | Tier | Notes |
|---|---|---|---|---|
| <epic or cycle> | yes / no | <the epic or cycle that must finish first, or none> | <model tier> | <file-touch limits> |

## Cross-construct parallel
<Only when another construct is live: the paths this construct may write and must not touch.>

## Epic <n> — <name>
<Criteria and stories for the epic, each with its work-card ID.>

## Epic <last> — Closure epilogue
<Always the final epic.>
```

## `risks-and-open-questions.md`

```markdown
# <construct-id> — Risks and open questions

## Self-healable
<Problems a cycle fixes inline and carries on.>

## Not self-healable
<Problems that return `blocked-escalated`.>

## Open override flags
<Chassis or overlay rules the operator has overridden for this construct, with the ruling.>

## File-touch partitions
<Paths shared with other live constructs, and who may write them.>

## Open questions
<Each with an owner.>
```

## `acceptance-and-verification.md`

```markdown
# <construct-id> — Acceptance and verification

## Per-criterion map

| Criterion | Accepted when | Verification command | Evidence path |
|---|---|---|---|

## Closure gates
<The final checks. Every criterion at `complete`.>
```

Never write a gate as "complete, or filed as a blocker". That wording lets a construct close over
unfinished work.

## `content-unit-inventory.md`

```markdown
# <construct-id> — Content-unit inventory

## The unit
<What this construct counts: records, endpoints, screens, SKUs. One unit, used everywhere.>

## Baseline
<The measured starting count, the command that produced it, and the commit it ran at.>

## Inventory

| Unit | <column> | <column> | <column> |
|---|---|---|---|
```

## `artifacts/README.md`

```markdown
# <construct-id> — Artifacts

## Layout
<One subfolder per epic: `epic_<n>/`. Receipts are `epic_<n>/<cycle-id>_cycle_receipt.md`.>

## Closure-readiness report
<Filled by the closure epic.>
```

## `references/README.md`

```markdown
# <construct-id> — References

## Doctrine
<Paths to the shipping-code, blocker, deferral and (if used) unattended-mode doctrines.>

## Skills
<The chassis skill, the overlay, companion skills this construct relies on.>

## Build inputs
<Fixtures, pinned data, specifications and other material that a cycle needs, by repo-relative
path. "None" when the code is the only input.>

## Sibling constructs
<Predecessor and any construct live at the same time, by repo-relative path.>

## Retrospectives
<The predecessor's retrospective. This construct's own, added in the closure cycle.>
```

---

## `progress.md` (created by the first cycle)

Not authored before launch. Shown here so that every construct's progress file has the same shape.

```markdown
# <construct-id> — Progress

## Cycle log
<One entry per cycle: cycle ID, status, commit SHA, receipt path.>

## TODO
## DONE
## DISCOVERED
<Work found during the run that nobody planned. Keep it short; more than ten entries is a blocker.>

## Status matrix
<One row per card, normally one criterion: its status (complete | partial | blocked-escalated),
and its tracker card ID when the project uses a card tracker.>

## Open blockers
<Each entry is a request for an operator ruling: what blocks, what was tried, the exact ruling
needed.>
```

Re-fetch and re-read this file immediately before every edit. Other cycles write to it too.

---

## `release-notes.md` (written by the closure epic)

Not authored before launch.

```markdown
# <construct-id> — Release notes — <version>

## What shipped
<One line per change a user can see, in the product's own words.>

## What did not ship
<Each planned deferral, with its revisit condition (`decisions.md`). "None" if there is none.>

## How it was verified
<The closure gate's commands and their results, or the path of the closure cycle's receipt.>
```
