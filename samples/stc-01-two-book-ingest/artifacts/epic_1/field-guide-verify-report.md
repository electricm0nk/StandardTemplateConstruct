# Field Guide — Verify report

Written by cycle c1.2 on 2026-10-23, for the operator's review of the Field Guide. The agent that
wrote it did not build the records. Every figure is at oracle pin `5e1b9c7`.

## Result

**Pass, after one correction.** The Field Guide records are ready for your review.

## What was checked

| Check | Result | Population |
|---|---|---|
| The emitted count is the oracle's count | 1,204 = 1,204 | every Field Guide record in the oracle corpus |
| Each record has exactly one license value | 1,204 of 1,204 | every emitted record |
| Each reserved value is redacted to the marker | 236 of 236 | every record with the license `reserved-redacted` |
| Each pile is the oracle's pile | 3 of 3 piles, after the correction | options, tables, items |
| No process identifier in the corpus | 0 hits | 1,204 records |

The commands are in `workflow-instruction.md` §6: the five extra audits.

## The one defect

- **What.** The file `fg-t-0931.json` was in the folder `options/`. Its `kind` is `table`.
- **How it showed.** The piles in the repo were options 612, tables 187, items 405. The oracle's
  piles are 611, 188 and 405. The command that names the file:
  `grep -L '"kind": *"option"' data/corpus/field-guide/options/*.json`
- **Why the build cycle did not see it.** The sum check passed: 612 + 187 + 405 = 1,204. A sum
  check proves that nothing is lost. It does not prove that each record is in the right pile.
- **The correction.** I moved the file to `tables/` and changed its entry in the book index. The
  piles are now 611, 188 and 405. I did not edit the receipt of cycle c1.1b. The correction is in
  my receipt and in the event log.

## License values

| License value | Records |
|---|---|
| `open` | 968 |
| `reserved-redacted` | 236 |
| `reserved` | 0 |
| **Total** | **1,204** |

The reserved field of the 236 redacted records:

| Reserved field | Records |
|---|---|
| `narrative_text` | 171 |
| `person_name` | 31 |
| `place_name` | 23 |
| `organisation_name` | 11 |
| **Total** | **236** |

```bash
grep -rhoE '"reserved_field": *"[a-z_]+"' data/corpus/field-guide/*/ | sort | uniq -c
```

## What was not checked

- **The values.** This cycle counts records and reads license fields. Cycle c1.3 compares the
  computed values with the oracle.
- **Reserved text in a field that is not on the list.** The license audit reads the six fields of
  `docs/governance/reserved-fields.md`. A name inside the `body` of a record is not found by it. I
  read 40 of the 1,204 records by eye, and found none. That is a sample. It is not proof.
- **The errata sheet.** It is not in the oracle corpus at the pin (decision 7).

## For your review

Three things that only you can judge:

1. Open the three records with the longest `body`. Is there text that you would not publish?
   `wc -c data/corpus/field-guide/*/*.json | sort -n | tail -4`
2. The 23 records with a reserved place name show a generic label. Is the label good enough?
3. Is the Field Guide ready, so that the Companion can start? Answer on the epic card `ALM-140`.
