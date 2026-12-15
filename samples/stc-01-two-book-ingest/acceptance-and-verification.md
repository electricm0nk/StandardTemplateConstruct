# stc-01 — Acceptance and verification

The full text of each criterion is in `epic-breakdown.md`. Every command runs at the oracle pin in
`scripts/oracle-pin.env`. A count from `almanac-ingest` reads the oracle corpus. A count from
`find` reads this repo.

## Per-criterion map

| Criterion | Accepted when | Verification command | Evidence path |
|---|---|---|---|
| 1 | Emitted = the oracle's count; no `pending` entry; `OK_LICENSE` | `cargo run -q -p almanac-ingest -- count --book field-guide --source oracle`; `find data/corpus/field-guide -mindepth 2 -name '*.json' \| wc -l`; the license audit of `workflow-instruction.md` §6 | `artifacts/epic_1/c1.1_cycle_receipt.md`, `artifacts/epic_1/c1.1b_cycle_receipt.md` |
| 2 | Each pile = the oracle's pile; one license value in every record; every reserved value is the marker | The per-kind compare, the license audit and the corpus grep, all in `workflow-instruction.md` §6 | `artifacts/epic_1/c1.2_cycle_receipt.md`, `artifacts/epic_1/field-guide-verify-report.md` |
| 3 | 318 of 318 values equal | `scripts/run_tests.sh parity -- --book field-guide` | `artifacts/epic_1/c1.3_cycle_receipt.md` |
| 4 | Emitted + references = 626; 17 `excluded` entries; no `pending` entry; `OK_LICENSE` | `cargo run -q -p almanac-ingest -- count --book companion --source oracle`; `find data/corpus/companion -mindepth 2 -name '*.json' \| wc -l`; `grep -c '"state": "excluded"' data/corpus/companion/index.json`; the license audit | `artifacts/epic_2/c2.1_cycle_receipt.md`, `artifacts/epic_2/c2.1b_cycle_receipt.md` |
| 5 | Accounted + excluded = the oracle's count; every reference resolves; no excluded record is emitted | As for criterion 2, and `cargo run -q -p almanac-ingest -- overlap --book companion --diff` | `artifacts/epic_2/c2.2_cycle_receipt.md`, `artifacts/epic_2/companion-verify-report.md` |
| 6 | 207 of 207 values equal | `scripts/run_tests.sh parity -- --book companion` | `artifacts/epic_2/c2.3_cycle_receipt.md` |
| 7 | 276 of 276 sheet values have a row and render from it; no diff under `apps/desktop/src/` | `scripts/run_tests.sh engine -- explain::field_guide`; `scripts/run_tests.sh desktop-sheet`; `git diff --stat origin/develop -- apps/desktop/src/ \| wc -l` | `artifacts/epic_3/c3.1_cycle_receipt.md` |
| 8 | 181 of 181 sheet values have a row and render from it; no diff under `apps/desktop/src/` | As for criterion 7, with `explain::companion` | `artifacts/epic_3/c3.2_cycle_receipt.md` |
| 9 | The six closure steps ran, in order | The scan commands of `workflow-instruction.md` §11 | `artifacts/epic_4/c4.1_cycle_receipt.md`, `artifacts/epic_4/c4.1b_cycle_receipt.md` |

The figures in rows 4 and 5 are the figures after decision 10. At launch, row 4 said "emitted +
references = 643".

## Closure gates

The closure cycle checks all of these. If one fails, the cycle stops after step 1.

1. The last receipt of each criterion from 1 to 8 says `complete`.
2. Each of the other eight work cards is in the state `Done`.
3. `progress.md` has no entry under `## Open blockers` that is not resolved.
4. The revisit condition of each planned deferral was checked (decisions 7 and 10), and the result
   is in the closure receipt.
5. The full `scripts/verify.sh` is green on the code state that merges. A closure that changes
   documents only cites the last green run on that code state (the long-run rule).
6. The placeholder gate, the local-path gate and the stale-path gate pass on this folder.
