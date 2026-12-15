---
title: Workflow Instruction Template
status: template
scope: stc-construct-authoring/templates
artifact_type: workflow-instruction
related_artifacts:
  - ../references/shipping-code-doctrine.md (the two rules §6's dual-audit gate enforces)
  - ../references/blocker-doctrine.md
  - ../references/deferral-doctrine.md
---

# Workflow Instruction Template — Dispatch Procedure

Every construct authors its `workflow-instruction.md` from this template, not from a prior construct's
copy-pasted instance. This file states the current, desired dispatch procedure only — it is not a
changelog and does not narrate why any rule exists beyond the reasoning needed to apply it
correctly.

**Placeholders.** `<construct-id>` is the construct's ID (default `stc-<##>`). `<construct-slug>` is its
folder name (`<construct-id>-<description>`). `<construct-root>` is the folder that holds all constructs
(default `docs/stc`). `<trunk>` is the branch the construct merges into at closure. The project's
overlay skill, if it has one, supplies the real values.

**Paths.** A path that starts with `../references/` or `../tools/` is relative to this template
inside the skill. When you author a construct's own `workflow-instruction.md`, replace each one with
the real location of that file in the project; the construct's `references/README.md` indexes them.

## 0. Construct at a glance

Fill in for the new construct:

- **Branch:** `<branch-name>`
- **Board:** `<board-slug>` (reused or new) — or "none" when the construct runs without a card
  tracker, which is optional
- **Dispatch mechanism and cadence:** named in §2
- **Epics / criteria:** `<count>` / `<count>`
- **First concrete version value:** `<version>` — a real value, not a template placeholder (§1
  item 7)

## 1. Pre-launch checklist

Every command in this section must be run for real during drafting, with its actual output pasted
below the command, before the construct is marked launch-ready. A command written from memory or
assumption is not a verified precondition.

1. **Board reachable, work cards created** — only when the construct uses a card tracker, which is
   optional (the chassis skill's "Card tracker" section). Confirm that the board is reachable, and
   that it holds one work card for every cycle in `epic-breakdown.md`. Paste output. A construct
   with no tracker writes "no card tracker: status lives in `progress.md`" here, once.
2. **Construct branch is on the remote, pushed and ahead of the trunk branch.** Check the remote ref
   for the construct branch, and the trunk branch's recent history. Paste output.
3. **Predecessor construct's closure merge request is merged to the trunk branch** (if this construct
   has a launch-gate dependency on it). Confirm the closure commit is in the trunk's recent
   history. Paste output.
4. **Any required credential is present** at whatever path the board/tracker CLI expects. Paste
   output.
5. **Working tree clean** on the construct branch. Expect zero pending changes. Paste output.
6. **Doctrine gates.** Confirm the shipping-code doctrine (no stubs, no process identifiers —
   `../references/shipping-code-doctrine.md`, or the project's own copy of it) exists as a real
   file the dispatched agents can read, and cross-reference it as the audit-content source of
   record — the inline grep commands in §6 are what actually enforces this, not any skill-loader
   or doc-index check.
7. **Version value captured**, not left as a template placeholder. Read the real version source of
   truth for this repo and write the literal next value into §0, e.g. "the trunk branch is at
   `2.3.0`; this construct ships as `2.4.0`." A construct is not launch-ready with a template
   placeholder still in the text where a real number belongs. A project with no version scheme
   writes "no version scheme" there, once.
8. **Artifact directories exist and are empty**, one per epic.

## 2. Orchestration mode

Standing policy — state it here once per construct rather than re-deriving it mid-launch:

- **Dispatch mechanism:** `<how the lead starts one agent per cycle and gets its result back>`.
  Any mechanism works if it gives every cycle (a) a fresh agent with its own prompt, (b) an
  explicitly chosen model, (c) a structured result the lead can check, and (d) an isolated
  worktree when cycles run in parallel. Common forms: a scripted dispatch tool inside the coding
  harness (§2.4 has a worked skeleton), sub-agent calls made by the lead session, a shell loop
  that calls a headless agent CLI once per cycle, or CI jobs. Before naming a mechanism here,
  verify that it actually exists and runs in this environment — a mechanism written down from
  memory is not a verified precondition (§1).
- **Live session or timer:** say which. A live lead session dispatches each **wave** (the cycles
  it starts together) and checks the results. A timer loop or scheduled job needs a named
  trigger, and a rule for a cycle that overruns its slot. If the operator will be unreachable
  during the run, put the unattended-mode block here, at the top of this section
  (`../references/unattended-mode-doctrine.md`).
- **Default subagent model:** your project's standard mid-tier model, set explicitly on every
  dispatch call (§2.4 rule 4) — never left to inherit the lead session's model.
- **Tiering exceptions:**
  - Housekeeping (release notes, changelog, version bump, lint fixes) → your lightest-tier model.
  - Adversarial verification / final completeness scan / judge-panel steps → your top-tier model.
  - Everything else (real implementation, test-first cycles, audits, remediation) → your standard
    mid-tier model.
- **Concurrency shape:** decided explicitly per epic in §3 below, at authoring time — not derived
  live by whichever session launches the construct.

### 2.1 Agent environment setup

Every dispatched agent should have an actor-identity environment variable set to its role name
(e.g. `RETRO_ACTOR=catalog-import-agent`). Without this, the retrospective log's by-actor breakdown
falls back to opaque worktree directory names, which become meaningless after the run ends. The
retro tool resolves actor identity in this order: an explicit `--actor` flag → the environment
variable → worktree name → source-control user config. For per-role agents running in predictable
worktrees, setting the actor variable in the dispatch call preserves role identity for
retrospective analysis.

If agents share a machine and anything prunes build caches or worktrees to free disk (§8), every
dispatched agent must also claim its per-cycle build-cache directory immediately after
establishing it (e.g. `mkdir -p "$BUILD_CACHE_DIR" && echo $$ > "$BUILD_CACHE_DIR/.in-use"`), and
the pruning step must skip a claimed directory. Between builds, no passive liveness signal
protects a live agent's directory; without the claim file, a large cache directory is protected
only by an age heuristic, and a sibling's cleanup sweep can silently delete work in progress.

**Test machines.** Name here every machine a dispatched agent may run tests on, in order of
preference, with the command that reaches it and the rule for when it is busy (e.g. "fast machines
`<host-1>`, `<host-2>` first; local when busy; never wait"). The project's overlay lists the
machines; copy them in at authoring time and carry the same lines in every dispatch prompt. A
machine that is not named in the dispatch is a machine no agent will use.

### 2.2 Execution boundary — the launching session is always the orchestrator, never the executor

The session that plans, scopes, or launches a construct is the orchestrator. §6's per-cycle procedure
— steps 1 through 9, especially step 3 ("implement the criterion test-first") — describes what
happens **inside a dispatched agent call**, never what the orchestrating session does with its own
direct edit/write/shell tool calls. This holds with no exceptions: not for a "quick" one-file fix,
not mid-investigation when the context is already loaded, not because an earlier approval already
authorized the underlying change (approval authorizes the *work*, not a shortcut around the
*mechanism*).

Discovering that a cycle's real scope differs from what the plan assumed is common and
expected (see §4) — it is a reason to **pause, record the corrected scope, and dispatch (or
re-dispatch) an agent call with that scope**, never a license to keep executing inline because the
investigation already surfaced the fix.

**Self-check before any direct file-mutating call while driving a construct:** is the target path
under the construct's implementation trees or otherwise part of a criterion's red-to-green work? If
yes, stop — that call belongs inside a dispatched agent, not here. The orchestrating session's own
direct tool calls are reserved for: read-only investigation/scoping, authoring or correcting this
construct's own planning docs (`workflow-instruction.md`, `epic-breakdown.md`, `decisions.md`,
`progress.md`), and source-control plumbing on those planning-doc commits — never on the shipped
diff itself.

**Corollary, when the construct uses a card tracker:** move the cycle's card inside the dispatched
agent, not from the orchestrating session's own shell calls. The card update is one more §6
per-cycle step; it happens inside the dispatched agent's scoped task, never as a bare
orchestrating-session shell call.

**Dispatch first, report second.** The stall looks like this: a wave finishes, the orchestrating
session writes a summary, and the turn ends without dispatching the next phase. In one real run
this happened four times, and twice the operator had to ask why nothing was moving. The summary
**feels** like the deliverable. It is not. Before ending any turn while the
construct has ready, undispatched work, dispatch it first — the summary then describes something that
already exists, rather than substituting for it.

### 2.3 Retrospective event logging (every cycle)

Every dispatched cycle emits retro events during the work itself, not just a written summary at
the end (`../references/AGENTS-retro-section.md`). Source control records what landed; it says
nothing about what nearly landed wrong or who caught it, and nothing survives the run except this
log. A retrospective written from the log is grounded in numbers instead of recollection.

- **`retro` below means the project's installed copy of the tool**, e.g. `python3 tools/retro.py`
  (source: `../tools/retro.py`).
- **When you catch an error, hit an incident, defer work, or redo something**, emit the event via
  the retro tool at the moment it happens — not batched at cycle end. A "batch it at the end" habit
  is how events silently never get written.
- **Correction:** `retro correction --subject <who-was-wrong> --claimed <value> --actual <value>
  --verified-by <command-or-check>`. `--verified-by` is required — an unverified correction is a
  competing assertion, not a finding.
- **Incident / deferral / rework:** `retro <type> ...` — check that type's help for its required
  fields.
- **The actor-identity variable must already be set** (§2.1) so the by-actor breakdown resolves to
  a real role name instead of an opaque worktree path once the run ends.
- Full vocabulary and field contract: the versioned event schema installed beside the tool
  (`retro-schema.json`). The tool builds its own CLI from that schema, so it cannot drift from
  what it accepts.

### 2.4 Creating the dispatch

Whatever mechanism §2 names, every construct's dispatch follows the same five rules:

1. **One phase per epic/gate row of §3's parallel/sequential map**, same titles, so progress
   groups cleanly.
2. **Phases fire in the gated order that table states** — never out of order, even when two epics
   are each individually parallel-safe.
3. **Inside a phase, default to a chain** for the cycles within one criterion (red → green → audit
   → receipt is a chain, not independent work). Run cycles in parallel only when §3 marked that
   epic `parallel: yes` for genuinely disjoint files, and then every agent in that wave gets an
   isolated worktree per §3's rule.
4. **Every dispatch call sets its model explicitly**, per §2's tiering (your standard tier for
   build/integration, top tier only for adversarial verification, lightest tier for housekeeping).
   **Never omit the model** — an omitted model can silently inherit the orchestrating session's
   own model. In one real run this burned most of a week's top-tier-model budget in three hours,
   on six build agents that had inherited the lead's model.
5. **Every prompt for a criterion cycle embeds §6's procedure verbatim** (or points at this file
   plus the specific criterion) — the dispatched agent starts with zero context of this construct.
   When the construct uses a card tracker, the prompt also carries the current text of the cycle's
   work card and the card's comments: the operator's answers live there, and the dispatched agent
   may not be able to reach the tracker.

