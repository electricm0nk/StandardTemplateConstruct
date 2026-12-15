# stc-01 — Content-unit inventory

## The unit

One **record**: one option, one table or one item of a source book. In the repo, a record is one
JSON file. In the oracle corpus, a record is one entry that `almanac-ingest count` reports.

Criteria 3 and 6 to 8 count a second unit, the **value**: one number that the engine computes for
a golden profile. A value is always named with its profile count: "318 values of 6 profiles".

## Baseline

Measured by the lead on 2026-10-21, at repo commit `e4a7c10`, at oracle pin `5e1b9c7`.

```bash
for book in field-guide companion; do
  cargo run -q -p almanac-ingest -- count --book "$book" --source oracle
done
```

```text
field-guide  options 611  tables 188  items 405  total 1204
companion    options 375  tables 98   items 170  total 643
```

Records of these two books in the repo at that commit: 0 of 1,847.

```bash
find data/corpus/field-guide data/corpus/companion -mindepth 2 -name '*.json' 2>/dev/null | wc -l
```

```text
0
```

REL-27's candidate list said "about 1,240" for the Field Guide. The measured count is 1,204. The
estimate was in a draft of `scope-draft.md` for one day, and the measured count replaced it before
the operator signed.

## Inventory

The state at closure, at repo commit `48ae0c7`. The last column must be equal to the oracle's
count in every row.

| Unit | Oracle, at the pin | Emitted | Reference | Excluded | Emitted + reference + excluded |
|---|---|---|---|---|---|
| Field Guide — options | 611 | 611 | 0 | 0 | 611 |
| Field Guide — tables | 188 | 188 | 0 | 0 | 188 |
| Field Guide — items | 405 | 405 | 0 | 0 | 405 |
| **Field Guide — total** | **1,204** | **1,204** | **0** | **0** | **1,204** |
| Companion — options | 375 | 334 | 30 | 11 | 375 |
| Companion — tables | 98 | 96 | 0 | 2 | 98 |
| Companion — items | 170 | 158 | 8 | 4 | 170 |
| **Companion — total** | **643** | **588** | **38** | **17** | **643** |

License values of the emitted records:

| Book | `open` | `reserved-redacted` | `reserved` | Total |
|---|---|---|---|---|
| Field Guide | 968 | 236 | 0 | 1,204 |
| Companion | 497 | 91 | 0 | 588 |

Redacted records, by reserved field:

| Book | `narrative_text` | `person_name` | `place_name` | `organisation_name` | Total |
|---|---|---|---|---|---|
| Field Guide | 171 | 31 | 23 | 11 | 236 |
| Companion | 64 | 15 | 8 | 4 | 91 |

Values of the golden profiles:

| Book | Profiles | Computed values | Sheet cells | Not a sheet cell |
|---|---|---|---|---|
| Field Guide | 6 | 318 | 276 | 42 |
| Companion | 4 | 207 | 181 | 26 |
