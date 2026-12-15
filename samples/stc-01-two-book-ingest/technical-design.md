# stc-01 — Technical design

## 1. Architectural surface

**One record, one file.** A record is one pretty-printed JSON file:
`data/corpus/field-guide/options/fg-o-0001.json`. The folder under the book is the record's kind.
There are three kinds: `options`, `tables` and `items`.

| Field | Meaning |
|---|---|
| `id` | The record ID. It is the canonical ID in every later construct. |
| `kind` | `option`, `table` or `item`. It must agree with the folder. |
| `book` | `field-guide` or `companion`. |
| `license` | `open`, `reserved` or `reserved-redacted`. Exactly one value. Never a default. |
| `reserved_field`, `reserved_marker` | Set when the license is not `open`. A redacted value is the marker `"[redacted]"`. |
| `body` | The mechanics: numbers, table rows, prerequisites. |

**One book index per book**: `data/corpus/field-guide/index.json`. It lists every record ID that
the oracle corpus holds for the book at the pin, with one state for each:

| State | Meaning |
|---|---|
| `emitted` | The record file exists in this book's folder. |
| `reference` | An earlier unit published this ID. The entry names the canonical book. No file is emitted (decision 4). |
| `excluded` | The operator ruled the record out. The entry gives a reason word. No file is emitted (decision 10). |
| `pending` | Not accounted for yet. A book with a `pending` entry is not done. |

**One `LICENSE.json` per book**: the license version, the path of the notice, the reserved fields,
the redaction policy and the redistribution posture (decision 3).

**Golden fixtures**, in `tests/golden/field-guide/` and `tests/golden/companion/`. One profile is
three files:

| File | Written by | Holds |
|---|---|---|
| `profile-01.input.json` | a parity cycle, by hand | The options that the profile selects. |
| `profile-01.expected.json` | the oracle run, at the pin | Every value that the oracle computes for that input. |
| `profile-01.render.json` | a reach cycle | The cell-by-cell content of the summary sheet for that input. |

**Engine explanation row.** For each value on the summary sheet, the engine gives one row: the
value's ID, its label, its total, and the parts that make the total, each with the record that it
came from. The exact shape is the boundary contract: `references/boundary-contract.md`.

## 2. Cross-cutting patterns

- **The earlier publication wins.** A record ID that an earlier unit published is a `reference`
  in the book index. The engine reads the published record.
- **Redact to the marker. Do not omit the field.** Every consumer has one branch per field: "is
  this the marker? then show a generic label".
- **Expected values come from the oracle run only.** A fixture whose expected values came from
  the engine compares the engine with itself.
- **Where the book prints a table, the record holds the table.** No formula stands in for a
  printed table.
- **The engine computes. The front end renders.** The front end's sheet test reads the same
  golden files as the engine's tests. A change to the contract breaks both until both agree.
- **Each pile is compared with the oracle's pile.** A sum check alone passes when one record is in
  the wrong folder.

## 3. Files and modules touched

Every path below was checked against the repo before launch (`workflow-instruction.md` §4).

| Path | State at launch | Touched by |
|---|---|---|
| `src/ingest/extract.rs` | exists | c1.1, c2.1, and any cycle that corrects an extraction |
| `src/ingest/license.rs` | exists (from REL-27) | c1.1 |
| `src/ingest/index.rs` | exists | c1.1, c2.1 |
| `src/engine/explain/mod.rs` | exists | c3.1, c3.2 |
| `src/engine/explain/field_guide.rs` | new | c3.1 |
| `src/engine/explain/companion.rs` | new | c3.2 |
| `data/corpus/field-guide/` | new | Epic 1 |
| `data/corpus/companion/` | new | Epic 2 |
| `data/corpus/core-rules/` | exists | read only: the published records and `renames.json` |
| `tests/golden/field-guide/`, `tests/golden/companion/` | new | parity and reach cycles |
| `scripts/oracle-pin.env` | exists | the lead, at package build: the pin moved to `5e1b9c7` |
| `docs/governance/reserved-fields.md` | exists | a cycle that discovers a reserved field |
| `apps/desktop/src/` | exists | **not touched** (decision 5) |
| `apps/desktop/tests/sheet-parity.test.ts` | exists | read only: it loads every `render.json` file |

The scope interview named `src/import/`. The repo has `src/ingest/`. The path was corrected in
this file and in `workflow-instruction.md` before launch.