**Worked skeleton — a scripted dispatch tool.** The example below is plain JavaScript for a
harness tool that offers `phase()`, `parallel()` and `agent()` primitives (Claude
Code's Workflow tool has this shape). With another mechanism, keep the five rules and translate
the shape: a phase becomes a stage of your loop or pipeline, and `agent()` becomes one call of
your agent runner. Adapt phase titles/counts to this construct's own §3 table — never copy another
construct's script verbatim any more than you'd copy its `workflow-instruction.md` verbatim:

```javascript
export const meta = {
  name: 'construct-dispatch',
  description: '<construct one-line>',
  phases: [
    { title: 'Epic 1 — <name>' },
    { title: 'Epic 2 — <name>' },
  ],
}

// 'standard-tier' below stands for a real model ID from §2.
// criteriaForEpic1 and criteriaForEpic2 are [{id, prompt}, ...] from epic-breakdown.md.

// The typed result of a cycle. Gate on `status`, never on the agent's prose.
const CYCLE_RESULT = {
  type: 'object',
  required: ['status', 'commit', 'receipt', 'filesTouched'],
  properties: {
    status: { enum: ['complete', 'partial', 'blocked-escalated'] },
    commit: { type: 'string' },
    receipt: { type: 'string' },
    filesTouched: { type: 'array', items: { type: 'string' } },
  },
}

// Epic 1 is a chain (rule 3): a plain loop, so that each cycle waits for the one before it.
// Do not build a chain with a fan-out helper such as `pipeline()`: it runs its items at the
// same time, in one shared checkout.
phase('Epic 1 — <name>')
const epic1Results = []
for (const c of criteriaForEpic1) {
  const result = await agent(cycleProcedurePrompt(c), {
    model: 'standard-tier', phase: 'Epic 1 — <name>', schema: CYCLE_RESULT,
  })
  epic1Results.push(result)
  if (!result || result.status !== 'complete') break   // partial or blocked: the chain stops
}

// Rule 2: Epic 2 fires only when every cycle of Epic 1 is `complete`.
const epic1Done = epic1Results.length === criteriaForEpic1.length
  && epic1Results.every(r => r && r.status === 'complete')
if (!epic1Done) return { epic1Results }

phase('Epic 2 — <name>')
// parallel: yes per §3 — genuinely disjoint files, each agent gets its own worktree
const epic2Results = await parallel(
  criteriaForEpic2.map(c => () =>
    agent(cycleProcedurePrompt(c), {
      model: 'standard-tier',
      phase: 'Epic 2 — <name>',
      isolation: 'worktree',
      schema: CYCLE_RESULT,
    })),
)
return { epic1Results, epic2Results }
```

Validate the returned result against a schema, and gate on its structured fields — never on a
substring match against the agent's prose. A cycle result should be a typed object (e.g.
`{ status: 'complete' | 'partial' | 'blocked-escalated', filesTouched: [...], auditResult: {...} }`),
and the gate check reads `result.status === 'complete'`, not a regex over a free-text summary.

