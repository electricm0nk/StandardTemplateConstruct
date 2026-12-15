---
title: "stc-01 — Two-book ingest: Field Guide and Companion — Handover"
status: closed
construct_id: stc-01
slug: stc-01-two-book-ingest
scope: docs/stc/stc-01-two-book-ingest
artifact_type: handover
canonical_branch: series/9
board: Almanac stc-01
target_version: 0.9.432
canonical_source: docs/stc/stc-01-two-book-ingest (this folder)
date: 2026-10-21
---

# stc-01 — Two-book ingest: Field Guide and Companion — Handover

> ## ⚠️  OPERATING METHOD — REQUIRED FOR THIS CONSTRUCT  ⚠️
>
> **This construct is operated by a scripted dispatch tool in the harness: a lead session
> dispatches one agent per cycle and checks each result. It is not a one-shot task, and the lead
> does not write the shipping code itself.** Read `workflow-instruction.md` before doing anything else. For how to
> **create** the dispatch — phase structure, tiering, worked skeleton — see
> `workflow-instruction.md §2.4`. The full per-cycle procedure, orchestration mode, concurrency
> map, dual-audit gate, event-logging discipline, and epic/construct closure steps live in
> `workflow-instruction.md`'s body, authored from the chassis skill's
> `workflow-instruction-template.md`. The scope-draft ([`./scope-draft.md`](./scope-draft.md)) is
> the canonical handoff *what*; the workflow-instruction is the *how*.

This folder is the canonical surface for `stc-01`. Everything the construct needs is in this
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
| Where the run is now | [`progress.md`](./progress.md); also the board `Almanac stc-01` (§1) |

Every other file in the folder is indexed in §2.

## 1. Construct snapshot

| Field | Value |
|---|---|
| Construct ID | `stc-01` |
| Slug | `stc-01-two-book-ingest` |
| Status | `closed` on 2026-11-04, by cycle c4.1b |
| Canonical branch | `series/9` (operator directive 2026-10-21, decision 9) |
| Board | `Almanac stc-01` (operator directive 2026-10-21, decision 9). Epic card `ALM-140`. Work cards `ALM-141` to `ALM-149`. |
| Epics / criteria | 4 / 9 |
| Target version | `0.9.432` |
| Dispatch mechanism | a scripted dispatch tool in the harness, per `workflow-instruction.md §2` |
| Cadence | a live lead session; no timer |
| Closure gate | `series/9 → develop` merge request; retrospective written + cited; worktree/branch sweep; release-notes generation; architecture-docs refresh (§6) — full sequence in `workflow-instruction.md §11` |

## 2. Files in this folder

| File | Job | Written by |
|---|---|---|
| `intake.md` | The intake list that this package was built from, with the disposition of every item. | operator and lead |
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
| `content-unit-inventory.md` | The unit that the construct counts (the record), the measured baseline, and the counts at closure | lead |
| `artifacts/` | Per-cycle evidence, under `artifacts/epic_1/` to `artifacts/epic_4/`: one receipt for each cycle, and the two verify reports | the run (every cycle) |
| `artifacts/README.md` | Cycle-artifacts index (per-epic subdirectories + closure-readiness report) | lead, when the package is authored |
| `references/` | Doctrine pointers, skill pointers, build inputs, sibling-construct pointers | lead |
| `references/README.md` | Doctrine / skill / build-input / sibling-construct reference index | lead |
| `references/boundary-contract.md` | A build input: the contract between the engine and the front end for explanation rows | lead |

## 3. In-repo cross-references

Every reference below is repo-relative. No absolute paths, no home-directory paths, and no paths
outside the repo — they are dead for everyone who reads this folder on another machine.

- **Sibling construct folders** — `../REL-27-license-retrofit/` (the predecessor) and
  `../stc-02-five-book-ingest/` (in intake).
- **Doctrine docs** — `docs/governance/`: the shipping-code doctrine (no stubs, no process
  identifiers), the stubs registry, the blocker doctrine and the deferral doctrine.
  `references/README.md` holds the exact paths.
- **Build inputs** — fixtures, pinned data and specifications that the cycles need.
  `references/README.md` lists them.
- **Architecture docs** — `docs/architecture/` (the closure epilogue §6 obligation re-verifies
  every touched topic).
- **Agent-conduct file** — `AGENTS.md`, at the repo root.

## 4. Relationship to other constructs

