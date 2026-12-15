# Unattended-mode doctrine

## The rule

**When a construct runs while the operator cannot be reached, the construct says so in three files, and
every cycle follows five rules.**

Unattended mode changes who a cycle can ask. It does not change what "done" means. The closure
gate, the blocker doctrine and the receipt schema all stay in force.

## Where it is written

The same protocol is mirrored in three construct files, so that no reader can miss it:

1. **`workflow-instruction.md`** — a `🟡 UNATTENDED MODE` block at the top of §2
   (Orchestration mode). This is the first file a lead or a dispatched agent reads. Put the five rules in every
   dispatch prompt as well.
2. **`decisions.md`** — one decision entry: the operator is unreachable from `<date>` to `<date>`,
   and this protocol applies. It cross-references the other two files.
3. **`progress.md`** — a cycle-0 entry that acknowledges the mode and lists the pre-agreed
   defaults (below). The entries that follow are what the operator reads on return.

## The five rules

1. **Default and flag. Do not ask.** When a cycle needs a decision, take the safer default, write
   the decision and the reason in `progress.md`, and continue. The operator reviews the receipts
   on return.
2. **No ask-the-operator calls.** Any tool that waits for a human answer is banned for the run. It
   will hang the cycle, and it may be days before anybody notices.
3. **A hard failure is recorded, not raised.** An auth failure, a branch conflict or a missing
   tool goes in `progress.md` with the command and its exit code. The run then takes the next
   ready card that does not depend on the failed one.
4. **A question with no safe default blocks its own card only.** The card's status is
   `blocked-escalated`. The question goes on the card and under `## Open blockers`: what blocks,
   what was tried, at most three options, and the option the cycle would pick. Cards that do not
   depend on it keep running. Nothing proceeds past the blocked card.
5. **Closure is the goal, and no cycle pauses for review.** The run does not stop between cycles
   to wait for the operator. The closure gate itself does not relax: if every criterion is
   `complete`, the construct closes as usual, up to any step the overlay reserves for the operator.
   If anything is short, the run finishes everything else, stops before the merge request, and
   leaves a report of what is short with the command that shows it.

## Pre-agreed defaults

A default that only changes *how* the work is done needs no permission. A default that **reduces
scope in the Definition of Done** — dropping records that fail a check, skipping an item, shipping
a narrower criterion — is a blocker in disguise unless the operator agreed to it before leaving.

So, before the operator leaves, the cycle-0 entry in `progress.md` names the decision points the
construct is most likely to hit, and the default the operator accepts for each. For example:

- *"Records that fail the license check are dropped and logged in `artifacts/dropped-records.md`.
  The construct does not stop."*
- *"If the staging host is down, tests run locally. No cycle waits for it."*
- *"A question about the public API shape has no default. Block that card and continue."*

A decision point that is not on the list, and that touches the Definition of Done, falls under
rule 4.

## Before the operator leaves

- Run the pre-launch checklist (`workflow-instruction.md §1`) while a human can still fix what it
  finds.
- Confirm who may merge the closure request. If the overlay reserves the merge for the operator,
  the run ends with the request open.
- Confirm that every credential the run needs will stay valid for the whole absence.

## Example block for `workflow-instruction.md`

```markdown
> ### 🟡 UNATTENDED MODE — <start date> to <end date>
>
> The operator cannot be reached. Do not ask questions. Do not call any tool that waits for a
> human.
>
> 1. Need a decision? Take the safer default, record it in `progress.md`, continue.
> 2. Hard failure? Record the command and exit code in `progress.md`, take the next ready card.
> 3. No safe default? Mark that card `blocked-escalated`, write the question under
>    `## Open blockers`, continue with cards that do not depend on it.
> 4. Pre-agreed defaults are in the cycle-0 entry of `progress.md`.
> 5. Run to closure. If anything is short at the closure scan, stop before the merge request and
>    report.
```

## Why this is a reference and not part of the skill body

The protocol is three short blocks, used once per construct, and only by constructs that run without
their operator. The skill body carries the chassis shape; this file carries the block those three
construct files copy.