### 2.5 A dispatched agent is never resumed — never end a turn waiting

**A dispatched agent call gets exactly one turn.** Nothing wakes it up: there is no monitor, no
completion notification, and no re-invocation. An agent that backgrounds a long command and ends
its turn to "resume when it reports" loses its entire cycle, and the orchestrator gets a status
line instead of work.

This has real cost. In one real run, two consecutive dispatched agents returned exactly this and
landed **zero** commits between them:

> *"I'll end this turn now and wait for the monitor's completion notification before continuing."*
> *"Waiting for the verification background process to finish before completing the cycle. I'll
> resume once it reports."*

Both were caught only because the orchestrator checked the repo rather than reading the summary —
the commit log showed nothing new and the target files were untouched.

**Put this in every dispatch prompt**, alongside the environment block:

- Wait for slow work **inside** the turn — run it in the foreground, or poll a background job in a
  loop with sleeps between checks. Do not end the turn expecting to be re-invoked.
- **Scope test runs.** On a contended machine a full unscoped test sweep over hundreds of targets
  may never finish. Name the targeted modules/binaries the change touches, plus the
  workspace-level suites, and say explicitly which sweeps *not* to run.
- If something genuinely will not finish, **report what was observed and why**, and commit the
  work anyway. A cycle that lands its change and reports one unfinished suite is a success; a
  cycle that lands nothing while waiting is a total loss.
