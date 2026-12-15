# stc-01 — Forward-scope register

The predecessor is `REL-27` (license retro-fit of the Core Rules), at `../REL-27-license-retrofit/`.
It is the last unit from before the chassis. The operator accepted this register on 2026-10-19.

## Prerequisites

- **P-1 — The oracle pin must hold both books.** REL-27 pinned the oracle at `a3f20d1`. That
  commit has the Field Guide and does not have the Companion. Every cycle of this construct
  reads the oracle corpus, so every cycle blocks on a pin that holds both books.
  *Resolved at package build:* the pin moved to `5e1b9c7` in `scripts/oracle-pin.env`, and
  `scripts/verify.sh --stage preflight-oracle` passes at that pin
  (`workflow-instruction.md` §1, item 9).

## Committed

REL-27 handed these over by name, in its release notes:

- **C-1** — Ingest the next books in the license schema that REL-27 added: one license value per
  record, one `LICENSE.json` per book.
- **C-2** — Run the license audit in every cycle that writes or changes records.

## Structurally implied

REL-27's shipped surface requires these. It did not name them.

- **S-1** — A `LICENSE.json` for each new book, with the operator's redistribution posture.
- **S-2** — Golden profiles and expected values for each new book, so that parity with the oracle
  can be checked.
- **S-3** — An explanation row in the engine for each value that a new book adds. The summary
  sheet renders engine rows only.

## Candidates

Not in scope until the operator picks them.

- **K-1** — The other five books on REL-27's candidate list.
- **K-2** — The errata sheet of the Field Guide.
- **K-3** — The working ("explanation rows") for the values of the Core Rules, which older units
  ingested without them.

## Excluded

- **X-1** — Hand-edited table values. The operator asked for them (intake item I-5) and then ruled
  them out (decision 6). Do not open this again without a new ruling.

## Operator picks

The decisions the operator made before `scope-draft.md` was written:

| Pick | Options | Recommendation | Ruling |
|---|---|---|---|
| Which books first? | (a) Field Guide only; (b) Field Guide and Companion; (c) all seven | (b): two books prove the per-book cycle pattern, with a review between them | (b) — decision 1 |
| The other five books | (a) this construct; (b) the next one, if this one closes cleanly | (b) | (b) — decision 2 |
| K-3, the working for older values | (a) now; (b) leave as a candidate | (b): it is a third body of work | (b) — decision 5 |

## Pushed forward from this construct

Only an operator ruling adds a row here.

| Row | What | Ruling | Goes to | Revisit condition |
|---|---|---|---|---|
| F-1 | The other five books (K-1, intake item I-3) | decision 2, 2026-10-19 | `stc-02`, intake item I-1 | `stc-01` closes with every criterion `complete` |
| F-2 | The Field Guide errata sheet (K-2, intake item I-6) | decision 7, 2026-10-20 — a planned deferral | `stc-02`, intake item I-2 | Checked at the package build of `stc-02`, and before any construct changes a Field Guide record |
| F-3 | The print layout cuts the last table on page 2 (intake item I-7) | decision 8, 2026-10-20 | the next construct of the sheet line | The operator opens that construct |
| F-4 | The sheet cuts option names longer than 40 characters (found by cycle c3.1) | decision 11, 2026-10-29 | the next construct of the sheet line | The operator opens that construct |
| F-5 | K-3, the working for the values of the Core Rules | decision 5, 2026-10-19 | stays a candidate | The operator picks it |
| F-6 | The 17 records of appendix C of the Companion (found by cycle c2.1). They were in the Definition of Done at launch. The operator moved them out. | decision 10, 2026-10-28 | a later construct of the ingest line | The operator has the publisher's answer in writing |
