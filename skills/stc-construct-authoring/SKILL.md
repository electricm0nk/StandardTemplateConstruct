---
name: stc-construct-authoring
description: Take intake for, author, launch, run, audit or close a construct (an STC, one Standard Template Construct) — a folder of planning documents, gates and receipts that a lead agent and the agents it dispatches run one scoped body of work from. Use when adding a requirement to a construct's intake list, turning an intake list into a construct, planning the next construct from what the last one pushed forward, checking a construct for completeness or launch readiness, writing or checking its dispatch procedure, creating its work cards, checking a cycle or a closure for protocol violations, or installing the retrospective event log. This skill is the chassis. Load it first, then the project's own overlay skill (stc-<project>-overlay) if there is one.
license: MIT
---

# Construct Authoring — the STC chassis

A **construct** is one scoped unit of delivery: a folder of planning documents, the work that is
run from them, and the evidence that the work is done. STC is short for Standard Template
Construct: every unit is one construct, built from the same templates, and its ID is `stc-<##>`.
("Release package" means the same thing as "construct".) This skill is the **chassis**. It says
what every construct has, in what order, and why. It names no project.

Three roles appear everywhere:

- **Operator** — the human who owns the work and makes the rulings.
- **Lead** (the orchestrator) — the agent session that plans, writes the construct's documents and
  dispatches the work.
- **Dispatched agent** (the executor) — an agent that the lead starts to do one **cycle**: one run
  against one acceptance criterion. A cycle ends with a **receipt**.

A construct moves through five steps. The sections of this skill follow them.

| Step | What happens | It ends when |
|---|---|---|
| **Intake** | A loose list of what the operator wants grows in `intake.md`. | The operator says that the list is ready. |
| **Refine** | The lead interviews the operator over the list. | Every item is exact, or ruled out. |
| **Package** | The lead writes the construct's files. The one that a reader opens first is the handover document, `handover.md`. | The launch checks pass. |
| **Run** | The lead dispatches cycles from the handover document. `progress.md` shows the status. | Every criterion is `complete`. |
| **Close** | Retrospective, sweep, release notes, merge request. | The construct's branch merges. |

## Chassis and overlay

Project facts — paths, branches, a card tracker, the dispatch mechanism, test commands, audit
patterns — do not belong in this skill. They live in a separate **overlay** skill named
`stc-<project>-overlay`, written from `templates/overlay-skill-template.md`.
The STC repo has a filled overlay, and a complete simulated construct that ran under it, in its
`samples/` folder. The samples are not installed with this skill.

- **Load this skill first, then at most one overlay.** Reading the overlay first lets one
  project's examples reshape work that should be project-neutral.
- **The chassis wins on conflict.** An overlay adds bindings. It does not change the file set, the
  folder naming, the three statuses, the receipt rows, the blocker rule or the closure gate. An
  override needs an explicit operator ruling that names the chassis rule and the reason. How the
  project worked before it adopted the chassis is not such a ruling.

**Does this project need an overlay?** Yes, when any of these is true:

- It has closed constructs, or closed releases from before the chassis, and no written rule for
  where new work on those surfaces goes.
- Its process has a binding the chassis does not state: paths, a branch model, a dispatcher,
  license handling, a version scheme, the place operator rulings are kept.
- It has several closed constructs and a precedence rule between them that must be enforced, not
  left to each reader.

No, when it has one construct in flight, no routing problem and no project machinery worth writing
down. Then author against the chassis alone, and put the few project values in the construct's own
`decisions.md` and `workflow-instruction.md`. The test is routing complexity and binding
specificity, not project size. Raise the question with the operator before you write an overlay,
not after.

## What ships with this skill

