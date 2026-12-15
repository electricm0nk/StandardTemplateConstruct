# stc-01 — Decisions

Decisions 1 to 8 came from the scope interview. Decision 9 is the launch batch. Decisions 10 and 11
were made during the run.

## Decision 1 — Two books first: the Field Guide, then the Companion
**Status:** decided 2026-10-19 by operator
**Decision:** This construct ingests two of the seven candidate books. They run in series: the
Field Guide, then the operator's review, then the Companion.
**Why:** REL-27's list says how many books could be in scope. It does not say how many the
operator wants now. Two books prove the per-book cycle pattern (pre-build, verify, parity), with a
review between them. The options that lost: one book, which does not show that the pattern
repeats; and all seven, which is seven heavy cycles on a pattern that nobody has run.

## Decision 2 — The other five books go to the next construct
**Status:** decided 2026-10-19 by operator
**Decision:** The other five books are not in this construct. They are forward-scope row F-1, and
item I-1 on the intake list of `stc-02`.
**Why:** To go wide is the next construct's decision. First the pattern must work on two books.
**Revisit:** Condition: `stc-01` closes with every criterion `complete`. Checker: the lead, at the
package build of `stc-02`. Accepted cost: five books wait about two weeks.

## Decision 3 — Redistribution posture of the two books
**Status:** decided 2026-10-19 by operator
**Decision:** Both books are open content with the default reserved fields of
`docs/governance/reserved-fields.md`. The redaction policy is `redact-to-marker`. No reserved
value is authorised to stay. The `LICENSE.json` of each book carries these values.
**Why:** The posture of a book is the operator's ruling (overlay, section 13). The option that
lost: `omit-field`, because every consumer would need its own handling of a missing field.

## Decision 4 — Cross-construct precedence: 38 Companion records are references
**Status:** decided 2026-10-19 by lead, under the operator's standing ruling (overlay, section 9)
**Decision:** 38 record IDs of the Companion are equal to record IDs that `REL-12` published for
the Core Rules, and that `REL-27` gave a license value. The published record is the source of
truth. The Companion's book index lists the 38 as references to the canonical IDs. This construct
does not emit them again. The Core Rules is the primary book for all 38: the Companion reprints
them. So the "primary book" exception does not apply.
**Why:** Two definitions of one record give two answers for one thing. Measured at package build,
at oracle pin `5e1b9c7`:

```bash
cargo run -q -p almanac-ingest -- overlap --book companion | wc -l
```

```text
38
```

The pre-build cycle checks that the 38 reprints have the same values as the published records. A
difference is not for the cycle to settle: it returns `blocked-escalated`.

## Decision 5 — The working is shown for the values that the two books add
**Status:** decided 2026-10-19 by operator
**Decision:**
1. Every value that a record of the two books adds to the summary sheet gets an engine
   explanation row (criteria 7 and 8).
2. The working for values that older units ingested stays a candidate (K-3, forward-scope row
   F-5).
3. The front end's own code under `apps/desktop/src/` is not in this construct's write scope. The
   operator builds the front end. This construct gives it engine rows and golden fixtures, under
   the contract in `references/boundary-contract.md`.

**Why:** Intake item I-4 asked for "the working" with no limit. The reach gate (overlay, section
8) already requires item 1. The working for all older values is a third body of work, and it
belongs to the sheet line, which the overlay keeps apart from the ingest line. The options that
lost: all values now; and no working at all, which fails the reach gate.

## Decision 6 — No hand-edited table values
**Status:** decided 2026-10-20 by operator
**Decision:** Intake item I-5 is ruled out. A value comes from the oracle corpus at the pin, or it
does not ship.
**Why:** A hand-edited value has no source that parity can check, and the next ingest would
overwrite it without a trace. A wrong table in a book is corrected by the book's errata
(decision 7). Recorded as excluded item X-1 in `forward-scope-register.md`.

## Decision 7 — Planned deferral: the Field Guide errata sheet
**Status:** decided 2026-10-20 by operator
**Decision:** The errata sheet is not applied in this construct. It is forward-scope row F-2, and
item I-2 on the intake list of `stc-02`.
**Why:** The errata sheet is not in the oracle corpus at pin `5e1b9c7`. Parity cannot check a
value that the oracle does not hold. The errata was never in the Definition of Done, so this is a
planned deferral and not a blocker.
**Revisit:**
- Condition: before any construct changes a Field Guide record after this ingest; or when the
  oracle pin moves to a commit that holds the errata.
