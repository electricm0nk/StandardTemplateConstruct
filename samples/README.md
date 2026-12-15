# Samples

This folder shows what the STC files look like when they are filled in and a run is done.

**It is a simulation.** There is no project called Almanac, and no such run took place. Every
name, number, date, commit SHA, card ID, model ID and address is a stand-in. The method is real:
each file follows the chassis templates and rules, and the numbers agree from file to file.

Do not copy a sample file into your project. Author your construct from the templates in
[`../skills/stc-construct-authoring/templates/`](../skills/stc-construct-authoring/templates/).
Use the samples to see what a finished file looks like.

## What is here

| Folder | What it is | Where it is in the Almanac repo |
|---|---|---|
| [`stc-almanac-overlay/`](stc-almanac-overlay/SKILL.md) | The overlay skill of the project: its branches, test lanes, tracker values and project rules. | The agent's skills folder. It is not in the repo. |
| [`stc-01-two-book-ingest/`](stc-01-two-book-ingest/handover.md) | A complete construct, closed. It has the intake list, the 13 authored files, and the 3 things that the run made: `progress.md`, `release-notes.md` and the receipts under `artifacts/`. | `docs/stc/stc-01-two-book-ingest/`, on the branch `series/9`, at the closure commit. |
| [`stc-02-five-book-ingest/`](stc-02-five-book-ingest/intake.md) | The next construct, still in intake. It has one file. | `docs/stc/stc-02-five-book-ingest/`, on the trunk `develop`. |
| [`retro/`](retro/stc-01-two-book-ingest-retrospective.md) | The event log of the run, and the retrospective that was written from it. | `docs/retro/` |

A path inside a sample file is a path in the Almanac repo. For example,
`docs/stc/stc-01-two-book-ingest/progress.md` is the file `stc-01-two-book-ingest/progress.md`
here.

**Not here:** the Almanac code, its data, its tests and its tracker cards. The predecessor
`REL-27-license-retrofit/` is also not here. The files name these things, and no link goes to them.

## The project, in four lines

- Almanac is a desktop app. It computes a summary sheet from published rule books.
- A construct on the "ingest line" brings books into the app as records, one file for each record.
- The **oracle** is an older program that already computes the same values. Almanac must agree
  with it.
- The license of the books reserves some text. Almanac must not ship that text.

## What happened in the run

| Date | Step | What happened |
|---|---|---|
| 2026-10-05 to 10-15 | Intake | The operator added 7 loose items to `intake.md`. |
| 2026-10-19 to 10-20 | Refine | The operator said "ready". The lead sorted what the predecessor left, and interviewed the operator. 8 decisions. The operator signed the scope. |
| 2026-10-21 | Package | The lead built the package: 13 files, 9 work cards, 12 launch checks. Decision 9 gave the launch values. |
| 2026-10-22 to 10-26 | Run, Epic 1 | The Field Guide: 1,204 records. The first cycle returned `partial`. A verify cycle found a wrong count. The operator reviewed the book. |
| 2026-10-27 to 10-30 | Run, Epic 2 | The Companion. The first cycle returned `blocked-escalated`: 17 records needed a ruling. One cycle of Epic 3 ran beside it. The operator ruled, and the chain went on. |
| 2026-11-02 | Run, Epic 3 | The last build cycle, and the one full verification run. |
| 2026-11-03 to 11-04 | Close | The first closure cycle stopped: one card was not `Done`. The second one closed the construct. |
| 2026-11-04 | After | The lead opened the merge request and merged it. Then the lead put the retrospective's changes into the overlay and into the intake list of `stc-02`. |

12 cycle runs for 9 planned cycles. 11 decisions are on record: 9 before launch, and 2 during the run.

## Where to start

1. [`stc-01-two-book-ingest/intake.md`](stc-01-two-book-ingest/intake.md) — the loose list. Every
   item has a result, and the counts add up.
2. [`stc-01-two-book-ingest/handover.md`](stc-01-two-book-ingest/handover.md) — the handover
   document. A lead that gets this file can start the run.
3. [`stc-01-two-book-ingest/workflow-instruction.md`](stc-01-two-book-ingest/workflow-instruction.md)
   — how each cycle runs: models, parallel map, the audit gate and the receipt.
4. [`stc-01-two-book-ingest/progress.md`](stc-01-two-book-ingest/progress.md) — the cycle log of
   the run.
5. The receipts in [`stc-01-two-book-ingest/artifacts/`](stc-01-two-book-ingest/artifacts/README.md).
6. [`retro/stc-01-two-book-ingest-retrospective.md`](retro/stc-01-two-book-ingest-retrospective.md)
   — what the event log showed, and what changed because of it.

## What to look for

| The rule | Where the sample shows it |
|---|---|
| Nothing on the intake list gets lost. | `stc-01-two-book-ingest/intake.md`: 3 carried + 1 ruled out + 3 pushed forward = 7. |
| `partial` names what is left, and the parts add up. | `artifacts/epic_1/c1.1_cycle_receipt.md`: 29 + 12 = 41 records. |
| The agent that verifies is not the agent that built. | `artifacts/epic_1/c1.2_cycle_receipt.md`: it found a record in the wrong folder, after the builder's own check had passed. |
| A blocker is cleared or escalated. It is never deferred by the agent. | `artifacts/epic_2/c2.1_cycle_receipt.md`, then decision 10 in `decisions.md`, then §13 of `workflow-instruction.md`. |
| A count that moved without work is not progress. | `artifacts/epic_2/c2.1b_cycle_receipt.md`: "reclassification 17", and closure 0. |
| Parallel work needs its own worktree and a base check. | `artifacts/epic_3/c3.1_cycle_receipt.md`. |
| A find outside the cycle's job is written down, not fixed. | `## DISCOVERED` in `progress.md`, then decision 11. |
| A planned deferral names its revisit condition, and a command checks it. | Decision 7 in `decisions.md`, checked in `artifacts/epic_4/c4.1b_cycle_receipt.md`. |
| A closure cycle that finds something short stops. | `artifacts/epic_4/c4.1_cycle_receipt.md`. |
| The retrospective comes from the event log, and its changes go somewhere. | `retro/stc-01-two-book-ingest-retrospective.md` §6, the three marked lines in the overlay, and items I-4 and I-5 in `stc-02-five-book-ingest/intake.md`. |
| The card tracker is optional, and here it is under evaluation. | `retro/stc-01-two-book-ingest-retrospective.md` §5. |

## What was tested, and what was not

- **Tested.** The audit gate and the five extra audits of `workflow-instruction.md` §6 were run on
  small test data, with good cases and bad cases. The event log passes `retro.py validate`. The
  tally in the retrospective is the output of `retro.py summary` on that log.
- **Not tested.** Every command that names Almanac's own code, such as `cargo run`,
  `scripts/run_tests.sh` and `scripts/verify.sh`. That code does not exist. The outputs shown for
  those commands are written by hand.