| Path | What it is |
|---|---|
| `templates/intake-template.md` | The construct's `intake.md`: the intake list. |
| `templates/handover-template.md` | The construct's `handover.md`, the handover document: operating method, file index, snapshot table, closure obligation. |
| `templates/workflow-instruction-template.md` | The construct's `workflow-instruction.md`: dispatch mode, per-cycle procedure, dual-audit gate, receipt schema, epic wrap-up, closure. |
| `templates/construct-file-skeletons.md` | The headings of every other construct file. |
| `templates/overlay-skill-template.md` | A project overlay skill, ready to fill in. |
| `references/blocker-doctrine.md`, `references/deferral-doctrine.md` | The two rules that keep a board honest. |
| `references/shipping-code-doctrine.md` | No stubs and no process identifiers in shipping code: the dual-audit gate. |
| `references/unattended-mode-doctrine.md` | The protocol for a run the operator cannot watch. |
| `references/authoring-recipes.md` | Five recurring authoring situations: narrow scope, open decisions, path hygiene, renumbering, a strengthened criterion. |
| `references/companion-skills.md` | Other skills that fit the scope interview and the test-first step. |
| `references/AGENTS-retro-section.md` | A snippet for the project's agent-conduct file (`AGENTS.md`, `CLAUDE.md`). The source of the retro-logging discipline. |
| `references/retro-toolkit-README.md`, `references/retro-toolkit-ADOPTION.md` | The toolkit explained, and how to adopt it in four stages. |
| `references/worked-example.md` | A small worked example of the event log and the three statuses. |
| `tools/retro.py`, `tools/retro-schema.json` | The retrospective event-log CLI and its event contract. Copy both into the project; this folder is the source, not the place the log runs. |

## Where a construct lives

- **Folder:** `<construct-root>/stc-<##>-<description>/`, for example `docs/stc/stc-11-multi-tenancy/`.
  The construct root defaults to `docs/stc`; the overlay may name another.
- **ID:** `stc-<##>`. The pattern is fixed; only the prefix may differ. A project that already
  has a naming scheme may keep its own prefix. Choose once, record it in the overlay, and never
  let the ID reach shipping code (`references/shipping-code-doctrine.md`).
- **In the repo, on the construct's branch, from authoring through closure.** There is no second copy
  in a drafting area outside the repo.
- **Closed surfaces keep their old names.** Work that shipped before the project adopted this
  naming stays where it is and is not retrofitted. Everything new uses the canonical names. A term
  the operator mentions in passing is not a new chassis term — check it against this skill before
  you build on it.

**Before you write anything**, list the construct root:

```bash
ls <construct-root>/
```

If the construct's folder exists, read its `handover.md` — or its `intake.md`, if the package is not
built yet — and confirm that its scope matches the request. Do not author a second construct beside it. If a different construct sits at that ID, the ID in
the request is wrong: ask one question, with the path in it.

**Adjacent IDs get confused.** When two constructs are discussed in one session (`stc-27` and
`stc-28`), restate the target path in your reply before the first write: *"Editing `decisions.md`
at `docs/stc/stc-28-…/`."* A wrong path is then corrected at the start of the next turn, not in
the middle of the work. When asked to remove a construct's files, confirm the full path and remove
only that path. **Never `rm -rf` on a construct-ID wildcard.**

## The file set

Thirteen files are authored before launch. Three more are produced by the run. A construct is not
complete without all sixteen.

| File | Purpose | Written by |
|---|---|---|
| `handover.md` | The **handover document** and entry point: the one file a lead session is given to start the run. Indexes every other file; snapshot table; closure obligation. | lead, from `templates/handover-template.md` |
| `scope-draft.md` | Intent, Definition of Done, epics, criteria, dispatch model. **Operator sign-off here gates the rest.** | lead with operator |
| `decisions.md` | Numbered decision records. The one answer to "why did we do X?". | lead with operator |
| `forward-scope-register.md` | What the predecessor pushed forward; what this construct pushes forward by operator ruling. The planning entry point. | lead with operator |
| `technical-design.md` | Data shapes, component and API boundaries, real paths. | lead |
| `technical-requirements.md` | Pre-launch prerequisites, normative requirements, out of scope. | lead |
| `epic-breakdown.md` | Criteria and stories by epic. Leads with the parallel/serial map. | lead |
| `risks-and-open-questions.md` | Self-healable vs. not; open override flags; file-touch partitions. | lead |
| `acceptance-and-verification.md` | Per-criterion acceptance, verification command and evidence path. | lead |
| `content-unit-inventory.md` | The unit the construct counts (records, endpoints, screens) and its measured baseline. | lead |
| `workflow-instruction.md` | The per-cycle dispatch procedure. | lead, from `templates/workflow-instruction-template.md` |
| `artifacts/README.md` | Index of cycle evidence, one subfolder per epic. | lead |
| `references/README.md` | Index of doctrine, skills, sibling constructs, retrospectives. | lead |
| `progress.md` | Live: cycle log, TODO, DONE, DISCOVERED, status matrix, open blockers. | the run (first cycle) |
| `artifacts/epic_<n>/<cycle-id>_cycle_receipt.md` | One receipt per cycle. | the run (every cycle) |
| `release-notes.md` | What shipped. | the run (closure) |

