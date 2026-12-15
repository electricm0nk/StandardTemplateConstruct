# stc-01 — Progress

## Cycle log

| Date | Cycle | Card | Status | Commit | Receipt, or note |
|---|---|---|---|---|---|
| 2026-10-22 | c1.1 | `ALM-141` | partial | `9d3f6b2` | `artifacts/epic_1/c1.1_cycle_receipt.md`. 1,163 of 1,204 records. |
| 2026-10-23 | c1.1b | `ALM-141` | complete | `3b7e1d4` | `artifacts/epic_1/c1.1b_cycle_receipt.md`. Cycle c1.2 corrected its per-folder counts. |
| 2026-10-23 | c1.2 | `ALM-142` | complete | `c05a9e8` | `artifacts/epic_1/c1.2_cycle_receipt.md` |
| 2026-10-26 | c1.3 | `ALM-143` | complete | `71f2ac6` | `artifacts/epic_1/c1.3_cycle_receipt.md`. Epic 1 wrap-up. |
| 2026-10-26 | operator review | `ALM-140` | approved | none | The operator's comment on the epic card: the Field Guide is ready, start the Companion. |
| 2026-10-27 | c2.1 | `ALM-144` | blocked-escalated | `a8d40f3` | `artifacts/epic_2/c2.1_cycle_receipt.md`. 17 records need a ruling. |
| 2026-10-27 | c3.1 | `ALM-147` | complete | `5c9be27` | `artifacts/epic_3/c3.1_cycle_receipt.md`. Ran beside c2.1. |
| 2026-10-28 | operator ruling | `ALM-144` | decided | none | Decision 10. The lead amended criteria 4 and 5: `workflow-instruction.md` §13. |
| 2026-10-28 | c2.1b | `ALM-144` | complete | `e16b7d9` | `artifacts/epic_2/c2.1b_cycle_receipt.md` |
| 2026-10-29 | c2.2 | `ALM-145` | complete | `0f84c3a` | `artifacts/epic_2/c2.2_cycle_receipt.md` |
| 2026-10-29 | operator ruling | `ALM-140` | decided | none | Decision 11: the discovery of cycle c3.1 goes to the sheet line. |
| 2026-10-30 | c2.3 | `ALM-146` | complete | `b62d915` | `artifacts/epic_2/c2.3_cycle_receipt.md`. Card update pending. Epic 2 wrap-up. |
| 2026-11-02 | c3.2 | `ALM-148` | complete | `48ae0c7` | `artifacts/epic_3/c3.2_cycle_receipt.md`. The full `scripts/verify.sh` is green. Epic 3 wrap-up. |
| 2026-11-03 | c4.1 | `ALM-149` | partial | `d97f2e5` | `artifacts/epic_4/c4.1_cycle_receipt.md`. The closure stopped after step 1: one card was not `Done`. |
| 2026-11-04 | c4.1b | `ALM-149` | complete | `2f6a8b3` | `artifacts/epic_4/c4.1b_cycle_receipt.md`. All six closure steps. |

## TODO

None. Every cycle of `epic-breakdown.md` has run.

## DONE

- Criterion 1 — cycles c1.1 and c1.1b.
- Criterion 2 — cycle c1.2.
- Criterion 3 — cycle c1.3.
- Criterion 4 — cycles c2.1 and c2.1b, with the amendment of decision 10.
- Criterion 5 — cycle c2.2.
- Criterion 6 — cycle c2.3.
- Criterion 7 — cycle c3.1.
- Criterion 8 — cycle c3.2.
- Criterion 9 — cycles c4.1 and c4.1b.

## DISCOVERED

One entry.

- 2026-10-27, cycle c3.1: the summary sheet cuts option names that are longer than 40 characters.
  14 of 611 Field Guide option names are longer. The cut is in the front end's layout code, which
  is outside this construct's write scope (decision 5). **Ruled on 2026-10-29:** decision 11,
  forward-scope row F-4.

## Status matrix

Card states are in the tracker, on the board `Almanac stc-01`. This table holds the status of
the last cycle of each criterion, and nothing else.

| Criterion | Card | Last cycle | Status | Receipt |
|---|---|---|---|---|
| 1 | `ALM-141` | c1.1b | complete | `artifacts/epic_1/c1.1b_cycle_receipt.md` |
| 2 | `ALM-142` | c1.2 | complete | `artifacts/epic_1/c1.2_cycle_receipt.md` |
| 3 | `ALM-143` | c1.3 | complete | `artifacts/epic_1/c1.3_cycle_receipt.md` |
| 4 | `ALM-144` | c2.1b | complete | `artifacts/epic_2/c2.1b_cycle_receipt.md` |
| 5 | `ALM-145` | c2.2 | complete | `artifacts/epic_2/c2.2_cycle_receipt.md` |
| 6 | `ALM-146` | c2.3 | complete | `artifacts/epic_2/c2.3_cycle_receipt.md` |
| 7 | `ALM-147` | c3.1 | complete | `artifacts/epic_3/c3.1_cycle_receipt.md` |
| 8 | `ALM-148` | c3.2 | complete | `artifacts/epic_3/c3.2_cycle_receipt.md` |
| 9 | `ALM-149` | c4.1b | complete | `artifacts/epic_4/c4.1b_cycle_receipt.md` |

## Open blockers

None open. One entry was filed and resolved. It stays here as the record.

### Resolved on 2026-10-28 — the 17 records of appendix C (cycle c2.1, card `ALM-144`)

- **What blocks.** 17 Companion records, all in appendix C. In the oracle corpus at pin `5e1b9c7`,
  each one carries its own license line: "reproduced with permission". That is not open content,
  and it is not a reserved field.
- **What was tried.** Decision 3, the `LICENSE.json` template and
  `docs/governance/reserved-fields.md`. None of them gives a posture for a license line that
  covers a whole record.
- **The exact ruling needed.** The redistribution posture of the 17 records: (a) emit them with
  every text field redacted; (b) exclude them and reduce the population; (c) emit them as open
  content. The cycle's pick: (b).
- **What paused.** Cycles c2.2 and c2.3, which depend on card `ALM-144`. Cycle c3.1 did not depend
  on it, and it ran.
- **The ruling.** The operator, on the card, on 2026-10-28: option (b). It is decision 10. The 17
  records are forward-scope row F-6. Cycle c2.1b applied the ruling.
