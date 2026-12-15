---
name: stc-almanac-overlay
description: Almanac binding for the STC chassis. Load after `stc-construct-authoring`. Names Almanac's construct folder, its `series/<n>` branch model and merge gates, its card tracker values, the scripted dispatch, the test lanes, the reach gate, the license audit for ingested content, the precedence rules between constructs, the version scheme and the pinned oracle. Use when authoring, running or auditing any Almanac construct (STC), or when the operator names the next construct number.
---

<!--
  SAMPLE — a filled overlay skill. It is not a live skill: it sits in the samples/ folder of the
  STC repo, and no agent loads it.

  This is the overlay of a real project: the project that the chassis was first built for. The
  project's name, addresses, people and subject matter are replaced, and "Almanac" is not its
  name. The rules are the real rules. Each one is here because something went wrong without it.

  Read it beside skills/stc-construct-authoring/templates/overlay-skill-template.md. The section
  numbers match. The simulated construct in ../stc-01-two-book-ingest/ ran under this overlay.

  Three lines are marked "from the retrospective of stc-01". They are part of the simulation, and
  they are not rules of the real project. They show how a retrospective changes an overlay.

  Do not copy a rule from here into your own overlay by habit. The license audit, the reach gate,
  the precedence rules and the oracle exist because this project has those surfaces. A project
  without them writes "None" under the heading.
-->

# STC Almanac Overlay

Load `stc-construct-authoring` first, then this skill. The chassis says what every construct has.
This overlay says what is specific to Almanac. Do not read the overlay alone: its examples would
then reshape rules that belong to the chassis.

A rule marked *(operator ruling)* was decided by the operator. An agent does not change it. It
asks.

## 0. Project at a glance

Almanac is a desktop application for a published rule system. It ingests the system's source
books, which are released under an open content license, and its rules engine computes the values
that the user reads on screen and on printed sheets. A second, independent program — the
**oracle** — holds the same source data and computes the same values. It is the source corpus for
ingest and the reference for parity tests.

Stack: a Rust core (ingest and rules engine) and a TypeScript front end in a desktop shell. The
project's standing rules are in `docs/governance/`.

## 1. Why this project has an overlay

- It has many closed constructs. Later constructs ingest content that overlaps theirs, so
  precedence must be a fixed rule and not each reader's judgment.
- It ingests third-party content under a license that reserves part of that content. Every ingest
  needs a license gate.
- Its branch gates, its test machines and its version scheme cannot be guessed from the repo.
- Its operator has made rulings that outlive any one construct. They need one place.

## 2. Paths

- **Construct root:** `docs/stc` — constructs live at `docs/stc/stc-<##>-<description>/`.
- **Construct ID prefix:** `stc`.
- **Retro event log:** `docs/retro/events`. **Retrospectives:** `docs/retro`.
- **Retro tool:** `scripts/retro.py`, with `scripts/retro-schema.json` beside it.
- **Decision records outside constructs (ADRs):** None. Section 11 says where a ruling that
  outlives a construct is kept.
- **Agent-conduct file:** `AGENTS.md`.

**The path is fixed.** A construct lives in the repo, on its working branch, from its first file
to its closure. There is no staging copy outside the repo, and no long custom folder name: the
operator types these paths.

**Check before you author:**

```bash
ls docs/stc/ | grep -E '^stc-[0-9]+-'
```

If a folder for this number exists, read its `handover.md` first. Do not author a second construct
beside it.

## 3. Branches and merging

- **Trunk:** `develop`. It is the branch that a construct merges into.
- **Construct branch:** `series/<n>`, cut from `develop`. One per active construct.
- **Closure merge request** *(operator ruling)*: `series/<n>` → `develop`, opened by the lead.
  Merged by the lead once the checks are green. Never commit directly on `develop`.
- **Operator-only gates:** `develop` → `test`, and `test` → `main`. The lead never opens or merges
  those requests. There is no hands-on gate card before `develop`: the operator reviews the tester
  release.
- **After the merge:** the push pipeline on `develop` builds the tester release for Linux, macOS
  and Windows. The lead watches it until it is green. A red pipeline is a blocker.

## 4. Intake and card tracker

- **Intake list:** tagged intake cards in the tracker. A construct whose intake began in
  `intake.md` keeps it there, on `develop` until its package is built. A change to it reaches
  `develop` through a merge request that holds documents only (section 3). One place per
  construct, never both.
- **Card tracker (optional)** *(operator ruling; under evaluation)*: YouTrack, at
  `https://youtrack.almanac.example`. One board per construct. Never share a board between
  constructs.
