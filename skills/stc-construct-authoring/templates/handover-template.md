---
title: <construct-id> — <Construct Title> — Handover
status: <planning | running | closed>
construct_id: <construct-id>
slug: <construct-slug>
scope: <construct-root>/<construct-slug>
artifact_type: handover
canonical_branch: <branch-name>
board: <board-slug, or none>
target_version: <version>
canonical_source: <construct-root>/<construct-slug> (this folder)
date: <ISO-8601>
---

<!--
  Template for a construct's handover.md — delete this comment in the real file.
  Placeholders: <construct-id> is the construct's ID (default stc-<##>). <construct-slug> is its folder
  name (<construct-id>-<description>). <construct-root> is the folder that holds all constructs (default
  docs/stc). <trunk> is the branch the construct merges into at closure. The project's overlay
  skill, if it has one, supplies the real values.
  "Release package" and "construct" mean the same thing: this folder and the work run from it.
-->

# <construct-id> — <Construct Title> — Handover

> ## ⚠️  OPERATING METHOD — REQUIRED FOR THIS CONSTRUCT  ⚠️
>
> **This construct is operated by `<dispatch mechanism>`: a lead session dispatches one agent per
> cycle and checks each result. It is not a one-shot task, and the lead does not write the
> shipping code itself.** Read `workflow-instruction.md` before doing anything else. For how to
> **create** the dispatch — phase structure, tiering, worked skeleton — see
> `workflow-instruction.md §2.4`. The full per-cycle procedure, orchestration mode, concurrency
> map, dual-audit gate, event-logging discipline, and epic/construct closure steps live in
> `workflow-instruction.md`'s body, authored from the chassis skill's
> `workflow-instruction-template.md`. The scope-draft ([`./scope-draft.md`](./scope-draft.md)) is
> the canonical handoff *what*; the workflow-instruction is the *how*.

This folder is the canonical surface for `<construct-id>`. Everything the construct needs is in this
folder and the in-repo doc tree (sibling construct folders, the project's doctrine/conduct docs, its
architecture docs). The construct is authored here, in the repo, on its own branch, and lives here
from authoring through closure — there is no second copy in a drafting area outside the repo.

## 0. Preamble

**This file is the handover document.** To start the run, or to resume it in a new session, give
the lead this file. It states the operating method (above) and points to everything else:

| The lead needs | It is in |
|---|---|
| What to build, and the definition of done | [`scope-draft.md`](./scope-draft.md) |
| The per-cycle procedure, the model tiers, eligibility checks, self-heal mechanics and any special instructions | [`workflow-instruction.md`](./workflow-instruction.md) |
| Which parts can run at the same time, and which must wait | the map at the top of [`epic-breakdown.md`](./epic-breakdown.md) |
| The inputs that the builds need | [`references/README.md`](./references/README.md), [`technical-design.md`](./technical-design.md) |
| Why a thing was decided | [`decisions.md`](./decisions.md) |
| Where the run is now | [`progress.md`](./progress.md) once the run has started; also the board (§1), if the construct uses a card tracker |

Every other file in the folder is indexed in §2.

## 1. Construct snapshot

| Field | Value |
|---|---|
| Construct ID | `<construct-id>` |
| Slug | `<construct-slug>` |
| Canonical branch | `<branch-name>` (operator directive `<date>`) |
| Board | `<board-slug>` (operator directive `<date>`), or "none": a card tracker is optional |
| Epics / criteria | `<N epics>` / `<N criteria>` |
| Target version | `<version>` |
| Dispatch mechanism | `<dispatch mechanism>`, per `workflow-instruction.md §2` |
| Cadence | `<live session, or a timer with its interval and trigger>` |
| Closure gate | `<branch-name> → <trunk>` merge request; retrospective written + cited; worktree/branch sweep; release-notes generation; architecture-docs refresh (§6) — full sequence in `workflow-instruction.md §11` |

## 2. Files in this folder