`templates/construct-file-skeletons.md` has the headings of each file.

**`intake.md` is not one of the sixteen.** It is the list that the package is built from (see
Intake). A construct that has one keeps it in the folder as a record, and the handover document indexes it.

**Order matters.** `forward-scope-register.md` (when there is a predecessor) → `scope-draft.md` →
`decisions.md` → `technical-design.md` → `technical-requirements.md` → `epic-breakdown.md` →
`workflow-instruction.md`. A decision made later than it should have been locks the construct into
the wrong shape. The other files may be written in any order once `epic-breakdown.md` exists.

## Intake

A construct starts as a loose list. Nothing more is needed to start one.

- **What it is.** The operator's requirements, bugs, ideas and constraints for one construct, in the
  operator's own words. An item may be vague. It may be one line.
- **Where it lives.** `<construct-root>/<construct-slug>/intake.md`, copied from
  `templates/intake-template.md`. Creating the folder with that one file starts the construct:
  the operator gives it a number and a working description, and the folder can be renamed before
  the package is built (`references/authoring-recipes.md`, recipe 4). A project that keeps intake
  in its tracker uses tagged intake cards instead (see Card tracker). The overlay says which. Use
  one place for one construct, never both.
- **Every session must be able to see it.** Until the package is built, keep `intake.md` on the
  trunk: it is a document, not shipping code. The construct's own branch is cut when the package is
  built. The overlay may name another place.
- **How it grows.** Items are added at any time, over days or weeks, by the operator or by an
  agent that the operator asks. Each item gets the next ID (`I-1`, `I-2`, …), its source and its
  date. Intake for the next construct may run while an earlier construct is still in flight.
- **"Add this to the next construct."** An agent that hears this appends one item, in the operator's
  words, and stops. It does not design, split the item into epics, or start to author the
  package. A question about the item goes into the list, for the interview.
- **When it ends.** The operator says that the list is ready. Do not write `scope-draft.md`
  before that. From then on nobody adds to this list. It is the skeleton of the construct: after the
  interview, each item becomes one or more acceptance criteria, or a recorded decision not to do
  it.
- **Nothing gets lost.** When the package is built, every item gets a disposition in the list: the
  criterion that carries it, the decision that rules it out, or the forward-scope row that pushes
  it to a later construct. The counts must add up: items in = carried + ruled out + pushed forward.
- **Late items.** After the operator says that the list is ready, a new item goes on the *next*
  construct's intake list. The operator may rule it into the construct in flight. That is a scope
  change: the ruling is recorded in `decisions.md`, and the item gets its criterion and its card.

## Planning a construct

Planning starts when the operator says that the intake list is ready. Steps 1 and 2 are the
**Refine** step. Steps 3 to 9 are the **Package** step.

1. **Start from the forward-scope register.** When the operator says "plan the next construct" and a
   construct or release came before, the first artifact is not a scope draft. It is a register that
   sorts what the predecessor left:

   | Class | Meaning | Where it goes |
   |---|---|---|
   | Committed | The predecessor handed it over by name. | Straight into `scope-draft.md`. |
   | Structurally implied | The predecessor's shipped surface requires it but did not name it. | Into `scope-draft.md`, marked as implied. |
   | Candidate | Deferred items, backlog entries, open reviews that touch this surface. | Stays in the register until the operator picks it. |
   | Excluded | The operator passed over it on purpose. | Listed, so nobody re-opens it by accident. |

   Mark a committed item as a **prerequisite** when every cycle blocks on it; the first cycle
   resolves it. An item the predecessor is still working on is not yours until it is handed over.
   End the register with the decisions the operator must make, each with options and a
   recommendation. **Do not write `scope-draft.md` until the operator accepts the register.**