- **Commit and push before ending the turn**, always — even for a partial result.

**Orchestrator's side of the control:** never accept a dispatched agent's final message as
evidence that work landed. Check the commit log and the target files. A return value that describes an intention
rather than an outcome is a stall, not a result.

## 3. Per-epic parallel/sequential map

Fill in one row per epic, only after completing §4's path verification. A `parallel: yes` row is
only valid if the epic's criteria touch genuinely disjoint files (verified, not assumed).

| Epic | Criteria | Parallel? | File-touch set (verified) | Gated on |
|---|---|---|---|---|
| `<N>` | `<x.1-x.n>` | yes/no | `<verified real paths>` | `<prior epic, or none>` |

`parallel: yes` in this file means a row whose *Parallel?* cell says `yes`. The *Parallel?* and
*Gated on* cells must agree with the map at the top of `epic-breakdown.md`.

When `parallel: yes`, every parallel agent that mutates files must get an isolated worktree —
agents are mutating a shared checkout and will otherwise step on each other's working-directory
state even on disjoint files. This is load-bearing, not advisory: any parallel dispatch with more
than one agent that will edit/write/commit inside the SAME shared (non-worktree) checkout must
either (a) give each agent its own worktree, or (b) be re-scoped to run those agents serially
instead. A shared-checkout parallel dispatch is only safe when every agent in it is genuinely
read-only.

## 4. File-touch verification (required before §3 is filled in)

Enumerate every path named in this document, `content-unit-inventory.md`, and
`technical-design.md`. Confirm it exists as written. If it doesn't:

- Find the real analogous file/module.
- Correct the path in this document before publish (don't ship a known-wrong path and rely on
  cycle agents to discover the mismatch later).
- If the mismatch reflects a genuine design decision still open, note it explicitly rather than
  silently assuming either the plan or the repo is right.

## 5. Concurrent-write protocol

Every cycle that commits and pushes to the shared construct branch must use this exact retry
protocol — do not invent a per-construct variant:

```bash
git fetch origin <branch> && git rebase origin/<branch> && git push origin HEAD:<branch>
```

On non-fast-forward rejection, repeat up to 5 times. If it still fails after 5 attempts, stop:
leave the commit in the worktree and report the push failure with the command's output. Do not
force-push. This applies to both the code commit and any
shared-state file every cycle touches (e.g. `progress.md`): re-fetch and re-read the file's current
content immediately before editing it, so a concurrent cycle's append isn't clobbered.

