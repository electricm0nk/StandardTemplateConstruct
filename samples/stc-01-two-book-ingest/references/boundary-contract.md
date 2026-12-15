# stc-01 — Boundary contract: explanation rows

This file is a build input. The reach cycles (c3.1, c3.2) build the engine side of it. The
front-end side is the operator's code, and no cycle of this construct writes it (decision 5).
Both sides test against the same golden files, so a change to this contract breaks both test
suites until both agree.

## The rule

**The engine computes. The front end renders.** The front end never works out a number that the
engine already knows.

## The engine gives: one explanation row per sheet value

```json
{
  "value_id": "allowance.total",
  "label": "Allowance",
  "total": 17,
  "parts": [
    { "source_record": "core-o-0042", "label": "Base", "amount": 10 },
    { "source_record": "fg-o-0117", "label": "Extended allowance", "amount": 2 },
    { "source_record": "fg-t-0412", "label": "[redacted]", "amount": 5 }
  ]
}
```

| Field | Rule |
|---|---|
| `value_id` | Stable. The same ID in every profile. |
| `total` | Equal to the sum of the `amount` of every part. The engine's tests assert it. |
| `parts` | One part for each record that changes the value. No part without a `source_record`. |
| `source_record` | A record ID that exists in `data/corpus/`. For a reference, the canonical ID. |
| `label` | The record's name, or the marker `"[redacted]"` when the name is reserved. |

A value that is not a cell of the summary sheet has no row. The engine still computes it, and
parity still checks it.

## The front end renders: one cell per row

The file `profile-01.render.json` says what the summary sheet shows for `profile-01`:

```json
{
  "profile": "profile-01",
  "cells": [
    { "cell": "allowance.total", "row": "allowance.total", "text": "17", "parts_shown": 3 }
  ]
}
```

| Field | Rule |
|---|---|
| `row` | The `value_id` of the explanation row that the cell renders. |
| `text` | The row's `total`, as text. The front end does no arithmetic on it. |
| `parts_shown` | The number of parts that the cell lists as the working. Equal to the row's part count. |

A part whose label is the marker is shown with a generic label. The marker itself is never shown.

## Who checks what

| Check | Where | Asserts |
|---|---|---|
| `scripts/run_tests.sh engine -- explain::field_guide` | the engine | every cell of every `render.json` file has one row, and each total is the sum of its parts |
| `scripts/run_tests.sh desktop-sheet` | the front end (`apps/desktop/tests/sheet-parity.test.ts`) | each cell renders the `total` and the parts of its row |
| `scripts/run_tests.sh parity` | the engine | each value is equal to the oracle's value at the pin |

## What this contract does not say

- How the sheet looks: fonts, widths, page breaks. That is the front end's own work.
- What happens to a long name. Cycle c3.1 found that the sheet cuts a name that is longer than 40
  characters. That is decision 11, and it is not part of this contract.

## Changing the contract

A change is a decision in `decisions.md`. The cycle that makes the change updates the golden files
in the same commit.