- Checker: the closure cycle, at every closure scan of this construct; and the lead, at the
  package build of `stc-02`. Two commands:

  ```bash
  git show origin/develop:docs/stc/stc-02-five-book-ingest/intake.md | grep -c 'errata'
  git -C "$ORACLE_REPO_DIR" log --oneline 5e1b9c7..origin/main -- field-guide | grep -ci 'errata'
  ```

  The first must print `1` or more: the item is still on the list. When the second prints `1` or
  more, the oracle holds the errata, and the condition is met.
- Accepted cost: until then, the Field Guide values are the values of the first printing. The
  oracle at the pin has the same values, so parity holds.

## Decision 8 — The print layout goes to the sheet line
**Status:** decided 2026-10-20 by operator
**Decision:** Intake item I-7 (the last table is cut off on page 2 of the printed sheet) is not in
this construct. It is forward-scope row F-3.
**Why:** The print layout is work on one user's sheet. This construct is on the ingest line. The
overlay (section 9) keeps the two lines in separate constructs, and a scope draft that holds both
is split before the operator signs it.

## Decision 9 — Launch values, in one batch
**Status:** decided 2026-10-21 by operator
**Decision:**

| Value | Ruling |
|---|---|
| Branch | `series/9`, cut from `develop` at `b81f3e2` |
| Board | `Almanac stc-01` |
| Cards | Epic card `ALM-140`. Work cards `ALM-141` to `ALM-149`, one for each planned cycle. |
| Version | Ships as `0.9.432`. `develop` is at `0.8.431`. The number is provisional until the merge, because all branches share the build counter. |
| Model tiers | standard `mid-2026-09`; top `top-2026-09`; lightest `light-2026-09` |
| Test lanes | `test-a` and `test-b` first; the local lane when a guest is busy or down |

**Why:** Values that only need a yes go to the operator as one list, not one question at a time
(chassis recipe 2). The operator answered the list in one message.

## Decision 10 — Appendix C of the Companion is excluded; criteria 4 and 5 are amended
**Status:** decided 2026-10-28 by operator
**Decision:** The 17 records of appendix C are not ingested. The Companion's book index lists them
by ID with the state `excluded`. Criterion 4, criterion 5 and item 2 of the Definition of Done are
amended: the new text is in `scope-draft.md`, and `epic-breakdown.md` keeps both wordings. The 17
records are forward-scope row F-6.

| | Launch | After this decision |
|---|---|---|
| Population of criterion 4 | 643 of 643 records | 626 of 643 records |
| Emitted | 605 expected (643 less 38 references) | 588 |
| References | 38 | 38 |
| Excluded | 0 | 17 |

**Why:** Cycle c2.1 found that each of the 17 records carries its own license line in the oracle
corpus: "reproduced with permission". That is not open content, and it is not a reserved field. A
redistribution posture is the operator's ruling, so the cycle returned `blocked-escalated` and put
the question on card `ALM-144`:

- (a) Emit the 17 records, with every text field redacted to the marker.
- (b) Exclude the 17 records, and reduce the population. *The cycle's pick: the license line
  covers the whole record, numbers included.*
- (c) Emit the 17 records as open content.

The operator's words: "Leave them out. I will write to the publisher. If they say yes, the records
go on a later list."

This is a scope change. The 17 records were in the Definition of Done at launch, so no cycle and
no lead could move them out. The operator could, and did. The receipt of cycle c2.1 was right
against the launch wording, and it is not rewritten.
**Revisit:** Condition: the operator has the publisher's answer in writing. Checker: the lead asks
the operator at every closure scan of this construct, and at the package build of each later
construct on the ingest line. Accepted cost: a user who wants an option from appendix C does not
find it in Almanac.

## Decision 11 — Long option names on the sheet go to the sheet line
**Status:** decided 2026-10-29 by operator
**Decision:** The summary sheet cuts option names that are longer than 40 characters. That defect
is not fixed in this construct. It is forward-scope row F-4.
**Why:** Cycle c3.1 found it: 14 of 611 Field Guide option names are longer than 40 characters.

```bash
grep -rhoE '"name": *"[^"]{41,}"' data/corpus/field-guide/options/ | wc -l
```

```text
14
```

The cut is in the front end's layout code, which is outside this construct's write scope
(decision 5). A name is not a computed value, so the reach gate still passes. The defect was not
in the Definition of Done at launch. The operator's words: "Not here. Put it with the print fix."
