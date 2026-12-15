# stc-01 — Artifacts

## Layout

One subfolder per epic. A receipt is named with its cycle ID and ends in `_cycle_receipt.md`. The
receipt schema is in `workflow-instruction.md` §7.

| Folder | Files |
|---|---|
| `epic_1/` | `c1.1_cycle_receipt.md`, `c1.1b_cycle_receipt.md`, `c1.2_cycle_receipt.md`, `c1.3_cycle_receipt.md`, `field-guide-verify-report.md` |
| `epic_2/` | `c2.1_cycle_receipt.md`, `c2.1b_cycle_receipt.md`, `c2.2_cycle_receipt.md`, `c2.3_cycle_receipt.md`, `companion-verify-report.md` |
| `epic_3/` | `c3.1_cycle_receipt.md`, `c3.2_cycle_receipt.md` |
| `epic_4/` | `c4.1_cycle_receipt.md`, `c4.1b_cycle_receipt.md` |

Twelve receipts for nine planned cycles. Three cycles ran twice: c1.1 returned `partial`, c2.1
returned `blocked-escalated`, and c4.1 returned `partial`.

A verify report is what a verify cycle hands to the operator. The operator reads it before the
review between the two books.

The golden fixtures are not here. They are test inputs, and they live with the tests:
`tests/golden/field-guide/` and `tests/golden/companion/` (`references/README.md`).

## Closure-readiness report

Cycle c4.1 filled the first four rows on 2026-11-03. Cycle c4.1b filled all of them on 2026-11-04.

| Gate | Result | Evidence |
|---|---|---|
| Criteria 1 to 8: the last receipt says `complete` | 8 of 8 | `epic_4/c4.1b_cycle_receipt.md` |
| The other work cards are `Done` | 8 of 8 | the tracker query in `epic_4/c4.1_cycle_receipt.md`, run again by c4.1b |
| Open blockers that are not resolved | 0 of 1 | `progress.md` |
| Planned deferrals: revisit condition met | 0 of 2 | decisions 7 and 10; `epic_4/c4.1b_cycle_receipt.md` |
| Full `scripts/verify.sh` on the code state that merges | 7 of 7 stages green, at `48ae0c7` | `epic_3/c3.2_cycle_receipt.md` |
| Code changed after that run | 0 files | `epic_4/c4.1b_cycle_receipt.md` |
| Retrospective written and cited | yes | `docs/retro/stc-01-two-book-ingest-retrospective.md`; `references/README.md` |
| Worktrees and branches swept | worktrees 0 found, 0 removed; branches 2 found, 2 removed | `epic_4/c4.1b_cycle_receipt.md` |
| Architecture docs current | 2 of 2 topics | `docs/architecture/ingest.md`, `docs/architecture/engine-explain.md` |
| Release notes written, `handover.md` says `closed` | yes | `release-notes.md`, `handover.md` |
| The three document gates | pass | `workflow-instruction.md` §9 |

The first closure cycle, c4.1, stopped at the second row: 7 of 8 cards were `Done`.
