---
title: "stc-01 — Workflow instruction"
status: launch-ready
scope: docs/stc/stc-01-two-book-ingest
artifact_type: workflow-instruction
related_artifacts:
  - docs/governance/shipping-code-doctrine.md (the two rules §6's dual-audit gate enforces)
  - docs/governance/blocker-doctrine.md
  - docs/governance/deferral-doctrine.md
---

# stc-01 — Workflow instruction — Dispatch procedure

This file is the dispatch procedure of `stc-01`. It was authored from the chassis template
`workflow-instruction-template.md`, and not from another construct's copy. It states the current
procedure only. It is not a changelog.

## 0. Construct at a glance

- **Branch:** `series/9`
- **Board:** `Almanac stc-01`
- **Dispatch mechanism and cadence:** named in §2
- **Epics / criteria:** 4 / 9
- **First concrete version value:** `0.9.432` (§1 item 7)

## 1. Pre-launch checklist

The lead ran every command in this section on 2026-10-21, on `series/9` at `e4a7c10`. The text
below each command is its real output.

1. **Board reachable, work cards created.**

   ```bash
   curl -fsS -H "Authorization: Bearer $TRACKER_TOKEN" \
     'https://youtrack.almanac.example/api/issues?fields=idReadable&query=subtask%20of:%20ALM-140' \
     | jq -r '.[].idReadable' | sort | tr '\n' ' '
   ```

   ```text
   ALM-141 ALM-142 ALM-143 ALM-144 ALM-145 ALM-146 ALM-147 ALM-148 ALM-149
   ```

   Nine work cards: one for each cycle in `epic-breakdown.md`.

2. **Construct branch is on the remote, pushed and ahead of the trunk branch.**

   ```bash
   git ls-remote --heads origin series/9
   git rev-list --left-right --count origin/develop...origin/series/9
   ```

   ```text
   e4a7c109b35d8f2a6c41e07d93bb5a28f60c1d74	refs/heads/series/9
   0	3
   ```

3. **Predecessor's closure merge request is merged to the trunk branch.** `6a0d2f7` is the closure
   merge of REL-27.

   ```bash
   git merge-base --is-ancestor 6a0d2f7 origin/develop && echo PREDECESSOR_MERGED
   ```

   ```text
   PREDECESSOR_MERGED
   ```

4. **The tracker credential is present.** The dispatch prefix reads the token from the secret-store
   entry `almanac/tracker`, field `token`. Nothing prints it.

   ```bash
   test -n "$TRACKER_TOKEN" && echo TOKEN_PRESENT
   ```

   ```text
   TOKEN_PRESENT
   ```

5. **Working tree clean** on the construct branch.

   ```bash
   git status --porcelain | wc -l
   ```

   ```text
   0
   ```

6. **Doctrine gates.** The project's copies of the doctrines are real files that a dispatched
   agent can read. `docs/governance/shipping-code-doctrine.md` is the source of record for the
   audit content. The inline grep commands in §6 are what enforces it.

   ```bash
   ls docs/governance/
   ```

   ```text
   blocker-doctrine.md
   deferral-doctrine.md
   reserved-fields.md
   shipping-code-doctrine.md
   stubs-registry.md
   ```

7. **Version value captured.**

   ```bash
   git describe --tags --abbrev=0 origin/develop
   ```

   ```text
   v0.8.431
   ```

   `develop` is at `0.8.431`. The next merge is build 432. This construct ships from `series/9`,
   so it ships as `0.9.432`. The number is provisional until the merge, because all branches
   share the build counter (decision 9).

8. **Artifact directories exist and are empty**, one per epic.

   ```bash
   for n in 1 2 3 4; do
     dir=docs/stc/stc-01-two-book-ingest/artifacts/epic_$n
     printf 'epic_%s %s\n' "$n" "$(find "$dir" -type f ! -name .gitkeep | wc -l)"
   done
   ```

   ```text
   epic_1 0
   epic_2 0
   epic_3 0
   epic_4 0
   ```

9. **The oracle is on its pin, and the pin holds both books** (forward-scope prerequisite P-1).

   ```bash
   scripts/verify.sh --stage preflight-oracle
   cargo run -q -p almanac-ingest -- count --book companion --source oracle
   ```

   ```text
   preflight-oracle: OK (ORACLE_SHA=5e1b9c7)
   companion    options 375  tables 98   items 170  total 643
   ```

10. **Test lanes reachable.**

    ```bash
    for guest in test-a test-b; do ssh "$guest" 'hostname; nproc' | tr '\n' ' '; echo; done
    ```

    ```text
    test-a 16
    test-b 16
    ```

11. **The dispatch mechanism runs here.** A dry run of the script in §2.4, with one cycle and a
    prompt that asks for the typed result only, returned:

    ```text
    {"status":"complete","commit":"none","receipt":"none","filesTouched":[]}
    ```

12. **The three document gates pass**: §9 has the commands and their output.

## 2. Orchestration mode

Standing policy — state it here once per construct rather than re-deriving it mid-launch:

- **Dispatch mechanism:** a scripted dispatch tool in the harness (overlay, section 5). The script
  in §2.4 starts one agent per cycle. It gives every cycle (a) a fresh agent with its own prompt,
  (b) an explicitly chosen model, (c) a structured result the lead can check, and (d) an isolated
  worktree when cycles run in parallel. It was verified in this environment before launch (§1
  item 11).
- **Live session or timer:** a live lead session. It dispatches each **wave** (the cycles it
  starts together) and checks the results. There is no timer. The operator can be reached during
  the run, so this construct has no unattended-mode block.
- **Default subagent model:** `mid-2026-09`, the standard tier (decision 9), set explicitly on
  every dispatch call (§2.4 rule 4) — never left to inherit the lead session's model.
- **Tiering exceptions:**
  - Housekeeping on its own (a lint fix, a card update) → `light-2026-09`, the lightest tier.
  - Adversarial verification and the final completeness scan → `top-2026-09`, the top tier:
    cycles c1.2, c2.2 and c4.1.
  - Everything else (real implementation, test-first cycles, audits, remediation) →
    `mid-2026-09`.
- **Concurrency shape:** decided explicitly per epic in §3 below, at authoring time — not derived
  live by whichever session launches the construct.

### 2.1 Agent environment setup

Every dispatched agent should have an actor-identity environment variable set to its role name
(here `RETRO_ACTOR`; the role names are listed below). Without this, the retrospective log's by-actor breakdown
falls back to opaque worktree directory names, which become meaningless after the run ends. The
retro tool resolves actor identity in this order: an explicit `--actor` flag → the environment
variable → worktree name → source-control user config. For per-role agents running in predictable
worktrees, setting the actor variable in the dispatch call preserves role identity for
retrospective analysis.

Role names in this construct: `lead`, `fg-prebuild`, `fg-verify`, `fg-parity`, `co-prebuild`,
`co-verify`, `co-parity`, `reach` and `closure`.

If agents share a machine and anything prunes build caches or worktrees to free disk (§8), every
dispatched agent must also claim its per-cycle build-cache directory immediately after
establishing it (e.g. `mkdir -p "$BUILD_CACHE_DIR" && echo $$ > "$BUILD_CACHE_DIR/.in-use"`), and
the pruning step must skip a claimed directory. Between builds, no passive liveness signal
protects a live agent's directory; without the claim file, a large cache directory is protected
only by an age heuristic, and a sibling's cleanup sweep can silently delete work in progress.

**Test machines** (overlay, section 6). Every dispatch prompt carries these lines:

1. The test guests `test-a` and `test-b` first (`ssh test-a`, `ssh test-b`). One holder per guest.
2. The lead's machine when a guest is busy or down, within its three build slots.
3. Never wait for a guest. Ask for a guest reset once. If the reset is ignored, report it and use
   another lane.
4. Every test runs through `scripts/run_tests.sh`. The full `scripts/verify.sh` runs once per
   code state: in this construct, in cycle c3.2.

A machine that is not named in the dispatch is a machine no agent will use.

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
the end (`AGENTS.md`, section "Retrospective events"). Source control records what landed; it says
nothing about what nearly landed wrong or who caught it, and nothing survives the run except this
log. A retrospective written from the log is grounded in numbers instead of recollection.

- **`retro` below means `python3 scripts/retro.py`**, the project's installed copy of the tool.
- **When you catch an error, hit an incident, defer work, or redo something**, emit the event via
  the retro tool at the moment it happens — not batched at cycle end. A "batch it at the end" habit
  is how events silently never get written.
- **Correction:** `retro correction --subject 'the candidate list' --claimed 'about 1,240 records'
  --actual '1,204 records' --verified-by 'almanac-ingest count, at the pin'`. `--verified-by` is
  required — an unverified correction is a competing assertion, not a finding.
- **Incident / deferral / rework:** run the type with `--help` for its required fields, for
  example `retro incident --help`.
- **The actor-identity variable must already be set** (§2.1) so the by-actor breakdown resolves to
  a real role name instead of an opaque worktree path once the run ends.
- Full vocabulary and field contract: the versioned event schema installed beside the tool
  (`scripts/retro-schema.json`). The tool builds its own CLI from that schema, so it cannot drift from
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

**The dispatch script of this construct.** It is plain JavaScript for the harness tool, which
offers `parallel()` and `agent()`, and gives the script its input as `args`. The lead runs one
script per wave:

| Wave | Cycles | Starts when |
|---|---|---|
| 1 | c1.1, c1.2, c1.3 — a chain | launch |
| 2 | c2.1, c2.2, c2.3 — a chain; and c3.1 beside it | the operator has reviewed the Field Guide |
| 3 | c3.2 | wave 2 is `complete` |
| 4 | c4.1 | wave 3 is `complete` |

A cycle that returns `partial` or `blocked-escalated` stops its chain. The lead records the
corrected scope and dispatches again (§2.2): the second run gets the next letter, such as `c1.1b`.
Wave 2 is shown. Each other wave has one chain and nothing beside it, so its agents run one
after the other in the shared checkout: the same `chain()`, without `parallel()` and without
`isolation`. The second run of a stopped chain is such a wave.

```javascript
export const meta = {
  name: 'construct-dispatch',
  description: 'Wave 2: the Companion chain, and the Field Guide reach cycle beside it',
  phases: [
    { title: 'Epic 2 — Companion' },
    { title: 'Epic 3 — Reach' },
  ],
}

const STANDARD = 'mid-2026-09'   // build and integration
const TOP = 'top-2026-09'        // adversarial verification only

// The lead builds one prompt per cycle before it starts the script (rule 5, and §2.6).
const cyclePrompt = id => args.prompts[id]

// The typed result of a cycle. The lead gates on `status`, never on the agent's prose.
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

// A chain: each cycle waits for the one before it. Any status but `complete` stops the chain.
async function chain(cycles, phaseTitle) {
  const results = []
  for (const cycle of cycles) {
    const result = await agent(cyclePrompt(cycle.id), {
      model: cycle.model, phase: phaseTitle, isolation: 'worktree', schema: CYCLE_RESULT,
    })
    results.push(result)
    if (!result || result.status !== 'complete') break
  }
  return results
}

// The two write sets are disjoint (§3), and every agent has its own worktree.
const [companion, fieldGuideReach] = await parallel([
  () => chain([
    { id: 'c2.1', model: STANDARD },
    { id: 'c2.2', model: TOP },
    { id: 'c2.3', model: STANDARD },
  ], 'Epic 2 — Companion'),
  () => agent(cyclePrompt('c3.1'), {
    model: STANDARD, phase: 'Epic 3 — Reach', isolation: 'worktree', schema: CYCLE_RESULT,
  }),
])
return { companion, fieldGuideReach }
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

### 2.6 The dispatch prefix (in every prompt)

Every prompt starts with these lines. They are the special instructions of this construct.

- You are one cycle of this construct. Your role name is in `RETRO_ACTOR`. Log a retro event when
  it happens, with `python3 scripts/retro.py`.
- The branch is `series/9`. Run the base check of §6 step 1 first.
- Test lanes: the four lines of §2.1.
- You get one turn. Wait for slow work inside the turn. Commit and push before the turn ends
  (§2.5).
- A figure from the oracle corpus names the pin: `ORACLE_SHA` in `scripts/oracle-pin.env`. Never
  write the oracle's local path into a file.
- The expected values of a golden fixture come from the oracle run (`scripts/oracle-run.sh`), and
  from nothing else.
- You do not write under `apps/desktop/src/` (decision 5).
- A question for the operator goes on your card, with three options at most and your pick. Add
  the tag `needs-operator`, and check that the tag is shared with the operator's account. If you
  cannot go on without the answer, return `blocked-escalated`.
- If the tracker cannot be reached, write "card update pending" in the receipt, and say so in your
  result.

Below the prefix, the prompt carries §6 of this file, the cycle's criterion from
`epic-breakdown.md`, the text and the comments of the cycle's card, and every card update that an
earlier receipt left pending.

## 3. Per-epic parallel/sequential map

One row per epic or cycle, filled after the path verification of §4. A `parallel: yes` row is
only valid if its cycles touch genuinely disjoint files (verified, not assumed).

| Epic | Criteria | Parallel? | File-touch set (verified) | Gated on |
|---|---|---|---|---|
| 1 — Field Guide (c1.1, c1.2, c1.3) | 1–3 | no | `src/ingest/`, `data/corpus/field-guide/`, `tests/golden/field-guide/` | none |
| 2 — Companion (c2.1, c2.2, c2.3) | 4–6 | no | `src/ingest/`, `data/corpus/companion/`, `tests/golden/companion/` | Epic 1, and the operator's review of the Field Guide |
| 3 — Reach, cycle c3.1 | 7 | yes | `src/engine/explain/`, and the `render.json` files of `tests/golden/field-guide/` | c1.3 |
| 3 — Reach, cycle c3.2 | 8 | no | `src/engine/explain/`, and the `render.json` files of `tests/golden/companion/` | c2.3 and c3.1 |
| 4 — Closure epilogue (c4.1) | 9 | no | this folder, `docs/retro/`, `docs/architecture/` | c3.2 |

Cycle c3.1 is the one `parallel: yes` row. It runs beside Epic 2. Epic 2 writes `src/ingest/`,
`data/corpus/companion/` and `tests/golden/companion/`, and c3.1 writes none of those.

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

The run of 2026-10-21, at `e4a7c10`:

```bash
missing=0
for p in src/ingest/extract.rs src/ingest/license.rs src/ingest/index.rs src/engine/explain/mod.rs \
    data/corpus/core-rules scripts/oracle-pin.env scripts/fetch-oracle.sh scripts/oracle-run.sh \
    scripts/run_tests.sh scripts/verify.sh scripts/retro.py docs/governance/reserved-fields.md \
    apps/desktop/tests/sheet-parity.test.ts docs/architecture; do
  test -e "$p" || { echo "MISSING $p"; missing=$((missing + 1)); }
done
echo "missing: $missing of 14"
```

```text
missing: 0 of 14
```

All 14 paths exist. One path was wrong in the first draft: the scope interview named
`src/import/`, and the repo has `src/ingest/`. It was corrected in this file and in
`technical-design.md` before launch.

The cycles make these paths. They do not exist at launch: `data/corpus/field-guide/`,
`data/corpus/companion/`, `tests/golden/field-guide/`, `tests/golden/companion/`,
`src/engine/explain/field_guide.rs` and `src/engine/explain/companion.rs`.

## 5. Concurrent-write protocol

Every cycle that commits and pushes to the shared construct branch must use this exact retry
protocol — do not invent a per-construct variant:

```bash
git fetch origin series/9 && git rebase origin/series/9 && git push origin HEAD:series/9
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
   test -d docs/stc/stc-01-two-book-ingest/artifacts && test -d data/corpus/core-rules \
     || { echo 'WRONG BASE — reset before continuing'; exit 1; }
   ```
   On failure, reset hard to the pinned construct-branch commit and re-verify. If the construct has
   accumulated spent throwaway branches, delete them once merged — the actual fix is removing the
   branches that could be wrongly selected as a base, not a better-worded warning.
2. Run the dual-audit gate (`docs/governance/shipping-code-doctrine.md`). Here it checks what
   earlier cycles left on the branch. Step 4 runs the same block again on this cycle's work.
   ```bash
   BASE_BRANCH=$(git merge-base HEAD origin/develop) \
     || { echo 'NO MERGE BASE — fetch the trunk first'; exit 1; }

   # The audit reads the index. Stage first, so that new and uncommitted files are checked.
   git add -A -- src/ apps/

   # Added lines only: every commit on this branch since the merge base, plus what is staged.
   added_lines() {
     git diff --cached --unified=0 "$BASE_BRANCH" -- src/ apps/ \
         ':!**/tests/**' ':!**/*.test.*' \
       | grep '^+' | grep -v '^+++ '
   }
   echo "audited added lines: $(added_lines | wc -l)"

   # Identifier audit — construct IDs, the IDs of the releases from before the chassis, and
   # card IDs. The match ignores case. There is deliberately no trailing \b: \b never matches
   # between `_` and a following word character.
   added_lines | grep -niE '\b(stc[-_]?[0-9]+|rel[-_]?[0-9]+|alm-[0-9]+)' \
     || echo 'OK_NO_CONSTRUCT_TAGS'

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

   **The extra audits of this project** (overlay, section 7). A cycle that writes or changes a
   record runs the first two after its last write. A verify cycle runs all five.
   ```bash
   BOOK=data/corpus/field-guide        # or data/corpus/companion
   RESERVED='person_name|place_name|organisation_name|art_url|cover_image|narrative_text'

   # 1. License audit. `OK_LICENSE` means pass. A book with no records fails.
   records=0; defects=0
   for f in "$BOOK"/*/*.json; do
     records=$((records + 1))
     grep -qE '"license": *"(open|reserved|reserved-redacted)"' "$f" \
       || { echo "NO LICENSE VALUE: $f"; defects=$((defects + 1)); }
     if grep -qE "\"($RESERVED)\": *\"" "$f" && grep -qE '"license": *"open"' "$f"; then
       echo "LICENSE DEFECT: $f"; defects=$((defects + 1))
     fi
   done
   [ -f "$BOOK/LICENSE.json" ] || { echo "NO LICENSE.json: $BOOK"; defects=$((defects + 1)); }
   echo "audited records: $records"
   [ "$defects" -eq 0 ] && echo 'OK_LICENSE'

   # 2. Sum check. It fails on a mismatch, and on an empty book.
   total=$(find "$BOOK" -mindepth 2 -name '*.json' | wc -l)
   parts=0
   for kind in options tables items; do
     parts=$((parts + $(find "$BOOK/$kind" -name '*.json' 2>/dev/null | wc -l)))
   done
   if [ "$total" -gt 0 ] && [ "$total" -eq "$parts" ]; then echo "OK_SUM $parts of $total"
   else echo "SUM MISMATCH: $parts of $total"; false; fi

   # 3. Per-kind compare: each pile in the repo, then the oracle's piles at the pin.
   for kind in options tables items; do
     printf '%s %s\n' "$kind" "$(find "$BOOK/$kind" -name '*.json' | wc -l)"
   done
   cargo run -q -p almanac-ingest -- count --book "$(basename "$BOOK")" --source oracle

   # 4. Redaction check: a redacted record that does not hold the marker. `0` means pass.
   grep -rlE '"license": *"reserved-redacted"' "$BOOK"/*/ | xargs -r grep -LF '"[redacted]"' | wc -l

   # 5. Corpus identifier grep. The dual-audit gate does not read data/, and the corpus ships.
   grep -rniE '\b(stc[-_]?[0-9]+|rel[-_]?[0-9]+|alm-[0-9]+)' "$BOOK" || echo 'OK_NO_CONSTRUCT_TAGS'
   ```
5. Write the cycle receipt into the epic's folder under `artifacts/`, named with the cycle ID:
   for example `artifacts/epic_1/c1.1_cycle_receipt.md` (schema in §7).
6. Commit the work, write that commit's SHA into the receipt, commit the receipt, then push via
   §5's retry protocol. A rebase in §5 gives the work commit a new SHA. After the push, check
   that the SHA in the receipt is on the construct branch:
   `git merge-base --is-ancestor "$WORK_SHA" origin/series/9 && echo SHA_ON_BRANCH`. If it is
   not, write the new SHA into the receipt, then commit and push that correction.
7. Update the shared progress doc in place via §5's protocol: the cycle log, and this cycle's
   row in the status matrix.
8. Move this cycle's work card to `Done`, with a comment that names the commit SHA and the
   receipt path, from inside this dispatched agent (per §2.2's corollary). If the tracker cannot
   be reached from where the cycle runs, do not fail the cycle: record "card update pending" in
   the receipt. The receipt in the repo is the durable record. The lead puts a pending card
   update into the prompt of the next cycle that it dispatches (§2.6).
9. Report: criterion, files touched, commit SHA(s), dual-audit results, red→green evidence, receipt
   path, card ID, discoveries, next-cycle plan.

## 7. Per-cycle receipt schema

```markdown
# Cycle <cycle-id> — <epic-name> / Criterion <n>

- **Card ID:** <the work card of the cycle>
- **Commit SHA:** <sha>
- **Files touched:** <list>
- **Identifier audit result:** OK_NO_CONSTRUCT_TAGS / <violation list>
- **No-stub audit result:** OK_NO_TOKENS / <violation list>
- **Dual-audit population:** <the `audited added lines` count the gate printed>
- **License audit result:** OK_LICENSE with the audited record count / <defect list> / "not run: no record written or changed"
- **Oracle pin:** <ORACLE_SHA, when a figure came from the oracle corpus>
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

Two rows are this project's own (overlay, sections 7 and 8): the license audit result and the
oracle pin.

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

**Needing more cycles is `partial`, never `blocked-escalated`** (`docs/governance/blocker-doctrine.md`).
A `partial` whose sub-causes do not sum to its stated total is a `complete` claim in disguise and
fails the same way.

## 8. Self-heal posture

The lists of this construct are in `risks-and-open-questions.md`. The chassis lists follow.

- **Self-healable (resolve inline, carry on):** dirty tree, single-token audit violation,
  unrelated test-setup breakage, build-counter out of sync, `## DISCOVERED` duplicates.
- **Non-self-healable (return `blocked-escalated` and write `## Open blockers`):** working tree diverged from the
  construct branch needing manual rebase; two live cycles on conflicting files; a launch-gate
  dependency not actually merged; `## DISCOVERED` queue > 10 entries; red → green not preserved in
  the cycle receipt; a cycle finds `success: true` from a fake operation, an inline mock in a
  shipping module, or a "Would …" string in shipping code.

**A `## Open blockers` entry is a request for an operator ruling — not a disposition, and never a
closure path** (`docs/governance/blocker-doctrine.md`). Filing one **pauses the construct**: no later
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
(`docs/governance/deferral-doctrine.md`) by one test: **was this scope in the definition of done at
launch?** If yes, it is a blocker.

**Disk usage — check proactively, not reactively.** After every wave of `parallel: yes` cycles
completes (not just when something breaks), check available disk space and the live worktree list;
if usage is climbing toward the disk's ceiling, prune merged worktrees and their build-cache
directories immediately — don't wait for a build to fail with an out-of-space error first. Never
remove a worktree that's still locked (an agent is actively using it); confirm via the worktree
list's lock annotation and via the working-tree status/ahead-behind check showing no unmerged,
uncommitted work before removing anything.

## 9. Placeholder-resolution checklist (final gate before "launch-ready")

Grep the whole construct directory for angle-bracket placeholders before launch:

```bash
grep -rnE '<[A-Za-z#.][^<>]*>' --include='*.md' docs/stc/stc-01-two-book-ingest/ \
  | sed -E 's/<https?:[^>]*>//g' \
  | grep -E '<[A-Za-z#.][^<>]*>' || echo 'OK_NO_PLACEHOLDERS'
```

The `sed` step removes autolinks (`<https://…>`), so that a line with both a link and a
placeholder is still reported. Every match must be resolved to a real value, or explicitly
justified as intentionally deferred (e.g., "filled in by Epic 8's cycle, not at authoring time").

Two kinds of match are expected and need no action: the receipt schema in §7, which every cycle
fills in, and real HTML tags. Everything else must hold a real value before launch.
That includes the branch in §5, and the trunk, the scoped paths and the base-check directories
in §6: a dispatched agent that receives a placeholder has to guess.

At launch the gate printed the lines of the receipt schema in §7, one line of its own command
above (the `sed` expression), and nothing else. The schema lines are filled by every cycle.

Two more gates run at launch and before the closure merge request. Both passed at launch.

```bash
# Local paths (chassis recipe 3). The brackets stop each command from matching its own line.
grep -rnE '/[h]ome/|/[U]sers/|~[/]' docs/stc/stc-01-two-book-ingest/ || echo 'OK_NO_LOCAL_PATHS'

# Stale paths (overlay, section 9): the two places where a unit could live before the chassis.
grep -rnE 'docs/[r]elease/|staging/[r]equirements/' docs/stc/stc-01-two-book-ingest/ \
  || echo 'OK_NO_STALE_PATHS'
```

## 10. Epic wrap-up (fires after every epic)

Lightweight, and distinct from §11's construct-final closure — this runs at the end of **every**
epic, not just the last one:

1. **Retro summary for the epic's work window.** `retro summary --since "$EPIC_START" --json`,
   where `EPIC_START` is the date of the epic's first cycle in `progress.md`. Read it — don't just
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
   every other work card is in the tracker's state `Done`. **Never write "complete *or* filed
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
   retro summary --since 2026-10-19 --json
   ```
   Read the output and write `docs/retro/stc-01-two-book-ingest-retrospective.md`: the raw event tally,
   what the data says before interpretation, what worked, what didn't, and named changes for the
   next construct. While the tracker is under evaluation, the overlay (section 4) requires one more
   section: how the card process worked, and where it did not. **Then cite it** from this construct's own `references/README.md` — a retrospective
   that exists but is never linked from the package it is about gets lost, and the gap has to be
   fixed by hand later.
3. **Full worktree/branch sweep** for the whole construct (not just this epic's, per §10): enumerate
   every worktree and local branch tied to this construct, report count found vs. removed, and leave
   anything that does not belong to this construct untouched (out-of-scope cleanup is explicitly not
   this epic's job).
4. **Architecture-docs refresh** — step 2 of the pipeline in the construct's `handover.md §6`
   (authored from `handover-template.md`).
5. **Release notes, version bump, closed status.** Write `release-notes.md`, read the version again
   (this epic sets no version value: `handover.md §5`), and set `status: closed` in the construct's `handover.md`,
   so that the next session can see from the folder that the construct is closed. Commit all three
   to the construct branch **before** the merge request is opened, so that they ride in it.
6. **Merge request, conflict resolution, merge** — steps 4 to 6 of the same pipeline. That file
   covers the artifact-level closure steps; this file covers the per-cycle procedure they run
   inside.

**Closure is short** (overlay, section 6). The closure cycle runs no local release check: CI runs
the suites on the merge request. A closure that changes documents only cites the last green run of
`scripts/verify.sh` on the same code state as its evidence. At every closure scan, the cycle also
checks the revisit condition of each planned deferral (decisions 7 and 10), and writes the result
into its receipt.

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
  `docs/governance/blocker-doctrine.md`, applied in §8 and §11 step 1.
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

## 13. Amendment — criteria 4 and 5 (decision 10)

The lead added this section on 2026-10-28. Cycle c2.1 had landed against the launch wording.

- **The ruling.** The operator, on card `ALM-144`, on 2026-10-28: "Leave them out. I will write to
  the publisher. If they say yes, the records go on a later list." The 17 records of appendix C
  of the Companion are excluded (`decisions.md`, decision 10).
- **The state, measured at `a8d40f3`, at oracle pin `5e1b9c7`.** 588 of 643 records are emitted. 38
  of 643 are references. 17 of 643 are `pending` in the book index: they are the records of
  appendix C. 588 + 38 + 17 = 643.
- **What blocks the new criterion.** Nothing outside this construct. The book index has no
  `excluded` state yet: `src/ingest/index.rs` knows `emitted`, `reference` and `pending`. That is
  this construct's own work.
- **What the next cycle does.** It is c2.1b, on the same card. It first checks that the ruling is
  on the card. If the ruling is not there, it returns `blocked-escalated`. Then it adds the
  `excluded` state with a reason word, moves the 17 entries from `pending` to `excluded`, checks
  that no file exists for an excluded ID, and runs the license audit and the sum check again.
- **What does not run again.** The 588 emitted records and the 38 references. Cycle c2.1 was right
  against the launch wording, and its receipt is not rewritten.
- **The new criterion text.** `scope-draft.md` §3 and `epic-breakdown.md`, criteria 4 and 5.
- **The amended eligibility check.** Criterion 4 is `complete` only when the book index has no
  `pending` entry and exactly 17 `excluded` entries, and no file exists for an excluded ID:

  ```bash
  grep -c '"state": "pending"' data/corpus/companion/index.json     # must print 0
  grep -c '"state": "excluded"' data/corpus/companion/index.json    # must print 17
  ```

  A cycle may not add an 18th `excluded` entry. A new exclusion needs a new operator ruling.

## Cross-references

- `docs/governance/blocker-doctrine.md` — a blocker on the definition of done is cleared or
  escalated, never deferred; `## Open blockers` is a request for a ruling, not a closure path.
  Enforced by §8 and §11 step 1.
- `docs/governance/deferral-doctrine.md` — the sibling rule for a *planned capability deferral*
  (condition, checker, accepted cost). The test is whether the scope was in the definition of
  done at launch.
- `docs/governance/shipping-code-doctrine.md` — the two rules that §6's dual-audit gate enforces
  inline, and `docs/governance/stubs-registry.md`, the written exceptions list for an
  operator-granted stub.
- `handover.md` — the handover document of this construct. Both files must agree on the dispatch
  mechanism — if one changes, check the other.
- `AGENTS.md`, `scripts/retro.py`, `scripts/retro-schema.json` — the event-logging discipline that
  §2.3 points at. Emission happens throughout every cycle; §10 and §11 are where the log is read.
- The chassis skill `stc-construct-authoring` and the overlay `stc-almanac-overlay`, in the
  agent's skills folder — for a session that authors or audits a construct.