2. **Refine the intake with the operator.** Interview the operator over the intake list and the
   register, one question at a time, with a recommended answer for each. The interview makes
   vague items exact, finds the questions that nobody has answered, and settles what each item
   needs before it can be called done. Continue until the lead and the operator describe the
   construct the same way. A grilling skill such as `grill-me` does exactly this
   (`references/companion-skills.md`). Write every answer into `decisions.md`, and every question
   that stays open into `risks-and-open-questions.md`.

3. **Write `scope-draft.md` from the refined list, and get the operator's sign-off.** Its
   Definition of Done is the list that every later blocker-or-deferral question is tested
   against. Nothing else is authored before the sign-off.

4. **Close open decisions in one batch.** Values that only need a yes — branch name, board,
   version — go to the operator as one list, not one question at a time
   (`references/authoring-recipes.md`, recipe 2).

5. **Fill the files from the templates.** Read both templates in full first. Read every
   predecessor document the operator gives you. Filling a construct is **transcription and
   organisation, not generation**: the content comes from that material, not from a one-line
   prompt. Change only the construct-specific fields. A `<...>` placeholder is for a human to
   resolve; never invent content for one. Give every intake item its disposition, and check that
   the closing count adds up (see Intake).

6. **Lead `epic-breakdown.md` with the parallel/serial map.** The operator reads it first; do not
   bury it in prose.

   | Epic / Cycle | Parallel? | Gated on | Tier | Notes |
   |---|---|---|---|---|

   *Parallel?* is `yes` or `no`. *Gated on* names the epic or cycle that must finish first, or
   `none`. *Tier* is the model tier for the cycle. *Notes* carries file-touch limits. If another
   construct is live at the same time, add a cross-construct section that names the paths this construct
   may write and must not touch. `workflow-instruction.md §3` restates the map per epic, with
   verified file-touch sets; its *Parallel?* and *Gated on* cells must agree with this table.

7. **Write the handover document.** The construct's `handover.md` is the one file that the
   operator gives a lead session to start the run, or to resume it. It states the operating
   method and points to everything a cold reader needs: what to build (`scope-draft.md`); how to
   dispatch it, with which model tiers and which special instructions
   (`workflow-instruction.md`); what can run at the same time (the map in `epic-breakdown.md`);
   and the inputs that the builds need (`references/README.md`). Test it: could a session with no
   other context start the run from this file?

8. **If the project uses a card tracker, create the work cards** (see Card tracker; it is
   optional): one epic card, one card per cycle, and the board.

9. **Check launch readiness.** Run every command of the pre-launch checklist for real and paste
   its output (`workflow-instruction.md §1`). Verify that every path the construct names exists
   (§4). Run the placeholder gate (§9). Every leftover placeholder needs a named resolution point,
   or the construct is not launch-ready.

**When you offer the operator a choice**, give at most three options, say which one you would
pick, and say why. Standing preferences the operator has shown — for example "thorough within a
bounded scope, not minimal" — belong in the overlay, so the next session does not ask again.

## Running a construct

A run starts from the handover document. The operator gives the lead session the construct's
`handover.md`. The lead reads it, then `workflow-instruction.md`, before it dispatches anything.

### The orchestrator/executor boundary — the rule most often broken

The lead may edit the construct's **planning documents** directly. It must **never** edit shipping
code directly — not for a one-line fix, not mid-investigation, not because an earlier approval
covered the change. That work happens inside a dispatched agent. Finding the real scope of a fix
while investigating is a reason to dispatch again with the corrected scope. It is never a licence
to make the fix inline because the context is already loaded.

- **A dispatched agent gets exactly one turn.** Nothing wakes it up. It waits for slow work inside
  the turn, and it commits and pushes before the turn ends — even for a partial result.
- **Dispatch first, report second.** Never end a turn with ready, undispatched work because a
  summary was written instead. The summary is not the deliverable.
- **Every dispatch call sets its model explicitly.** An omitted model can silently inherit the
  lead's model. One real incident burned most of a week's top-tier budget on build agents this way.
- **A dispatched agent's final message is not evidence.** Check the commit log and the files.

### The per-cycle procedure