- **Project key:** `ALM`. **Intake card type:** `Feature`. **Intake tag:** `<construct-id>-intake`.
  **Board name:** `Almanac <construct-id>`.
- **Work card:** type `Task`, a subtask of the construct's `Epic` card, linked `relates to` every
  intake card that it serves. Work cards and intake cards are not one-to-one.
- **States:** `Open` → `In Progress` → `Done`. **Operator-only state:** `Verified`. This project
  has no `Fixed` state.
- **Intake cards:** the operator files them and refines them in comments. The operator moves a
  card to another construct by changing its tag, so read the tag when you build the package,
  never an earlier list. An intake card goes to `Done` as soon as its work cards exist, with a
  comment that names them.
- **Tag for "a ruling is needed":** `needs-operator`. Put the question in a comment: three options
  at most, plus your pick. Continue with other cards.
- **Sharing:** share every new tag with the operator's account (read and tag). The operator cannot
  see a tag that is not shared. *(from the retrospective of `stc-01`)* That sentence alone did
  not hold: a question waited 21 hours behind a tag that was not shared. The launch check of
  every construct now reads the sharing of `needs-operator`, and fails when the operator's
  account is not in it.
- **Pending card updates** *(from the retrospective of `stc-01`)*: when a receipt says "card
  update pending", the lead puts that update into the prompt of the next cycle that it
  dispatches. The closure scan lists every receipt that says it.
- **Credentials:** secret-store entry `almanac/tracker`, field `token`, read at run time.
- **While the tracker is under evaluation:** log every tracker step that works, fails or needs a
  workaround as a retro `note` with the tag `tracker`. The retrospective of every construct has a
  required section: how the card process worked, and where it did not.

## 5. Dispatch

- **Mechanism:** a scripted dispatch tool in the harness. The lead does not pick cycles by hand.
  The script reads the parallel/serial map at the top of `epic-breakdown.md`.
- **Where the dispatch definition lives:** the construct's `workflow-instruction.md`. It also holds
  the per-cycle procedure. The dual-audit gate runs in every cycle.
- **Model tiers:** standard (build, integration) = the mid-tier model; top (adversarial
  verification only) = the top-tier model; lightest (housekeeping) = the lightest model. The exact
  model IDs are written in each construct's `workflow-instruction.md`: they change faster than this
  overlay does.

## 6. Build and test

- **Widest verification:** `scripts/verify.sh` — hours, not minutes. Its first stage,
  `preflight-oracle`, fails when the oracle checkout is missing or off its pin (section 12).
- **Targeted tests:** `scripts/run_tests.sh <module>`. This script is **the door**: every agent
  runs tests through it, and the dispatch prefix says so. If the script is missing on the
  construct's branch, the construct carries the card that builds it.
