# stc-01 — Technical requirements

## 1. Pre-launch prerequisites

`workflow-instruction.md` §1 has the command and the pasted output for each one.

- **Branch:** `series/9` is cut from `develop` and pushed.
- **Predecessor:** REL-27 is merged to `develop`. This construct uses its license schema.
- **Oracle:** the checkout is at pin `5e1b9c7`, made by `scripts/fetch-oracle.sh`.
  `$ORACLE_CORPUS_ROOT` and `$ORACLE_REPO_DIR` are set. The pin holds both books.
- **Tracker:** the board `Almanac stc-01` holds the epic card and nine work cards. The token is in
  the secret store.
- **Retro tool:** `scripts/retro.py`, with `scripts/retro-schema.json` beside it.
- **The door:** `scripts/run_tests.sh` exists on `series/9`.
- **Test lanes:** the test guests `test-a` and `test-b`, then the lead's machine with three build
  slots. A run never waits for a guest.

## 2. Normative requirements

| ID | Requirement |
|---|---|
| N-1 | Every emitted record has exactly one `license` value. `open` is never a default. |
| N-2 | A reserved value is redacted to the marker `"[redacted]"`. The field stays in the record. |
| N-3 | Each book has one `LICENSE.json`, with the posture of decision 3. |
| N-4 | The license audit runs in every cycle that writes or changes a record, after the last write. |
| N-5 | Every figure that came from the oracle corpus names the pin. |
| N-6 | A record ID that an earlier unit published is a `reference` in the book index. It is never emitted again (decision 4). |
| N-7 | The expected values of a golden fixture come from the oracle run only, never from the engine's own output. |
| N-8 | Where the book prints a table, the record holds the table. No formula stands in for it. |
| N-9 | The engine computes. The front end renders. Every sheet value from the two books has one explanation row. |
| N-10 | No construct ID, release ID or card ID in `src/`, `apps/` or `data/`. The dual-audit gate reads `src/` and `apps/`. The verify cycles grep `data/corpus/`, because the corpus ships too. |
| N-11 | Tests run through `scripts/run_tests.sh`. The full `scripts/verify.sh` runs once per code state. |
| N-12 | Each dispatched agent has `RETRO_ACTOR` set, and logs an event when the event happens. |
| N-13 | The piles sum: the counts per kind add up to the total, shown by a command that fails on a mismatch and on an empty input. Each pile is also compared with the oracle's pile. |
| N-14 | A book index has no `pending` entry when the book's pre-build criterion is `complete`. |

## 3. Out of scope

- The front end's own code under `apps/desktop/src/` (decision 5).
- A change to the license schema. REL-27 made it.
- A change to the oracle, or a new pin after launch.
- A layer that lets one book override another book's record. Precedence is by reference
  (decision 4).
- The print layout of the sheet (decision 8).
