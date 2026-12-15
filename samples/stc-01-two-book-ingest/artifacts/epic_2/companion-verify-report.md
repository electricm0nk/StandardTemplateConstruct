# Companion — Verify report

Written by cycle c2.2 on 2026-10-29, for the operator. The agent that wrote it did not build the
records. Every figure is at oracle pin `5e1b9c7`, and after decision 10.

## Result

**Pass. No defect found.**

## What was checked

| Check | Result | Population |
|---|---|---|
| Accounted + excluded is the oracle's count | 626 + 17 = 643 | every Companion record in the oracle corpus |
| Each reference resolves to a published record | 38 of 38 | every `reference` entry in the book index |
| Each reference has the same values as the published record | 38 of 38 | the same |
| No excluded record is emitted | 0 of 17 | every `excluded` entry in the book index |
| The excluded records are the records with their own license line | 17 of 17 | every record in the oracle corpus that says "reproduced with permission" |
| No emitted record has its own license line | 0 of 588 | every emitted record |
| Each emitted record has exactly one license value | 588 of 588 | every emitted record |
| Each reserved value is redacted to the marker | 91 of 91 | every record with the license `reserved-redacted` |
| Each pile is the oracle's pile | 3 of 3 piles | options, tables, items |
| The folder agrees with the `kind` | 588 of 588 | every emitted record |
| No process identifier in the corpus | 0 hits | 588 records |

The commands are in `workflow-instruction.md` §6 and §13. Two more:

```bash
cargo run -q -p almanac-ingest -- overlap --book companion --diff | tail -1
grep -rl 'reproduced with permission' "$ORACLE_CORPUS_ROOT/companion" | wc -l
```

```text
38 same, 0 differ
17
```

## The piles

| Kind | Emitted | Reference | Excluded | Oracle |
|---|---|---|---|---|
| options | 334 | 30 | 11 | 375 |
| tables | 96 | 0 | 2 | 98 |
| items | 158 | 8 | 4 | 170 |
| **Total** | **588** | **38** | **17** | **643** |

Each row sums to the oracle's pile. Each column sums to its total.

## License values

| License value | Records |
|---|---|
| `open` | 497 |
| `reserved-redacted` | 91 |
| `reserved` | 0 |
| **Total** | **588** |

The reserved field of the 91 redacted records:

| Reserved field | Records |
|---|---|
| `narrative_text` | 64 |
| `person_name` | 15 |
| `place_name` | 8 |
| `organisation_name` | 4 |
| **Total** | **91** |

## What was looked for, because the Field Guide had it

Cycle c1.2 found one Field Guide record in the wrong folder. Here, 0 of 588 files are in a folder
that disagrees with their `kind`:

```bash
for kind in option table item; do
  grep -L "\"kind\": *\"$kind\"" data/corpus/companion/${kind}s/*.json
done | wc -l
```

```text
0
```

## What was not checked

- **The values.** Cycle c2.3 compares the computed values with the oracle.
- **Reserved text in a field that is not on the list.** I read 40 of the 588 records by eye, and
  found none. That is a sample. It is not proof.
- **Whether the publisher allows appendix C.** That is the operator's question (decision 10).
