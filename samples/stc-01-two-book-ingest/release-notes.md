# stc-01 — Release notes — 0.9.432

## What shipped

- You can select options, tables and items from the **Field Guide**: 1,204 entries.
- You can select options, tables and items from the **Companion**: 588 entries. 38 more Companion
  entries are reprints of Core Rules entries. For each of those, Almanac uses the Core Rules
  entry.
- For each value that the two books add to the summary sheet, the sheet shows the working: which
  entry gave which part of the total.
- Where a book names a person, a place or an organisation, or tells a story, Almanac shows a
  generic label. The license of the books reserves that text.

## What did not ship

- **The errata sheet of the Field Guide.** A planned deferral (`decisions.md`, decision 7). The
  values are the values of the first printing. Revisit condition: before any construct changes a
  Field Guide entry, or when the oracle pin holds the errata. The lead checks it at the package
  build of `stc-02`.
- **The 17 entries of appendix C of the Companion.** Excluded by the operator's ruling
  (`decisions.md`, decision 10): each one says "reproduced with permission". Revisit condition:
  the operator has the publisher's answer in writing.
- **Long names on the summary sheet.** A known defect, not fixed here: the sheet cuts an option
  name that is longer than 40 characters. 14 of 611 Field Guide option names are longer. It goes
  to the next construct of the sheet line (`decisions.md`, decision 11).

## How it was verified

- The closure receipt: `artifacts/epic_4/c4.1b_cycle_receipt.md`. Criteria 1 to 9 are `complete`.
- The full `scripts/verify.sh`: 7 of 7 stages green, at `48ae0c7`
  (`artifacts/epic_3/c3.2_cycle_receipt.md`). No file under `src`, `apps`, `data` or `tests`
  changed after that run.
- Parity with the oracle at pin `5e1b9c7`: 525 of 525 values equal, for 10 golden profiles.
- The license audit: `OK_LICENSE` for 1,204 Field Guide records and for 588 Companion records.
- Each book was read again by a verify cycle that did not build it
  (`artifacts/epic_1/field-guide-verify-report.md`,
  `artifacts/epic_2/companion-verify-report.md`).