- **Test machines, in order of preference** *(operator ruling)*:
  1. Two test guests, `test-a` and `test-b` (`ssh test-a`, `ssh test-b` from the lead's machine).
     They hold the gold image: the toolchain, the desktop-shell libraries and the screen-test
     tools. Check a guest before you cite a figure about it:
     `ssh test-a 'nproc; free -g; rustc --version; node --version'`.
  2. The lead's own machine, within its limit of three build slots.

  The guests are the fast lanes. They are not the only lanes. When a guest is busy or down, use
  the local lane. A run never waits for a guest.
- **Name the lanes in every construct.** `workflow-instruction.md` (the dispatch prefix and the
  environment section) and `technical-requirements.md` (the prerequisites) name the test lanes.
  Do not wait for the operator to ask.
- **One holder per guest.** The run script has one slot for each guest, beside the three local
  build slots. Nothing else arbitrates between agents.
- **Guest rules:** a guest is disposable. Copy the results back and keep nothing there. A guest
  has no access to the internal network and holds no credentials. A change of guest size goes
  through the operator.
- **Guest reset:** by webhook only. The procedure is in the test-host runbook, and the address and
  the token are in the secret store. The webhook answers `204` in every case. A task ID in the
  response headers means that the reset started. No task ID means that it was ignored: report
  that, and do not retry in a loop. After a reset, drop the guest's old host key. Never reset a
  guest while the host is being deployed. Never print the token, the address or the task object.
- **Long-run rule** *(operator ruling)*: **a long run goes once per code state.** The full suite,
  the slow tier and the release check do not run again for a docs commit, a re-pinned number, a
  raised baseline floor or a docs-only merge. They do not run as a second copy of a run that is
  already green on the same code. Before a long run, the agent writes what changed since the last
  green run (`git diff --name-only <green head> HEAD`) and why a smaller run cannot prove it. A
  closure step that asks for a release check right after a green full run of the same code cites
  that full run as its evidence.
- **What CI already runs on a merge request** (do not run it again locally at closure): the
  workspace tests, the desktop tests, the slow tier, the type check and the front-end tests.
  **Closure is short** *(operator ruling)*: no local release check before the merge request into
  `develop`. A closure step that takes more than 30 minutes needs a named reason in
  `decisions.md`.

## 7. Dual-audit bindings

- **Scoped paths:** `src/ apps/`. **Excluded test paths:** `':!**/tests/**' ':!**/*.test.*'`.
  The base is the merge base with `origin/develop`.
- **Identifier pattern:** `\b(stc[-_]?[0-9]+|rel[-_]?[0-9]+|alm-[0-9]+)` — the construct prefix,
  the prefix of the units from before the chassis (section 9), and the tracker's card IDs.
- **Stub tokens** (matched without regard to case):
  `stub|mock|placeholder|not yet implemented|todo|fixme|hack`. No project-specific markers.
- **Extra audits this project adds:** the **license audit**, in every cycle that writes or changes
  ingested records. A record is one pretty-printed JSON file. Section 13 has the rules.

  ```bash
  RESERVED='person_name|place_name|organisation_name|art_url|cover_image|narrative_text'
  BOOK=data/corpus/<book>
  records=0; defects=0
  for f in "$BOOK"/*/*.json; do
    records=$((records + 1))
    # Every record carries exactly one license value.
    grep -qE '"license": *"(open|reserved|reserved-redacted)"' "$f" \
      || { echo "NO LICENSE VALUE: $f"; defects=$((defects + 1)); }
    # A reserved field with a value, in a record that says "open", is a license defect.
    if grep -qE "\"($RESERVED)\": *\"" "$f" && grep -qE '"license": *"open"' "$f"; then
      echo "LICENSE DEFECT: $f"; defects=$((defects + 1))
    fi
  done
  [ -f "$BOOK/LICENSE.json" ] || { echo "NO LICENSE.json: $BOOK"; defects=$((defects + 1)); }
  echo "audited records: $records"
  [ "$defects" -eq 0 ] && echo 'OK_LICENSE'
  ```

  `OK_LICENSE` means pass. A book with no records fails. The reserved-field list in the command
  is the default list. The list of record is `docs/governance/reserved-fields.md`.
- **Per-kind compare** *(from the retrospective of `stc-01`)*: every cycle that emits records
  compares each pile (one folder for each kind) with the oracle's pile at the pin. A sum check
  alone passes when one record is in the wrong folder.
- **Stub-exceptions list:** `docs/governance/stubs-registry.md`.

## 8. Definition-of-done rules specific to this project

**The reach gate.** A computed value is not done until it changes on the screen that the user
reads. A value that is correct in the engine and absent from that screen is `partial`.

- **The engine computes. The front end renders.** The front end never produces a number that the
  engine already knows. If both sides compute, they will disagree one day, and the user gets a
  wrong number on a printed sheet.
- A screen that works a number out again, when it could render the engine's own explanation row,
  is a second source of truth. Record it as a defect candidate.
- **Where the source publishes a table, ship the table, not a formula.** A formula that fits the
  rows that were tested can be wrong for the rows that nobody tested. Formulas are for rules that
  are procedural in the source.
- **Engine limits:** no real-time engine. A data-driven rules engine only where nothing simpler
  does the job. No random value at run time for an effect whose value can be worked out ahead of
  time: pre-compute it.

**License.** Every ingested record carries exactly one license value (section 13). A record
without one is not done.

**Figures from the oracle.** Every figure in a receipt that came from the oracle corpus names the
pin (`ORACLE_SHA`, section 12), beside its command and its denominator.

## 9. Closed constructs and precedence

- **A construct is closed when:** its `series/<n>` branch merges to `develop`.
- **Work that touches a closed construct's surface goes to:** the next open construct — see
  `stc-lifecycle-routing`.
- **When two constructs define the same record, the earlier publication wins** *(operator
  ruling)*. When a record in a later construct has the same record ID as a record that an earlier
  construct already published, the published record is the source of truth. The later construct
  refers to the canonical ID. It does not redefine the record. At every publish:
  1. Walk the construct's records against the records already published. List every record ID
     that is in both.
  2. Apply the rule to each one.
  3. Write a "Cross-construct precedence" entry in the later construct's `decisions.md`. It names
     the earlier constructs and states the rule.
  4. A cycle that works on such a record reads the published record, not its own copy.
- **The one exception: the primary book owns the definition** *(operator ruling)*. When two
  constructs ship the same canonical entity from two source books, the definition lives in the
  construct that ingests the entity's *primary* book, whichever construct was published first.
  The primary book is the book where the entity is fully defined, not a reprint and not a
  variant.
  1. Name the primary book.
  2. The primary book's construct owns the canonical ID. Record the ownership in its
     `decisions.md`.
  3. The other construct refers to the ID. It does not redefine.
  4. The `forward-scope-register.md` of each construct names the other.

  *Symptom when this is missed:* two constructs define the same entity with slightly different
  values, and the engine gives two answers for one thing.
- **A reference to another construct** uses that construct's path under `docs/stc/`, written
  relative to the repo: `../stc-<##>-<description>/`. Before every merge:

  ```bash
  grep -rnE 'docs/[r]elease/|staging/[r]equirements/' docs/stc/stc-<##>-<description>/ \
    || echo 'OK_NO_STALE_PATHS'
  ```

  These are the two places where a construct could live before the chassis. A hit is a stale
  reference: replace it. Then run the chassis check for local paths
  (`references/authoring-recipes.md`, recipe 3).
- **History from before the chassis:** the closed units named `REL-<n>` keep their names, their
  folders and their vocabulary. Nobody renames them. New constructs use the chassis names only.
- **Two standing lines of work.** Work on one user's sheet (its values and its print layout) and
  shared work (the group manager, cloud persistence, content ingestion) are separate lines, each
  with its own constructs. A scope draft that holds both is split before the operator signs it.

## 10. Versioning

`<major>.<series>.<build>` *(operator ruling)*, for example `0.8.412`.

| Position | Rule | What moves it |
|---|---|---|
| `<major>` | `0` until the first publish to `main`. Then plus one for each publish to `main`. | The operator's `test` → `main` gate. |
| `<series>` | The base number of the `series/<n>` branch that the build came from: `series/8` gives `8`. It is not a counter. | The cut of the next series branch. |
| `<build>` | One counter across all branches. It never resets. | Every merge. |

- **One job per epic.** A construct that sets a new version value or changes the version's
  display format does that in its own epic. The closure epic changes no version value: the
  merge pipeline stamps `<build>`, and `<series>` moves when the next series branch is cut. One
  epic that "bumps the version at closure" has three possible meanings, and it
  will get one of them wrong.
- **A version ruling can be revised.** When the operator corrects an earlier ruling,
  `decisions.md` names the amendment, its date and the operator's stated reason. It does not say
  "updated".

## 11. Where operator rulings are recorded

- **A ruling for one construct:** that construct's `decisions.md`.
- **A ruling that outlives a construct** — a branch name, a board name, the version scheme, a
  license-tier decision, the retirement of a board — goes into the project's cross-session
  memory, in its durable layer. That memory has two layers: a short pointer layer with a size
  cap, and a durable content layer. The pointer layer alone is not enough, because it is trimmed.
  **When in doubt, record the ruling as durable.**
- **Open rulings stop authoring.** Before you fill a construct whose folder already exists, find
  every value that is still marked as pending, and send the operator one list
  (`references/authoring-recipes.md`, recipe 2). Check each book on the operator's list against
  the oracle corpus too: a list can name a book that is not there.
- **Chassis overrides:** none.

## 12. Pinned external inputs

- **The oracle.** Pinned by commit in `scripts/oracle-pin.env` (`ORACLE_SHA`). The checkout is
  found through `$ORACLE_CORPUS_ROOT` (its data) and `$ORACLE_REPO_DIR` (its root), and
  `scripts/fetch-oracle.sh` creates it. Never write the oracle's local path into a document or a
  script. `scripts/verify.sh` fails its `preflight-oracle` stage when the checkout is missing or
  off the pin.
- **The third-party publisher tier** *(operator ruling)*. The content of one named third-party
  publisher is in scope as open content. A construct that touches it runs a **cycle 0 trap
  report** before any ingest code: what the source holds, what is reserved, and what does not fit
  the record shape.

## 13. Project patterns

### License stripping for ingested content *(operator ruling)*

The source books are open content, except for the material that the license reserves. Both kinds
arrive in the same files.

- **One license value per record:** `"license": "open" | "reserved" | "reserved-redacted"`.
  - `open` — every field may be redistributed with the license notice.
  - `reserved` — at least one field is reserved, and `reserved_field` names it. The value stays
    only when the operator has authorised that. The default is to redact.
  - `reserved-redacted` — `reserved_field` and `reserved_marker: "redacted"` are set, and the
    value is the marker `"[redacted]"`.
- **One `LICENSE.json` per source book**, at `data/corpus/<book>/LICENSE.json`: the license
  version, the path of the notice, this book's reserved fields, its redaction policy and its
  redistribution posture. The posture is the operator's ruling for each book.
- **Reserved by default:** the proper names of people, places and organisations; artwork and
  cover images; narrative text and descriptive text. **Open:** mechanics, numeric tables,
  formulas, and statistics without their names. The list is per book, not global: a book may
  override it in its `LICENSE.json`. A reserved field that a cycle discovers is added to the list,
  which is one versioned file.
- **Redact to a marker. Do not omit the field.** The schema stays the same, and every consumer has
  one branch per field: "is this the marker? then show a generic label". Omission was considered
  and rejected: every consumer would need its own handling of a missing field. A book may declare
  another policy in its `LICENSE.json`: `none` for a book with nothing reserved, `omit-field` for
  a book that is mostly reserved.
- **`open` is never a default.** The schema change is additive: an old record is still valid, and
  it only lacks the license field. A record with a reserved value and `"license": "open"` is a
  license defect. The license audit (section 7) fails the cycle.
- **When content is already ingested, the cycle shape is 1 + N + 1.** One pre-flight cycle adds
  the schema, the `LICENSE.json` template and the audit. It changes no record. N cycles re-emit
  one book each. They touch disjoint folders, so they may run in parallel. One last cycle
  verifies all the books, and its report is the gate for any new ingest. Do the books that are
  already ingested first: a retro-fit after a large new ingest is a rebuild of everything.

### Per-book ingest: pre-build, verify, parity

This is the chassis recipe "tune, then go wide" (`references/authoring-recipes.md`, recipe 1),
bound to this project.

- Each book is three cycles. A heavy **pre-build** extracts the book from the oracle corpus,
  emits the records with their license data, writes `LICENSE.json` and runs the audits. A light
  **verify** reads the built records again, checks license and redaction coverage, cross-checks
  the counts and hands the operator a report. A **parity** cycle runs the oracle on a hand-written
  golden fixture and compares the results.
- The books run in series. The operator reviews a book between its pre-build and the next book's
  pre-build. Parallel fan-out is for low-stakes cycles on disjoint files, such as the retro-fit
  cycles above.

### One data store, one contract, parity fixtures

Use this when the engine and the front end have different authors. In this project the operator
builds the front end interactively, outside the construct.

- One canonical data store that both sides read. Neither side keeps its own copy of a table.
- One boundary contract, owned by the construct: the input shape that the engine accepts, and the
  cell-by-cell shape that the front end renders.
- A small set of golden input files. The engine's tests assert its output from them. The front
  end's tests assert its render from them. A change to the boundary breaks both until both agree.
- The construct does not specify the front end beyond the contract.

### A content type added mid-run

The operator adds a content type to a construct in flight, as an extension and not as a closure
criterion. The extension gets its own cycles and its own rows in
`acceptance-and-verification.md`, marked as non-blocking for the closure criterion. They run
after the primary criteria settle. If the operator calls the new type a closure criterion, it is
a normal amendment of `epic-breakdown.md`. If it raises the coverage of an existing criterion,
use `references/authoring-recipes.md`, recipe 5.

## 14. What this overlay does not import

None. This overlay was the first one written for the chassis, so there was no other project's
machinery to refuse.

The reverse matters more. Another project must not import this overlay's machinery by habit. The
license audit, the reach gate, the precedence rules, the publisher tier and the oracle are not
chassis rules.

## 15. Toolkit adoption status

| Stage (see `references/retro-toolkit-ADOPTION.md` in the chassis skill) | Status |
|---|---|
| 1 — the event log | installed: `scripts/retro.py` |
| 2 — the blocker and deferral doctrines | adopted; the project's own copies are in `docs/governance/` |
| 3 — receipts and gates | in use in every construct |
| 4 — the full construct chassis | in use |

## Cross-references

- `stc-construct-authoring` — the chassis. Always load it first.
- `stc-lifecycle-routing` — where work goes when it touches a closed construct.
- `AGENTS.md` — the project's conduct rules, including retro logging and the long-run rule.
- `docs/governance/` — the project's copies of the blocker and deferral doctrines, the
  reserved-field list and the stubs registry.
- The test-host runbook — guest access and guest reset.
- The project's own condensed skill, committed in its repo, for agents that run there without
  this overlay.

A real overlay also grows a `references/` folder: one recipe file for each situation that came up
more than once. The recipes that were not specific to this project became
`references/authoring-recipes.md` in the chassis.