Every cycle runs inside a dispatched agent. The full procedure is
`templates/workflow-instruction-template.md §6`. In short:

1. Base the worktree on the latest construct branch, **and verify the base with a command that
   fails**, not with a warning in the prompt.
2. Run the dual-audit gate on the branch as the cycle finds it.
3. Implement the criterion test-first: red → confirm it fails for the intended reason → green.
4. Stage the work and run the dual-audit gate again, before the commit.
5. Write the cycle receipt.
6. Commit the work, add its SHA to the receipt, commit the receipt, then push with the
   concurrent-write protocol (`git fetch && git rebase && git push`, up
   to five tries, never a force-push).
7. Update `progress.md`. Re-fetch and re-read it immediately before the edit.
8. If the project uses a card tracker, move the cycle's work card to done, with the commit SHA
   and the receipt path, from inside the dispatched agent.
9. Report: criterion, files touched, commit SHA, audit results, red → green evidence, receipt
   path, card ID, discoveries, next-cycle plan.

**The dual-audit gate** is two greps over the lines that the construct's branch adds, staged work
included: no stubs in shipping code, and no construct or card identifiers in shipping code
(`references/shipping-code-doctrine.md`). The gate prints how many lines it examined; a count of
zero on a cycle that changed shipping code means it examined nothing. A stray token is
fixed inline. A real stub on a shipping path is not self-healable. Do not silence the gate, and do
not skip it on a cycle that "looks clean".

### The receipt

The schema is `templates/workflow-instruction-template.md §7`. Four rows do the work. A receipt
without them is a summary, and a summary is not evidence:

- **Figures with their commands.** Every number, with the command that produced it and its
  denominator.
- **Row-count output.** The literal output of a count run on this cycle's own artifact. The status
  follows from it.
- **Build scope and its SHA.** What was verified, the result, and the commit it ran at. Run the
  widest verification after the last write that can move a figure.
- **Movement in four buckets.** Closure, reclassification, reachability, measurement-correction.
  Only closure is work completed.

When a figure comes from a pinned reference dataset, name the pin. An expected value in a test
fixture must come from bytes that the code's own read path does not touch — a fixture built from
the file the code reads is a mirror, not a check.

### Three statuses — never just two

A cycle's status is a mechanical function of its artifact, never a self-assessment.

| Status | Meaning | Effect |
|---|---|---|
| `complete` | The whole assigned population reached the bar. | The card closes. |
| `partial` | Part closed, **and every remaining item is named by sub-cause, with populations that sum exactly to the stated total**. | The card stays in progress. Dispatch continues. |
| `blocked-escalated` | An operator ruling is needed: a question this cycle may not decide. | **Pauses the construct.** |

**Needing more cycles is `partial`, never `blocked-escalated`.** With only two words, honest
partial work must pick the one that halts the construct, or claim `complete`. A `partial` whose
sub-causes do not sum to its total is a `complete` claim in disguise.

**Pause means:** no cycle proceeds past the blocked card, and the construct cannot close. Cards that
do not depend on it keep running.

**Denominator discipline.** Every figure states its denominator in the same phrase: "8,463 of
49,438 units", never "8,463 units". The most expensive errors are the ones where the figure is
right and the population is wrong.

### Blocker or deferral

A blocker on the Definition of Done has exactly two dispositions:

1. **Clear it.** Do the work. If it is bigger than one cycle, split it and run the cycles. A large
   blocker is a sequencing problem, not an exemption.
2. **Escalate it.** Name what blocks you, what you tried, and the exact ruling, write scope or
   precondition you need. Then stop and wait.

"Filed with a named owner", "forwarded to a successor construct", "deferred with reason" and "out of
scope for this cycle" are not dispositions. They are ways of writing down that the construct is not
done. An `## Open blockers` entry is a request for a ruling, never a closure path.

A **planned deferral** is different and legitimate: scope ruled outside the Definition of Done at
launch, with a revisit condition that is *checked*, not remembered. One test separates the two:
**was this scope in the Definition of Done when the construct launched?** If yes, it is a blocker.
Full text: `references/blocker-doctrine.md`, `references/deferral-doctrine.md`.

### Card tracker (optional, under evaluation)

