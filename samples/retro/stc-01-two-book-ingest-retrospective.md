# stc-01 — Retrospective

Written by cycle c4.1b on 2026-11-04, from the event log in `docs/retro/events/`. It is cited from
`docs/stc/stc-01-two-book-ingest/references/README.md`.

## 1. The raw tally

```bash
python3 scripts/retro.py summary --since 2026-10-19
```

| Type | Events |
|---|---|
| verification | 7 |
| note | 5 |
| incident | 3 |
| near miss | 3 |
| correction | 2 |
| deferral | 2 |
| resolution | 1 |
| rework | 1 |
| **Total** | **24** |

| Actor | Events |
|---|---|
| `lead` | 8 |
| `reach` | 3 |
| `co-parity` | 3 |
| `closure` | 2 |
| `co-prebuild` | 2 |
| `fg-parity` | 2 |
| `fg-verify` | 2 |
| `co-verify` | 1 |
| `fg-prebuild` | 1 |
| **Total** | **24** |

- Incidents: 3. None gave a wrong result that looked right. Time lost: 1,340 minutes.
- Near misses: 3. Escaped: 0.
- Corrections: 2. One was caught before the scope was signed, and one before the merge.
- Verification runs: 7. With a failing stage: 0.
- Deferrals: 2 open, 0 resolved.
- Recurrence keys that fired more than once: 0 of 3.

## 2. What the data says, before any reading of it

- **One incident holds 1,270 of the 1,340 lost minutes.** A question for the operator waited 21
  hours behind a tag that the operator could not see.
- **3 of 3 near misses were caught by a command, and none by a person.** The license audit, the
  base check and the final-acceptance scan.
- **2 of 2 corrections came from a count against the oracle.** Nobody found either one by reading.
- **5 of 24 events have the tag `tracker`:** 3 notes and 2 incidents. 2 of the 3 incidents of this
  construct are tracker incidents.
- **12 cycle runs for 9 planned cycles.** Three cycles ran twice: one `partial` on real work, one
  `blocked-escalated`, and one `partial` at closure. This figure is from the cycle log in
  `progress.md`, not from the event log.
- **The events are not spread evenly.** 12 of the 24 are from the four days of Epic 2.

## 3. What worked

- **The license audit as a gate.** The first emission of cycle c1.1 marked 23 records `open` that
  hold a reserved place name. The audit printed 23 defect lines before anything was committed.
- **A verify cycle by an agent that did not build.** Cycle c1.2 found a record in the wrong
  folder. The build cycle's own sum check had passed.
- **The base check.** The worktree of cycle c3.1 was cut from `develop`. The check stopped the
  cycle before it wrote a line.
- **`blocked-escalated` stopped one chain only.** Cycle c3.1 did not depend on the blocked card,
  and it ran to `complete` on the same day.
- **The final-acceptance scan.** It stopped the closure with one card short. No merge request was
  opened and then closed.
- **One full run of `scripts/verify.sh`.** 2 hours 34 minutes, once, on the code state that
  merges. No other cycle run started it.
- **The count before the signature.** The candidate list said "about 1,240" records. The lead ran
  the count: 1,204. The wrong number was in a draft for one day, and never in a signed scope.

## 4. What did not work

- **A rule in prose did not hold.** The overlay said "share every new tag with the operator".
  Nothing checked it. Cost: 21 hours.
- **A pending card update had no owner.** The receipt of cycle c2.3 said "card update pending".
  No rule said who applies it. Cost: the closure cycle ran twice.
- **The sum check let a wrong pile through.** The receipt of cycle c1.1b gave per-folder counts
  that summed and were wrong.
- **A fixture compared the engine with itself.** The first Companion fixtures took their expected
  values from the engine's output. The agent saw it when it read the dispatch prefix again. No
  command would have stopped it.
- **The scope was signed with 17 records in it that could not ship.** Each record of appendix C
  carries its own license line. The oracle corpus showed that on 2026-10-19. Nobody looked.

## 5. How the card process worked

The tracker is under evaluation, so this section is required (overlay, section 4).

**What worked**

- **A ruling in the operator's own words, in one place.** Decisions 10 and 11 both came as a
  comment on a card. The lead copied each one into `decisions.md`.
- **The answer reached an agent that cannot reach the tracker.** The prompt of cycle c2.1b carried
  the card's comments. The cycle checked that the ruling was there before it did anything.
- **Three options and a pick.** The operator answered each question with one comment.
- **Once the tag was shared, the answer was fast.** The discovery of cycle c3.1 got its ruling 40
  minutes after the question went on the epic card.

**Where it did not work**

- **The tag was not shared.** 1,270 minutes lost.
- **The tracker was down for 12 minutes, and the card update was lost.** 45 minutes lost four days
  later, and a second closure cycle.
- **A subtask link through the API needs the internal ID of the parent card.** The readable ID
  does not work. The workaround: read the internal ID first.

**In numbers.** 1,315 of the 1,340 lost minutes are from the two tracker incidents. In both, the
card and the repo said different things, and nothing compared them.

**For the operator's evaluation.** The cards gave you one place to answer, and both rulings came
through them. The two incidents have a control now (changes 1 and 2 below). My pick: use the
tracker for one more construct, then decide.

## 6. Changes for the next construct, and where each one goes

| # | Change | From | Where it goes |
|---|---|---|---|
| 1 | The launch check reads the sharing of the tag `needs-operator`, and fails when the operator's account is not in it. | incident `tracker-tag-not-shared` | Landed in this construct on 2026-10-28: the dispatch prefix, `workflow-instruction.md` §2.6. For every later construct: the overlay, section 4. |
| 2 | A pending card update goes into the prompt of the next cycle. The closure scan lists every receipt that says "card update pending". | incident `pending-card-update-dropped` | Landed in this construct on 2026-11-03: `workflow-instruction.md` §2.6 and §6 step 8. For every later construct: the overlay, section 4. |
| 3 | Every cycle that emits records compares each pile with the oracle's pile. | the correction of cycle c1.2 | The overlay, section 7. In this construct, the verify cycles ran it: `workflow-instruction.md` §6. |
| 4 | A parity test fails when an expected file was not written by the oracle run. | the rework of cycle c2.3 | It is code, so it is work for a construct: a new item on the intake list of `stc-02`. |
| 5 | A trap report for each book, before the scope is signed: what the source holds, what is reserved, and what has its own license line. | decision 10 | A new item on the intake list of `stc-02`. The overlay (section 12) has this rule for one publisher only. |

Changes 1 to 3 are rules: the lead writes them into the overlay. Changes 4 and 5 are work: the
lead adds them to the intake list of `stc-02`, on `develop`. A cycle does not write to either
place, so this table says where each change goes, and the lead takes it there.

## 7. Not measured

- **The cost in tokens for each cycle.** The event log does not hold it.
- **The operator's time.** The log holds how long a question waited. It does not hold how long an
  answer took to write.
