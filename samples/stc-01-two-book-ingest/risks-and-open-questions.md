# stc-01 — Risks and open questions

## Self-healable

A cycle fixes these inline and carries on. It notes the fix in its receipt.

- A dirty tree at the start of a cycle.
- One stray token that the dual-audit gate finds. Remove it and run the gate again.
- A license defect that the license audit finds in the cycle's own new records. Redact, and run
  the audit again.
- One record in the wrong kind folder. Move it, and log a correction.
- The build counter moved because another merge landed on `develop`. Read the version again before
  the release notes are written (decision 9).
- A test guest that is busy or down. Use the other guest, or the local lane. Do not wait.
- A guest reset that is ignored (no task ID in the response). Report it once. Do not retry.

## Not self-healable

These return `blocked-escalated`, with an entry under `## Open blockers` in `progress.md`.

- A reprint whose values differ from the published record. Which book owns the definition is the
  operator's ruling (decision 4).
- A record whose license is neither open content nor a reserved field. The posture is the
  operator's ruling. *This happened: cycle c2.1, decision 10.*
- A reserved field that is not on the list in `docs/governance/reserved-fields.md`, when it is
  unclear that the field is reserved.
- A value that the oracle computes and the engine cannot express without a change to the front
  end's code.
- The oracle checkout is off its pin, or the pin does not hold a book.
- Two live cycles need the same file.
- More than ten entries under `## DISCOVERED`.

## Open override flags

None. This construct overrides no chassis rule and no overlay rule.

## File-touch partitions

No other construct is live, so there is no partition between constructs.

Inside this construct, c3.1 runs beside Epic 2. Their write sets are disjoint
(`workflow-instruction.md` §3). Two files are shared by every cycle: `progress.md`, which is
written with the concurrent-write protocol, and the retro event log, which has one file for each
actor.

## Open questions

| Question | Owner | State |
|---|---|---|
| Does the oracle pin hold both books? | lead | Closed at package build: yes, at `5e1b9c7`. |
| Are the 38 reprints the same as the published records? | cycle c2.1 | Closed on 2026-10-27: 38 of 38 are the same. |
| How many values of a profile are sheet cells? | cycles c3.1 and c3.2 | Closed: 276 of 318 for the Field Guide, 181 of 207 for the Companion. |
| Does the publisher allow appendix C to be redistributed? | operator | Open. It is outside this construct: forward-scope row F-6 carries it. |
