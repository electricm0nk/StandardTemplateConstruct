# stc-01 — Two-book ingest: Field Guide and Companion — Scope draft

> **Operating method:** this construct is run by a scripted dispatch tool in the harness: a lead
> session dispatches one agent per cycle and checks each result. See
> [`workflow-instruction.md`](./workflow-instruction.md).

## 0. Preamble

Almanac holds one source book today: the Core Rules. REL-27 gave every Core Rules record a license
value. The operator now wants more books. Seven are on REL-27's candidate list. This construct
ingests two of them, to prove the per-book cycle pattern before the other five are attempted
(decision 1). It is the first construct that runs under the STC chassis.

## 1. Intent

When this construct closes:

- A user can select options from the Field Guide and the Companion, and the summary sheet shows
  the values that those options produce.
- Each of those values is equal to the oracle's value, and the sheet shows the working for it.
- Every record of the two books carries a license value, and nothing that the license reserves is
  redistributed.

## 2. Definition of Done

Anything on this list that is not finished at closure is a blocker. It is never a deferral.

1. Every Field Guide record in the oracle corpus at the pin is ingested, with a license value.
2. Every Companion record in the oracle corpus at the pin is ingested with a license value, or is
   a reference to a record that an earlier unit already published. *Amended by decision 10 on
   2026-10-28: the 17 records of appendix C are excluded. The population is 626 of 643.*
3. Each book has a `LICENSE.json`, and the license audit passes for each book.
4. An independent verify cycle has re-read the records of each book and confirmed the counts.
5. For the golden profiles of each book, every computed value is equal to the oracle's value.
6. For the golden profiles of each book, every computed value reaches the summary sheet through
   an engine explanation row.
7. The closure epilogue has run in full.

The populations were measured at package build, at oracle pin `5e1b9c7`: 1,204 Field Guide
records and 643 Companion records (`content-unit-inventory.md`). An earlier draft of this file
said "about 1,240 (estimated)" for the Field Guide. That figure came from REL-27's candidate list
and was wrong. The measured figure replaced it before launch.

## 3. Epics and acceptance criteria

**Epic 1 — Field Guide**

1. Every Field Guide record in the oracle corpus at the pin is emitted to
   `data/corpus/field-guide/` with exactly one license value, the book has a `LICENSE.json`, and
   the license audit prints `OK_LICENSE`.
2. A verify cycle that did not build the Field Guide records reads them again and confirms: the
   emitted count equals the oracle count, every record has one license value, every reserved value
   is redacted to the marker, and the counts per kind sum to the total.
3. For the six golden Field Guide profiles, every value that the engine computes from Field Guide
   records equals the oracle's value at the pin.

**Epic 2 — Companion**

4. Every Companion record in the oracle corpus at the pin, except the 17 records of appendix C, is
   accounted for: it is emitted to `data/corpus/companion/` with exactly one license value, or it
   is listed in the book index as a reference to a record that an earlier unit already published.
   The book index lists the 17 excluded records by ID, and none of them is emitted. The book has a
   `LICENSE.json`, and the license audit prints `OK_LICENSE`.
5. A verify cycle that did not build the Companion records reads them again and confirms: the
   accounted count plus the 17 excluded records equals the oracle count, every reference resolves
   to a published record, no excluded record is emitted, every record has one license value, every
   reserved value is redacted to the marker, and the counts per kind sum to the total.
6. For the four golden Companion profiles, every value that the engine computes from Companion
   records equals the oracle's value at the pin.

Criteria 4 and 5 were amended by decision 10 on 2026-10-28. `epic-breakdown.md` keeps the launch
wording of both, because cycle c2.1 ran against it.

**Epic 3 — Reach**

7. For the six golden Field Guide profiles, every value that Field Guide records add to the
   summary sheet is rendered from an engine explanation row. No such value is worked out again in
   the front end.
8. For the four golden Companion profiles, every value that Companion records add to the summary
   sheet is rendered from an engine explanation row. No such value is worked out again in the
   front end.

**Epic 4 — Closure epilogue**

9. Criteria 1 to 8 are `complete`, every other work card is `Done`, the retrospective is written
   and cited, the worktrees are swept, the architecture docs are current, the release notes are
   written, and `handover.md` says `closed`, all committed on `series/9`.

## 4. Out of scope

- The other five books (decision 2).
- The working for values that older units ingested (decision 5).
- Hand-edited table values (decision 6).
- Any change to the front end's own code under `apps/desktop/src/`. The operator builds the front
  end. This construct gives it engine rows and fixtures (decision 5).
- The print layout of the sheet (decision 8).
- The 17 records of appendix C of the Companion (decision 10, added on 2026-10-28).

## 5. Planned deferrals

| What | Revisit condition | Checker | Accepted cost |
|---|---|---|---|
| The Field Guide errata sheet (decision 7) | Before any construct changes a Field Guide record after this ingest | The lead, at the package build of `stc-02`: the item is on that construct's intake list (I-2) | Until then, the Field Guide values are the values of the first printing. The oracle at the pin has the same values, so parity holds. |

## 6. Dispatch model

A live lead session. No timer.

- The books run in series. The operator reviews the Field Guide between Epic 1 and Epic 2.
- Inside a book, the cycles are a chain: pre-build, then verify, then parity.
- The Field Guide reach cycle (criterion 7) may run beside Epic 2. Their files do not overlap.
- The operator gates: the sign-off below, the review between the books, and any ruling that a
  cycle asks for.

## 7. Sign-off

Signed off by the operator on 2026-10-20.