**A construct runs without a tracker.** Every construct has cards: a card is one unit of work, normally
one cycle against one criterion. By default the cards are the rows of the status matrix in
`progress.md`, and a question for the operator is an `## Open blockers` entry in that file.

A card tracker is an optional addition: the cards also live in an issue tracker. It is the newest
part of this chassis, and it is still under evaluation. So far it has been run with one tracker,
YouTrack. Any tracker with cards, states, tags and comments should work the same way. A tracker
does two jobs. It shows the operator the status of the run without a look at the repo. And a card
is the place where an agent asks the operator a question mid-run, and where the operator answers.

The rules below apply only when the project uses a tracker. **Card state (open, in progress,
done) then lives only in the tracker: do not keep a second copy of it in the repo. The repo
keeps the proof**: receipts, test results, decisions. The overlay names the tracker, the project
key, the intake card type, the intake tag, the board and the state names.

- **Intake in the tracker.** When the intake list is kept in the tracker and not in `intake.md`
  (see Intake), the operator files intake cards and tags them for the construct
  (`<construct-id>-intake` unless the overlay says otherwise). The operator moves a card to another
  construct by changing the tag, so read the tag when you build the package, never an earlier list.
  Read each card's comments; refinements live there.
- **Package build.** The lead reads every intake item and turns the list into a working set of
  its own choosing — not one-to-one. It creates one epic card for the construct; one work card per
  cycle or story, as a child of the epic, with dependency links that mirror the parallel/serial
  map; and a board that holds them. Each work card names, or links to, every intake item it
  serves. Card IDs go into `epic-breakdown.md` and the snapshot table of `handover.md`. Each intake item is then
  closed out: an intake card gets a comment that names its work cards and is closed, and an item
  in `intake.md` gets its disposition. From then on, status is read from the work cards.
- **Run.** Open → in progress when a cycle starts → done when its checks pass, moved by the
  dispatched agent. If the tracker has a "verified" or "accepted" state, it is the operator's.
  Agents never set it.
- **A question mid-run.** Put the question on the card (three options at most, plus your pick),
  add the `needs-operator` tag, and continue with cards that do not depend on it. The operator
  answers on the card. When the lead dispatches a cycle, it reads the cycle's card and puts the
  card's text and comments into the dispatch prompt. It removes the tag when the answer has been
  used. When a card cannot go on without the answer, the cycle returns `blocked-escalated`, and
  the question is also an `## Open blockers` entry in `progress.md`.
- **Visibility.** Make sure the operator can see every tag and board that an agent creates.
- **Credentials.** The token comes from the project's secret store. Never print it or write it
  into a file, a receipt or a card.
- **Friction.** Log every tracker step that fails or needs a workaround as a retro note:
  `retro.py note --summary "<what failed>" --tag tracker`.

### Retrospective event logging

Git records what landed. It records nothing about what nearly landed wrong, or who caught it.
Every dispatched cycle emits a retro event **at the moment it happens** — never batched at the
end — with `tools/retro.py`, copied into the project (`references/retro-toolkit-ADOPTION.md`,
stage 1).

- Eight event types: `correction`, `incident`, `near_miss`, `deferral`, `rework`, `verification`,
  `note`, `resolution`.
- **`--verified-by` is required on every `correction`.** Without the command that proves it, a
  correction is one assertion against another.
- Set `RETRO_ACTOR` for each dispatched agent or role. Without it, the by-actor breakdown shows
  folder names.
- After every epic: `retro.py summary --since <epic-start>`, folded into the epic's closing
  receipt. At closure: the full summary, written up as
  `docs/retro/<construct-slug>-retrospective.md` and cited from `references/README.md` in the same
  cycle.
- Paste `references/AGENTS-retro-section.md` into the project's agent-conduct file. That snippet
  is the source of the discipline.

### Unattended mode

When the construct runs while the operator cannot be reached, the protocol is written into
`workflow-instruction.md`, `decisions.md` and `progress.md`: default and flag instead of asking,
no calls that wait for a human, hard failures recorded and passed over, a question with no safe
default blocks its own card only, and the closure gate does not relax. Full text and the block to
copy: `references/unattended-mode-doctrine.md`.

## Closing a construct