| File | Job | Written by |
|---|---|---|
| `intake.md` | The intake list that this package was built from, with the disposition of every item. Absent when intake was kept in the tracker. | operator and lead |
| `scope-draft.md` | Canonical handoff *what* — construct intent, epics, criteria, definition of done | lead with operator; the operator signs it off |
| `forward-scope-register.md` | What the predecessor pushed forward, and what this construct pushes forward by operator ruling | lead with operator |
| `workflow-instruction.md` | Per-cycle launch *how* — eligibility, self-heal, receipt schema | lead |
| `progress.md` | Live cycle-by-cycle progress + status matrix + open blockers | the run (created by the first cycle) |
| `release-notes.md` | What shipped, written at closure | the run (closure epic) |
| `decisions.md` | Construct-specific decision records | lead with operator |
| `technical-requirements.md` | Pre-launch prerequisites + normative requirements | lead |
| `epic-breakdown.md` | Acceptance criteria 1-N grouped across epics | lead |
| `acceptance-and-verification.md` | Closure gates + verification commands + per-criterion artifact map | lead |
| `risks-and-open-questions.md` | Self-healable vs. non-self-healable split; open override flags | lead |
| `technical-design.md` | Architectural surface; component/API shapes; cross-cutting resolution patterns | lead |
| `content-unit-inventory.md` | The unit the construct counts (e.g. parts in a catalogue, SKUs, endpoints, records), the fields recorded per unit, and the measured baseline | lead |
| `artifacts/` | Per-cycle evidence: fixtures, cycle receipts (`artifacts/epic_<n>/<cycle-id>_cycle_receipt.md`) | the run (every cycle) |
| `artifacts/README.md` | Cycle-artifacts index (per-epic subdirectories + closure-readiness report) | lead, when the package is authored |
| `references/` | Doctrine pointers, skill pointers, sibling-construct pointers | lead |
| `references/README.md` | Doctrine / skill / sibling-construct reference index | lead |

## 3. In-repo cross-references

Every reference below is repo-relative. No absolute paths, no home-directory paths, and no paths
outside the repo — they are dead for everyone who reads this folder on another machine.

- **Sibling construct folders** — `../<other-construct-slug>/` for any other in-flight or historical
  construct.
- **Doctrine docs** — wherever this project keeps the shipping-code doctrine (no stubs, no process
  identifiers) and its written stub-exceptions list, the blocker doctrine and the deferral
  doctrine. `references/README.md` holds the exact paths.
- **Build inputs** — fixtures, pinned data and specifications that the cycles need.
  `references/README.md` lists them.
- **Architecture docs** — the project's architecture docs, if it keeps any (the closure epilogue
  §6 obligation re-verifies every touched topic).
- **Agent-conduct file** — the repo's top-level conduct file for coding agents (`AGENTS.md`,
  `CLAUDE.md` or equivalent).

## 4. Relationship to other constructs

- **Sibling constructs** — `../<other-construct-slug>/` for any other in-flight or historical construct.
- **Branch posture** — this construct ships on `<branch-name>`.
- **File-touch partition** — if another construct is live at the same time, name the paths this
  construct may write and the paths it must not touch.

## 5. Build version target

State the version this construct ships as, in the project's own versioning scheme (the overlay names
it). `<construct-id>`'s first concrete value is `<version>` — a real value, read from the project's
version source of truth at launch.

A project with no scheme yet can use this one: `<major>.<minor>.<build>`, where

- **`major`** is `0` until first publish to the trunk/production line, then increments by `1` per
  publish to it;
- **`minor`** is the base digit of the active branch line (e.g. one digit per release train);
- **`build`** is a monotonic counter across all builds on all branches, and never resets.

## 6. Architecture-docs and closure obligation (construct closure epilogue, artifact sub-steps)

This section is the *artifact-level* half of the construct closure epilogue — architecture docs,
release notes, the merge request, and merge-conflict resolution. It fires **once**, as the
construct's own final epic, never per-epic. The *procedural* half — writing and citing the construct's
retrospective, and the full worktree/branch sweep — is defined in `workflow-instruction.md §11`;
both halves are one pipeline, split across these two files only because this file owns the
chassis/artifact shape and that one owns the per-cycle procedure. Do not duplicate either half's
content into the other file; cross-reference instead.

The living architecture documentation, if the project keeps any, is part of this construct's closure
gate. The pipeline is sequential — every sub-step fires regardless of diff content:

1. **Every acceptance criterion `complete`, and every card done?**

   **This is a hard gate, and a filed blocker does not satisfy it** (see the blocker doctrine
   referenced from `references/README.md`). An `## Open blockers` entry is a request for
   an operator ruling — not a disposition and never a closure path; filing one **pauses the
   construct**. A blocker standing between the construct and 100% of its definition of done gets
   **cleared** (decompose it and run the cycles — a large blocker is a sequencing problem, not an
   exemption) or **escalated to the operator** with the specific ruling, write scope, or
   precondition named — never deferred, never handed to a successor construct on the cycle's own
   authority. Never write a closure criterion as "complete *or* filed under `## Open blockers`":
   that phrasing is the defect this doctrine removes.

   If anything is short, **the closure epilogue stops here** — no retrospective, no sweep, **no
   merge request**. Report what is short with the command that shows it, and exit. That is a
   correct outcome for a closure cycle, not a failure. The lead then dispatches the cycles that
   clear what is short, or escalates, and runs the closure cycle again.

   **Between step 1 and step 2, `workflow-instruction.md §11` steps 2–3 fire**: write and cite the
   construct's retrospective, then run the full worktree/branch sweep. Both must be done before step
   4 below opens the merge request — a retrospective or a stray worktree found *after* the merge
   request is open is a correction cycle, not a clean closure.
2. **Architecture docs updated?** If the project keeps living architecture docs, bring every
   topic this construct touched up to date — by hand, or with whatever truth-up tooling the repo
   provides: edit the touched docs in place, remove obsolete statements, refresh any "last
   verified" marker, and run the docs' own verification commands. Record the result in the closure
   cycle's receipt. An empty diff still gets a receipt line — the line IS the audit evidence that
   the gate fired. A project with no architecture docs records "no architecture docs" there and
   moves on.
3. **Release notes, version bump and closed status committed?** Write `release-notes.md`, bump
   the version (§5), and set `status: closed` in this file's frontmatter. Commit all three to
   the construct branch, so that they ride in the merge request.
4. **Merge request open, with no conflicts?** If not, open it. If it conflicts with the trunk,
   fix the conflicts on the construct branch, list the conflicting files in the closure cycle's
   receipt, and run the checks again. A conflict that needs a ruling is `blocked-escalated`.
5. **Merged?** Who merges, and whether an operator gate comes before the merge, is the overlay's
   call. When the overlay gives the lead the merge: merge once the checks are green, then watch
   the post-merge build/release pipeline to green; a red pipeline is a blocker. Otherwise report
   that the merge request is ready, and stop.
6. **Stop — closure is complete.**

The closure cycle's receipt is the durable audit trail; without it, the construct did not run through
the closure pipeline in a verifiable way.

## 7. Authoring the package (before launch)

The package is authored directly in this folder, in the repo, on the construct's branch. The chassis
skill gives the order the files are written in.

Thirteen files must exist, with real content, before the construct is launch-ready (at launch, the
`status` in the frontmatter moves from `planning` to `running`):

- `handover.md`, `scope-draft.md`, `decisions.md`, `forward-scope-register.md`
- `technical-design.md`, `technical-requirements.md`, `epic-breakdown.md`
- `risks-and-open-questions.md`, `acceptance-and-verification.md`, `content-unit-inventory.md`
- `workflow-instruction.md`, `artifacts/README.md`, `references/README.md`

Three more are produced by the run itself: `progress.md` (first cycle), the cycle receipts under
`artifacts/` (every cycle), and `release-notes.md` (closure).

If the folder has an `intake.md`, every item in it has a disposition before launch, and its
closing count adds up.

Every placeholder in the package must be resolved to a real value, or explicitly documented with a
named resolution point (e.g. "resolved at the first cycle of Epic 3"), before the construct is marked
launch-ready. An unresolved `<...>`-style placeholder with no named resolution point is a launch
blocker, not a cosmetic gap. `workflow-instruction.md §9` has the grep that finds them.

## 8. Cross-reference

Paths below are relative to this template inside the chassis skill. In a construct's own `handover.md`,
replace each one with the real location of that file in the project.

- `./workflow-instruction-template.md` — the per-cycle dispatch procedure
  `workflow-instruction.md` is authored from. Distinct scope: this template covers the
  construct folder's file index and construct-snapshot table; that one covers the per-cycle dispatch
  procedure, including its epic wrap-up and construct closure epilogue (the retro-write and
  worktree-sweep half of §6 above). Both must agree on the dispatch mechanism — if one changes,
  check the other.
- `../references/blocker-doctrine.md` — a blocker on the definition of done is cleared or
  escalated, never deferred; `## Open blockers` is a request for an operator ruling, not a closure
  path. Gates §6 step 1 above.
- `../references/deferral-doctrine.md` — the sibling rule for a *planned capability deferral*.
  The test that separates the two: was this scope in the definition of done at launch?
- `docs/retro/` in the project — the event log (`docs/retro/events/`) and the retrospectives
  written at construct closure (§6 / `workflow-instruction.md §11`).
- `../SKILL.md` — the chassis skill this template belongs to, for a session authoring or auditing
  a construct.