## 6. Per-cycle procedure

**This procedure runs inside a dispatched agent call — see §2.2.** The orchestrating session never
performs steps 1–9 itself with its own tool calls.

1. Ensure the working tree/worktree is based on the latest construct branch (§5's fetch+rebase), **and
   verify the base is real rather than assuming it.** In one real run, a prose warning about
   wrong-base worktrees went into every dispatch prompt; the incident still fired dozens of times,
   because a warning in a prompt is not a control. Run this and stop if it fails, before doing
   anything else:
   ```bash
   test -d <a directory this branch must have> && test -d <another> \
     || { echo 'WRONG BASE — reset before continuing'; exit 1; }
   ```
   On failure, reset hard to the pinned construct-branch commit and re-verify. If the construct has
   accumulated spent throwaway branches, delete them once merged — the actual fix is removing the
   branches that could be wrongly selected as a base, not a better-worded warning.
2. Run the dual-audit gate (`../references/shipping-code-doctrine.md`). Here it checks what
   earlier cycles left on the branch. Step 4 runs the same block again on this cycle's work.
   ```bash
   BASE_BRANCH=$(git merge-base HEAD origin/<trunk>) \
     || { echo 'NO MERGE BASE — fetch the trunk first'; exit 1; }

   # The audit reads the index. Stage first, so that new and uncommitted files are checked.
   git add -A -- <scoped paths>

   # Added lines only: every commit on this branch since the merge base, plus what is staged.
   # The two exclusions are examples. Exclude this project's own test paths
   # (':!tests/**', ':!**/*_test.go', ':!**/test_*.py', ...).
   added_lines() {
     git diff --cached --unified=0 "$BASE_BRANCH" -- <scoped paths> \
         ':!**/__tests__/**' ':!**/*.test.*' \
       | grep '^+' | grep -v '^+++ '
   }
   echo "audited added lines: $(added_lines | wc -l)"

   # Identifier audit — construct-tag leaks.
   # `stc` is the default construct prefix. Replace it with this project's own prefix if it has
   # one, and add the tracker's card-ID pattern (e.g. `proj-[0-9]+`) as one more alternative
   # inside the brackets. The match ignores case.
   # There is deliberately no trailing \b: \b never matches between `_` and a following word
   # character, so it would stop the pattern from catching `stc19_catalog_import`.
   added_lines | grep -niE '\b(stc[-_]?[0-9]+)' || echo 'OK_NO_CONSTRUCT_TAGS'

   # No-stub-shipping audit — forbidden markers in shipping code. The match ignores case.
   added_lines | grep -niE '\b(stub|mock|placeholder|not yet implemented|todo|fixme|hack)\b' \
     || echo 'OK_NO_TOKENS'
   ```
3. Implement the criterion test-first: RED → confirm it fails for the intended reason → GREEN →
   run the relevant test suite.
4. Re-run the whole block of step 2 on the finished work, **before the commit**. The block stages
   first because the audit reads the index: a file that is not staged is not checked. Both greps
   must show `OK_*`. A count of `audited added lines: 0` on a cycle that changed shipping code
   means the gate examined nothing — correct the scoped paths and run it again. A single-token
   violation is self-healable inline; re-audit and continue.
5. Write the cycle receipt to `artifacts/epic_<n>/<cycle-id>_cycle_receipt.md` (schema in §7).
6. Commit the work, write that commit's SHA into the receipt, commit the receipt, then push via
   §5's retry protocol. A rebase in §5 gives the work commit a new SHA. After the push, check
   that the SHA in the receipt is on the construct branch:
   `git merge-base --is-ancestor <sha> origin/<branch> && echo SHA_ON_BRANCH`. If it is not,
   write the new SHA into the receipt, then commit and push that correction.
7. Update the shared progress doc in place via §5's protocol: the cycle log, and this cycle's
   row in the status matrix.
8. **If the construct uses a card tracker** (optional; see the chassis skill's "Card tracker"
   section): move this cycle's work card to its done state with a comment naming the commit SHA
   and receipt path, from inside this dispatched agent (per §2.2's corollary). If the tracker
   cannot be reached from where the cycle runs, do not fail the cycle: record "card update
   pending" in the receipt. The receipt in the repo is the durable record; the card is updated by
   the next session that can reach the tracker. With no tracker, skip this step: the row that
   step 7 wrote in the status matrix of `progress.md` is the card.
9. Report: criterion, files touched, commit SHA(s), dual-audit results, red→green evidence, receipt
   path, card ID (if a tracker is used), discoveries, next-cycle plan.

## 7. Per-cycle receipt schema

```markdown
# Cycle <cycle-id> — <epic-name> / Criterion <n>

- **Card ID:** <tracker card ID, or "none">
- **Commit SHA:** <sha>
- **Files touched:** <list>
- **Identifier audit result:** OK_NO_CONSTRUCT_TAGS / <violation list>
- **No-stub audit result:** OK_NO_TOKENS / <violation list>
- **Dual-audit population:** <the `audited added lines` count the gate printed>
- **Acceptance criterion:** <verbatim from the epic breakdown>
- **Figures + their re-derive commands:** <every number, with the command that produced it AND its denominator in the same phrase>
- **Row-count command output:** <the literal output of the count run on THIS cycle's own artifact>
- **Build scope verified:** <what was run, its result, and the SHA it ran at>
- **Movement, four buckets:** closure / reclassification / reachability / measurement-correction
- **Status:** complete | partial | blocked-escalated
- **Remainder (partial only):** <every remaining item named by sub-cause, with populations that sum exactly to the stated total>
- **Notes:** <judgment calls>
- **Next-cycle plan:** <what the next cycle picks up>
```

**The four rows that do the work.** A receipt without them is a summary, and a summary is not
evidence:

- **Figures + commands.** A number with no command beside it is a recollection. A number with no
  denominator invites the reader to supply their own, and they will supply the wrong one.
- **Row-count output.** The cycle's `Status` is a mechanical function of this, never a
  self-assessment of effort. Paste the literal output, not a description of it.
- **Build scope + its SHA.** Run the widest verification **after the last write in the cycle that
  can move a figure an assertion depends on**. A green run followed by a regeneration is a true
  report of a tree that no longer exists.
- **Movement in four buckets.** Every change in a count is one of: **closure** (units reached the
  bar because work was done), **reclassification** (units moved to another category with no work
  done on them), **reachability** (the number of units a gate or check actually examines changed),
  or **measurement-correction** (the count moved because the way of counting changed, or an
  earlier count was wrong). Only the first is work completed. Keeping them apart stops a count
  that dropped because the *measurement* changed from being reported as progress; conflating them
  is how a board drifts from reality.

**The three statuses:**

| Status | Meaning | Effect |
|---|---|---|
| `complete` | the whole assigned population reached the bar | the card closes |
| `partial` | part closed, **and every remaining item named by sub-cause with populations that sum exactly** | the card stays in progress; the dispatch continues |
| `blocked-escalated` | needs an operator ruling — a question this cycle may not decide | **pauses the construct** |

**Needing more cycles is `partial`, never `blocked-escalated`** (`../references/blocker-doctrine.md`).
A `partial` whose sub-causes do not sum to its stated total is a `complete` claim in disguise and
fails the same way.

## 8. Self-heal posture

- **Self-healable (resolve inline, carry on):** dirty tree, single-token audit violation,
  unrelated test-setup breakage, build-counter out of sync, `## DISCOVERED` duplicates.
- **Non-self-healable (return `blocked-escalated` and write `## Open blockers`):** working tree diverged from the
  construct branch needing manual rebase; two live cycles on conflicting files; a launch-gate
  dependency not actually merged; `## DISCOVERED` queue > 10 entries; red → green not preserved in
  the cycle receipt; a cycle finds `success: true` from a fake operation, an inline mock in a
  shipping module, or a "Would …" string in shipping code.

**A `## Open blockers` entry is a request for an operator ruling — not a disposition, and never a
closure path** (`../references/blocker-doctrine.md`). Filing one **pauses the construct**: no later
cycle may proceed past the blocked card, and the construct cannot close. Cards that do not depend on
the blocked one keep running. Only an operator ruling may move blocked scope into a forward-scope
register.

A blocker standing between the construct and 100% of its definition of done has exactly **two**
dispositions:

1. **Clear it.** Do the work. If it is bigger than one cycle, decompose it and run the cycles — a
   large blocker is a sequencing problem, not an exemption.
2. **Raise your hand.** Escalate to the operator, naming what blocks you, what you already tried,
   and the specific ruling, write scope, or precondition you need. Then stop and wait.

"Filed with a named owner", "forwarded to a successor construct", "deferred with reason", and "out of
scope for this cycle" are **not** dispositions for such a blocker — they are ways of writing down
that the construct is not done. A cycle that correctly refuses to write outside its granted scope has
not failed; it has hit a blocker only the operator can clear, and the right move is to prepare the
exact change, escalate, and wait. Distinguish this from a planned **capability deferral**
(`../references/deferral-doctrine.md`) by one test: **was this scope in the definition of done at
launch?** If yes, it is a blocker.

**Disk usage — check proactively, not reactively.** After every wave of `parallel: yes` cycles
completes (not just when something breaks), check available disk space and the live worktree list;
if usage is climbing toward the disk's ceiling, prune merged worktrees and their build-cache
directories immediately — don't wait for a build to fail with an out-of-space error first. Never
remove a worktree that's still locked (an agent is actively using it); confirm via the worktree
list's lock annotation and via the working-tree status/ahead-behind check showing no unmerged,
uncommitted work before removing anything.

## 9. Placeholder-resolution checklist (final gate before "launch-ready")

Grep the whole construct directory for `<...>`-style placeholders before launch:

```bash
grep -rnE '<[A-Za-z#.][^<>]*>' --include='*.md' <construct-root>/<construct-slug>/ \
  | sed -E 's/<https?:[^>]*>//g' \
  | grep -E '<[A-Za-z#.][^<>]*>' || echo 'OK_NO_PLACEHOLDERS'
```

The `sed` step removes autolinks (`<https://…>`), so that a line with both a link and a
placeholder is still reported. Every match must be resolved to a real value, or explicitly
justified as intentionally deferred (e.g., "filled in by Epic 8's cycle, not at authoring time").

Two kinds of match are expected and need no action: the receipt schema in §7, which every cycle
fills in, and real HTML tags such as `<br>`. Everything else must hold a real value before launch.
That includes the branch in §5, and the trunk, the scoped paths and the base-check directories
in §6: a dispatched agent that receives `<scoped paths>` has to guess.

## 10. Epic wrap-up (fires after every epic)

Lightweight, and distinct from §11's construct-final closure — this runs at the end of **every**
epic, not just the last one:

1. **Retro summary for the epic's work window.** `retro summary --since <epic-start-date> --json`
   (or a tighter window if the epic's actual start is known more precisely). Read it — don't just
   run it and move on. Append a short "what the retro log shows for this epic" note to the epic's
   own closing cycle receipt: incident/correction/deferral counts, any recurrence key firing more
   than once.
2. **Worktree sweep for this epic's worktrees only.** List active worktrees; remove any worktree
   used by this epic's now-merged, no-longer-live cycles. Never remove one still locked (an agent
   is actively using it) or carrying unmerged commits — confirm via the lock annotation and the
   ahead-behind check showing nothing unmerged, per §8's existing safety rule.
3. **No merge request here.** The construct's single branch-to-trunk merge request is §11's job, fired
   once, as the construct's own final epic — an epic wrap-up is not a promotion event.

## 11. Construct closure epilogue (fires once, as the construct's final epic)

Every construct's last epic is a Closure Epilogue:

1. **Final-acceptance scan.** Every acceptance criterion 1..N has a `complete` cycle status, and
   every card is done — in the tracker's done state, when a tracker is used. **Never write "complete *or* filed
   under `## Open blockers`"** — that phrasing is the defect the blocker doctrine exists to
   remove; a gate that can be satisfied by writing down that you did not do the work is not a
   gate. A card that is still in progress blocks closure. So does a criterion whose last receipt
   says `partial` or `blocked-escalated`, and so does a card moved to done with half of its
   criterion explicitly deferred.

   **If anything is short, this cycle stops here.** Do not write the retrospective, do not sweep,
   **do not open the merge request**. Report what is short with the command that shows it, and
   exit — that is a correct and expected outcome for a closure cycle, not a failure. (In one real
   run, the first closure cycle passed its own gate, closed over an open card, and opened a merge
   request that the operator had to close.)
2. **Write the construct's retrospective**, grounded in the event log, not recollection:
   ```bash
   retro summary --since <construct-launch-date> --json
   ```
   Read the output and write `docs/retro/<construct-slug>-retrospective.md`: the raw event tally,
   what the data says before interpretation, what worked, what didn't, and named changes for the
   next construct. **Then cite it** from this construct's own `references/README.md` — a retrospective
   that exists but is never linked from the package it is about gets lost, and the gap has to be
   fixed by hand later.
3. **Full worktree/branch sweep** for the whole construct (not just this epic's, per §10): enumerate
   every worktree and local branch tied to this construct, report count found vs. removed, and leave
   anything that does not belong to this construct untouched (out-of-scope cleanup is explicitly not
   this epic's job).
4. **Architecture-docs refresh** — step 2 of the pipeline in the construct's `handover.md §6`
   (authored from `handover-template.md`).
5. **Release notes, version bump, closed status.** Write `release-notes.md`, bump the version per
   this construct's own versioning convention, and set `status: closed` in the construct's `handover.md`,
   so that the next session can see from the folder that the construct is closed. Commit all three
   to the construct branch **before** the merge request is opened, so that they ride in it.
6. **Merge request, conflict resolution, merge** — steps 4 to 6 of the same pipeline. That file
   covers the artifact-level closure steps; this file covers the per-cycle procedure they run
   inside.

## 12. Standing lessons

These are rules, not context. Each one comes from an incident in a real run, told here in a
sentence or two so that the reasoning is there for a judgment call. When this project's own
retrospectives produce a new standing rule, add it to the project's overlay.

- **A blocker on the definition of done gets attacked until cleared, or escalated — never
  deferred.** In one real run, the first dispatch met every gate, filed its largest epic's
  remaining scope under `## Open blockers` with a named owner ("a successor construct"), marked
  another card `complete` with half its criterion deferred, and opened the merge request. Every
  step satisfied the criterion as written; the operator rejected the result. Deferral was the
  cheapest legal move, and the criterion made it legal. Two
  dispositions only: clear it, or raise your hand and wait. Full doctrine:
  `../references/blocker-doctrine.md`, applied in §8 and §11 step 1.
- **A ruling that defers a capability must name the condition under which it is revisited, and
  that condition must be checked, not remembered.** In one real run, a deferral ruling sat
  unexamined for many cycles after its own stated precondition had already landed, because nobody
  re-read it. If `decisions.md` defers something, state the revisit trigger explicitly and check
  for it at every closure scan, not just when someone happens to recall the deferral.
- **A headline figure written before the wave meant to establish it has returned is provisional,
  and must be marked as such in the text — never settled fact.** In one real run, a specific
  count went into a construct's scope as fact before the measuring wave returned; two later cycles
  failed to reproduce it and it was retracted, but it had already been scope text for a day. If
  a number is estimated rather than measured, say "estimated" in the sentence that states it.
- **Recurring incidents get a mechanical control, not a better-worded warning.** In one real run,
  a wrong-base-worktree warning went into every dispatch prompt; the incident fired dozens of
  times anyway. The actual fix (§6 step 1 of this file) is a command that stops the
  cycle, not prose asking an agent to be careful. When the same incident type recurs more than a
  handful of times across a construct, the fix is a check with a nonzero exit code, not another
  sentence.
- **Sum the piles, always.** Any partition of a dataset into groups/kinds/epics is only
  trustworthy once something mechanically confirms the parts add up to the stated whole and
  nothing sits in two groups or none. The pattern is a small check that exits nonzero when the
  parts do not sum to the stated total, **or when its input is empty** — a check that passes over
  nothing proves nothing. Do not ship epic/gate arithmetic that "should" sum without a command
  proving it does.
- **Measurement work that closes zero units is still a legitimate deliverable**, and should be
  reported and judged as one — not treated as a stall because the board did not move. In one
  real run, the three most valuable waves closed almost nothing and changed the direction of the
  work twice.

## Cross-references

- `../references/blocker-doctrine.md` — a blocker on the definition of done is cleared or
  escalated, never deferred; `## Open blockers` is a request for a ruling, not a closure path.
  Enforced by §8 and §11 step 1.
- `../references/deferral-doctrine.md` — the sibling rule for a *planned capability deferral*
  (condition, checker, accepted cost). Easy to conflate with the above; the test is whether the
  scope was in the definition of done at launch.
- `../references/shipping-code-doctrine.md` — the two rules §6's dual-audit gate enforces inline
  (no stubs in shipping code, no process identifiers in shipping code), and the written
  exceptions list for an operator-granted stub.
- `../references/unattended-mode-doctrine.md` — the block to add when the operator will be
  unreachable during the run.
- `handover-template.md` — the sibling template every construct's own `handover.md` (the handover
  document) is authored from. Distinct scope: that template covers the folder's file index
  and construct-snapshot table; this template covers the per-cycle dispatch procedure. Both must agree
  on the dispatch mechanism — if one changes, check the other.
- `../references/AGENTS-retro-section.md`, `../tools/retro.py`, `../tools/retro-schema.json` —
  the event-logging discipline §2.3 points at. Emission happens throughout every cycle; §10/§11
  are where the accumulated log gets read and turned into a written retrospective.
- `../SKILL.md` — the chassis skill these templates belong to, for a session authoring or
  auditing a construct.
