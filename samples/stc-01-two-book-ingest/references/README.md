# stc-01 — References

Every path is relative to the repo root, except the two sibling folders.

## Doctrine

The project's own copies, in `docs/governance/`:

- `docs/governance/shipping-code-doctrine.md` — no stubs and no process identifiers in shipping
  code. The dual-audit gate of `workflow-instruction.md` §6 enforces it.
- `docs/governance/stubs-registry.md` — the written list of stubs that the operator allowed. It
  has no entry for this construct.
- `docs/governance/blocker-doctrine.md` — a blocker on the Definition of Done is cleared or
  escalated. It is never deferred.
- `docs/governance/deferral-doctrine.md` — a planned deferral names its revisit condition, its
  checker and its cost.
- `docs/governance/reserved-fields.md` — the list of fields that the license of the books
  reserves.

The unattended-mode doctrine is not used: the operator can be reached during the run.

## Skills

- `stc-construct-authoring` — the chassis. Load it first.
- `stc-almanac-overlay` — this project's overlay. Load it second.
- `stc-lifecycle-routing` — where work goes when it touches a closed construct.
- Companion skills: `grill-me` for the scope interview of 2026-10-19 and 2026-10-20, and `tdd` for
  the test-first step of each cycle.

## Build inputs

What a cycle needs, other than the code.

| Input | Path | Used by |
|---|---|---|
| The oracle pin | `scripts/oracle-pin.env` (`ORACLE_SHA=5e1b9c7`) | every cycle that cites a figure from the oracle |
| The oracle checkout | made by `scripts/fetch-oracle.sh`; found through `$ORACLE_CORPUS_ROOT` and `$ORACLE_REPO_DIR`. Its local path is never written into a file. | pre-build, verify and parity cycles |
| The oracle run | `scripts/oracle-run.sh` | parity cycles: the only source of expected values |
| The `LICENSE.json` template | `data/corpus/LICENSE.template.json`, from REL-27 | pre-build cycles |
| The reserved-field list | `docs/governance/reserved-fields.md` | pre-build and verify cycles |
| The published records, and the renamed IDs | `data/corpus/core-rules/`, `data/corpus/core-rules/renames.json` | pre-build cycles: the 38 references, and 12 renamed prerequisites |
| The boundary contract | [`boundary-contract.md`](./boundary-contract.md), in this folder | reach cycles, and the operator's front-end work |
| The golden fixtures | `tests/golden/field-guide/`, `tests/golden/companion/` | made by the parity cycles; used by the reach cycles and by the front end's sheet test |
| The test door, and the widest verification | `scripts/run_tests.sh`, `scripts/verify.sh` | every cycle; c3.2 for the full run |
| The retro tool | `scripts/retro.py`, `scripts/retro-schema.json` | every cycle |

## Sibling constructs

- `../REL-27-license-retrofit/` — the predecessor, from before the chassis. It added the license
  schema that this construct uses. `forward-scope-register.md` sorts what it left.
- `../stc-02-five-book-ingest/` — in intake. It has one file, `intake.md`. Forward-scope rows F-1
  and F-2 are its items I-1 and I-2.

## Retrospectives

- **The predecessor.** REL-27 closed before the project installed the event log, so it has no
  retrospective. Its closing note is `../REL-27-license-retrofit/closing-note.md`.
- **This construct.** `docs/retro/stc-01-two-book-ingest-retrospective.md`, written by cycle c4.1b
  from the event log in `docs/retro/events/`. Each of its five changes for the next construct
  names the place where it goes.
