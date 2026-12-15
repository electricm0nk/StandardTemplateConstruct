# stc-01 — Epic breakdown

## Parallel/serial map

| Epic / Cycle | Parallel? | Gated on | Tier | Notes |
|---|---|---|---|---|
| Epic 1 — c1.1 Field Guide pre-build | no | none | standard | Writes `src/ingest/` and `data/corpus/field-guide/`. |
| Epic 1 — c1.2 Field Guide verify | no | c1.1 | top | Reads the records. Writes its report. It did not build the records. |
| Epic 1 — c1.3 Field Guide parity | no | c1.2 | standard | Writes `tests/golden/field-guide/`. May correct `src/ingest/`. |
| Operator review of the Field Guide | no | c1.3 | none | The operator's gate. Epic 2 does not start before it. |
| Epic 2 — c2.1 Companion pre-build | no | the operator review | standard | Writes `src/ingest/` and `data/corpus/companion/`. |
| Epic 2 — c2.2 Companion verify | no | c2.1 | top | Reads the records. Writes its report. |
| Epic 2 — c2.3 Companion parity | no | c2.2 | standard | Writes `tests/golden/companion/`. |
| Epic 3 — c3.1 Field Guide reach | yes | c1.3 | standard | Runs beside Epic 2, in its own worktree. Writes `src/engine/explain/` and the `render.json` files of `tests/golden/field-guide/` only. |
| Epic 3 — c3.2 Companion reach | no | c2.3 and c3.1 | standard | Writes `src/engine/explain/` and the `render.json` files of `tests/golden/companion/`. |
| Epic 4 — c4.1 Closure epilogue | no | c3.2 | top | Final-acceptance scan first. Writes documents only. |

A cycle ID is `c`, the epic, a dot, and the cycle's number in the epic. A second run against the
same criterion adds a letter: `c1.1b`. It works on the same card.

## Cross-construct parallel

No other construct is live. `stc-02` is in intake: it has one file, `intake.md`, on `develop`.
This construct does not write it.

## Epic 1 — Field Guide

**Criterion 1.** Every Field Guide record in the oracle corpus at the pin is emitted to
`data/corpus/field-guide/` with exactly one license value, the book has a `LICENSE.json`, and the
license audit prints `OK_LICENSE`.

- Cycle c1.1, card `ALM-141`. Serves intake item I-1.
- Stories: extract the records from the oracle corpus; set the license value and redact; write the
  book index and `LICENSE.json`; run the license audit and the sum check.

**Criterion 2.** A verify cycle that did not build the Field Guide records reads them again and
confirms: the emitted count equals the oracle count, every record has one license value, every
reserved value is redacted to the marker, and the counts per kind sum to the total.

- Cycle c1.2, card `ALM-142`. Serves intake item I-1.
- Stories: count again; compare each pile with the oracle's pile; check license and redaction
  coverage; grep the corpus for process identifiers; write the report for the operator.

**Criterion 3.** For the six golden Field Guide profiles, every value that the engine computes from
Field Guide records equals the oracle's value at the pin.

- Cycle c1.3, card `ALM-143`. Serves intake item I-1.
- Stories: write six input files by hand; get the expected values from the oracle run; compare;
  correct the extraction where a value differs.

## Epic 2 — Companion

**Criterion 4.** Every Companion record in the oracle corpus at the pin, except the 17 records of
appendix C, is accounted for: it is emitted to `data/corpus/companion/` with exactly one license
value, or it is listed in the book index as a reference to a record that an earlier unit already
published. The book index lists the 17 excluded records by ID, and none of them is emitted. The
book has a `LICENSE.json`, and the license audit prints `OK_LICENSE`.

- Cycle c2.1, card `ALM-144`. Serves intake item I-2.
- Stories: as for criterion 1, and: list the 38 references in the book index, and check that each
  reprint has the same values as the published record (decision 4).
- *Launch wording, in force until decision 10 on 2026-10-28. Cycle c2.1 ran against it:*
  Every Companion record in the oracle corpus at the pin is accounted for: it is emitted to
  `data/corpus/companion/` with exactly one license value, or it is listed in the book index as a
  reference to a record that an earlier unit already published. The book has a `LICENSE.json`, and
  the license audit prints `OK_LICENSE`.

**Criterion 5.** A verify cycle that did not build the Companion records reads them again and
confirms: the accounted count plus the 17 excluded records equals the oracle count, every reference
resolves to a published record, no excluded record is emitted, every record has one license value,
every reserved value is redacted to the marker, and the counts per kind sum to the total.

- Cycle c2.2, card `ALM-145`. Serves intake item I-2.
- Stories: as for criterion 2, and: resolve every reference; check that no excluded record is
  emitted.
- *Launch wording, in force until decision 10 on 2026-10-28. No cycle ran against it:*
  A verify cycle that did not build the Companion records reads them again and confirms: the
  accounted count equals the oracle count, every reference resolves to a published record, every
  record has one license value, every reserved value is redacted to the marker, and the counts per
  kind sum to the total.

**Criterion 6.** For the four golden Companion profiles, every value that the engine computes from
Companion records equals the oracle's value at the pin.

- Cycle c2.3, card `ALM-146`. Serves intake item I-2.
- Stories: write four input files by hand; get the expected values from the oracle run; compare.

## Epic 3 — Reach

**Criterion 7.** For the six golden Field Guide profiles, every value that Field Guide records add
to the summary sheet is rendered from an engine explanation row. No such value is worked out again
in the front end.

- Cycle c3.1, card `ALM-147`. Serves intake items I-1 and I-4.
- Stories: one explanation row for each sheet value; one `render.json` for each profile; run the
  front end's sheet test on them.

**Criterion 8.** For the four golden Companion profiles, every value that Companion records add to
the summary sheet is rendered from an engine explanation row. No such value is worked out again in
the front end.

- Cycle c3.2, card `ALM-148`. Serves intake items I-2 and I-4.
- Stories: as for criterion 7; then the one full run of `scripts/verify.sh`, because this is the
  last cycle that changes code.

## Epic 4 — Closure epilogue

**Criterion 9.** Criteria 1 to 8 are `complete`, every other work card is `Done`, the retrospective
is written and cited, the worktrees are swept, the architecture docs are current, the release notes
are written, and `handover.md` says `closed`, all committed on `series/9`.

- Cycle c4.1, card `ALM-149`.
- Stories: the six closure steps of `workflow-instruction.md` §11, in order. If the scan finds
  something short, the cycle stops after step 1.

All nine work cards are subtasks of the epic card `ALM-140`, on the board `Almanac stc-01`.