**After every epic** (light): the retro summary for the epic's window, and a sweep of that epic's
own worktrees. Never remove a worktree that is locked or holds unmerged commits. No merge request
at this level.

**At construct closure** (once, as the final epic), in this order:

1. **Final-acceptance scan.** Every criterion is `complete`, and every card is in its done state.
   A filed blocker does not satisfy the scan. **If anything is short, the closure stops here**:
   no retrospective, no sweep, no merge request. Report what is short, with the command that
   shows it. That is a correct outcome for a closure cycle.
2. **Write the retrospective** from the event log, and cite it from `references/README.md`.
3. **Sweep** every worktree and branch that belongs to the construct. Report found vs. removed.
4. **Refresh the architecture docs**, if the project keeps any.
5. **Write the release notes, bump the version, and set the `status` in `handover.md` to `closed`.**
   Commit them to the construct's branch, so that they ride in the merge request.
6. **Open the merge request and resolve conflicts** (`templates/handover-template.md §6`).
   Who merges is the overlay's call.

Steps 2 to 5 come **before** the merge request. Finding one of them missing after the request is
open means a correction cycle, not a clean close.

**Closed means closed.** Work that later touches a closed construct's surface goes to a construct that
is open now. It never goes back into the closed one. See the `stc-lifecycle-routing` skill.

## Auditing a construct

"Review for completeness" and "evaluate launch readiness" mean this:

1. List the construct's files and compare them with the file set above.
2. Read every file. A file that is a bare skeleton is the same defect as a missing file.
3. Cross-check the files against each other. A fact stated in one file and never carried to
   `references/README.md`, the forward-scope register or the cards is a gap, even when each file
   looks complete alone. Does every named piece of follow-up work have a real card or citation?
   Does every intake item have a disposition, and does the closing count add up?
4. Check that the predecessor's retrospective exists and is cited from `references/README.md`.
5. Grep every closure criterion for the shape "complete, **or** filed…". It is a defect to fix
   before launch.
6. Run the placeholder gate and the local-path audit (`references/authoring-recipes.md`,
   recipe 3).
7. Check every verification command that reads a file as data: is the target really that format?
8. If the construct claims to be closed, check that the whole epilogue ran: a retrospective exists
   and is cited; a worktree sweep is recorded with a real count; the retrospective's "changes for
   the next construct" landed somewhere.
9. Report each gap as file, line and what is missing. Then fix the planning documents with small,
   targeted edits. This is planning-document work, so the lead may do it directly.

## Failure modes to guard against

Each one has a real incident behind it.

- **Counterfeit completion.** A closed cycle whose diff is empty or trivially green. Re-derive the
  claim from the live data; do not transcribe an agent's self-report.
- **Laundering a blocker into a deferral.** Scope that was in the Definition of Done reappears as
  a forward-scope row with a "named owner", and the board goes green over unfinished work.
- **Boundary bypass.** The lead fixes shipping code inline.
- **Treating a summary as the deliverable.** A batch of cycles finishes, a summary is written,
  and the turn ends with the next phase undispatched.
- **A better-worded warning in place of a control.** When the same incident recurs more than a
  handful of times, the fix is a command with a nonzero exit code, not another sentence.
- **Omitting the model on a dispatch call.**
- **Carrying a figure forward** from an earlier document instead of re-deriving it at the current
  commit.
- **Verifying before the last write.** A green run followed by a regeneration reports a tree that
  no longer exists.
- **A gate that does not print the population it examined.** "0 findings" over nothing looks the
  same as an honest pass.
- **Stashing from a subfolder.** A bare `git stash` can capture the whole shared checkout. Read a
  baseline file from the base commit instead.
- **Trusting file timestamps for freshness.** Use a working-tree status check or a content
  comparison.
- **Shipping `<...>` placeholders.**

## Companion skills

The chassis needs no other skill. Two steps go better with one: the scope interview (`grill-me`)
and the test-first step of every cycle (`tdd`). `references/companion-skills.md` says where each
fits, where to get them, and what the step needs when the skill is not installed.

## Related skills

- `stc-<project>-overlay` — the project's binding of this chassis. Load it after this skill.
- `stc-lifecycle-routing` — where bug fixes and follow-on work go once a construct is closed.