- **Sibling constructs** — `../REL-27-license-retrofit/` is the predecessor: this construct uses its
  license schema. `../stc-02-five-book-ingest/` is in intake: rows F-1 and F-2 of
  `forward-scope-register.md` go to it.
- **Branch posture** — this construct ships on `series/9`, cut from `develop`.
- **File-touch partition** — no other construct is live. This construct does not write
  `apps/desktop/src/` (decision 5).

## 5. Build version target

`stc-01` ships as `0.9.432`. The scheme is the overlay's (section 10): major, series, build.

- **major** is `0`: nothing is published to `main` yet.
- **series** is `9`: the builds of this construct come from `series/9`.
- **build** is `432`: `develop` was at `0.8.431` at launch
  (`git describe --tags --abbrev=0 origin/develop`), and the merge of this construct is the next
  build. All branches share the counter, so the closure cycle reads it again before it writes the
  release notes.

The closure epic sets no version value. The merge pipeline stamps the build.

## 6. Architecture-docs and closure obligation (construct closure epilogue, artifact sub-steps)

This section is the *artifact-level* half of the construct closure epilogue — architecture docs,
release notes, the merge request, and merge-conflict resolution. It fires **once**, as the
construct's own final epic, never per-epic. The *procedural* half — writing and citing the construct's
retrospective, and the full worktree/branch sweep — is defined in `workflow-instruction.md §11`;
both halves are one pipeline, split across these two files only because this file owns the
chassis/artifact shape and that one owns the per-cycle procedure. Do not duplicate either half's
content into the other file; cross-reference instead.

The living architecture documentation in `docs/architecture/` is part of this construct's closure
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
2. **Architecture docs updated?** Bring every topic in `docs/architecture/` that this construct
   touched up to date — by hand, or with whatever truth-up tooling the repo
   provides: edit the touched docs in place, remove obsolete statements, refresh any "last
   verified" marker, and run the docs' own verification commands. Record the result in the closure
   cycle's receipt. An empty diff still gets a receipt line — the line IS the audit evidence that
   the gate fired.
3. **Release notes, version and closed status committed?** Write `release-notes.md`, read the
   version again (§5: this epic sets no version value), and set `status: closed` in this file's
   frontmatter. Commit them to the construct branch, so that they ride in the merge request.
4. **Merge request open, with no conflicts?** If not, open it. If it conflicts with `develop`,
   fix the conflicts on the construct branch, list the conflicting files in the closure cycle's
   receipt, and run the checks again. A conflict that needs a ruling is `blocked-escalated`.
5. **Merged?** The lead merges `series/9` into `develop` once the checks are green (overlay,
   section 3), then watches the push pipeline on `develop` to green. A red pipeline is a blocker.
   The gates after that, `develop` → `test` and `test` → `main`, are the operator's. The lead
   never opens or merges those requests.
6. **Stop — closure is complete.**

The closure cycle's receipt is the durable audit trail; without it, the construct did not run through
the closure pipeline in a verifiable way.

## 7. Authoring the package (before launch)

The package is authored directly in this folder, in the repo, on the construct's branch. The chassis
skill gives the order the files are written in.

Thirteen files must exist, with real content, before the construct is launch-ready (at launch, the
`status` in the frontmatter moves from `planning` to `running`). All thirteen existed at commit
`e4a7c10` on 2026-10-21:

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
launch-ready. An unresolved angle-bracket placeholder with no named resolution point is a launch
blocker, not a cosmetic gap. `workflow-instruction.md §9` has the grep that finds them.

## 8. Cross-reference

- The chassis skill `stc-construct-authoring` and the overlay `stc-almanac-overlay`, in the agent's
  skills folder. This file was authored from the chassis template `handover-template.md`, and
  `workflow-instruction.md` from `workflow-instruction-template.md`. Both files must agree on the
  dispatch mechanism — if one changes, check the other.
- `docs/governance/blocker-doctrine.md` — a blocker on the definition of done is cleared or
  escalated, never deferred; `## Open blockers` is a request for an operator ruling, not a closure
  path. Gates §6 step 1 above.
- `docs/governance/deferral-doctrine.md` — the sibling rule for a *planned capability deferral*.
  The test that separates the two: was this scope in the definition of done at launch?
- `docs/retro/` — the event log (`docs/retro/events/`) and the retrospective of this construct
  (`docs/retro/stc-01-two-book-ingest-retrospective.md`).
