---
name: stc-<project>-overlay
description: <Project> binding for the STC chassis. Load after `stc-construct-authoring`. Names <project>'s construct folder, branch model, card tracker (if any), dispatch mechanism, test commands and audit patterns. Use when authoring, running or auditing any <project> construct (STC).
---

<!--
  Template for a project overlay skill.

  1. Copy this file to <your skills folder>/stc-<project>-overlay/SKILL.md.
  2. Replace every <...>. Where a section does not apply, write "None" — do not delete the
     heading, because a missing section reads as "nobody checked".
  3. Delete this comment.

  An overlay binds. It does not redefine. It may not change the chassis file set, the construct
  folder naming, the three statuses, the receipt rows, the blocker rule, or the closure gate.
  Where the overlay and the chassis disagree, the chassis wins, unless the operator has ruled
  otherwise and the ruling is written in section 11 with the chassis rule it overrides.

  Write an overlay only when the project needs one. The chassis skill says when ("Does this
  project need an overlay?").

  A filled sample is in the STC repo, at samples/stc-almanac-overlay/SKILL.md. Its section
  numbers match this template. It is not installed with the skill.
-->

# STC <Project> Overlay

Load `stc-construct-authoring` first, then this skill. The chassis says what every construct has.
This overlay says what is specific to <project>.

## 0. Project at a glance

<Two or three sentences: what the project is, its stack, and where its architecture docs and
glossary live.>

## 1. Why this project has an overlay

<One or two lines. Examples: "Six closed constructs, so new work needs a fixed routing rule." "The
test commands and the tracker cannot be guessed from the repo.">

## 2. Paths

- **Construct root:** `<docs/stc>` — constructs live at `<docs/stc>/stc-<##>-<description>/`.
- **Construct ID prefix:** `<stc>`. Keep the default unless the project already has a naming scheme.
  Choose once; never change it.
- **Retro event log:** `<docs/retro/events>`. **Retrospectives:** `<docs/retro>`.
- **Retro tool:** `<tools/retro.py>`.
- **Decision records outside constructs (ADRs):** `<docs/adr/NNNN-slug.md>`, or None.
- **Agent-conduct file:** `<AGENTS.md | CLAUDE.md | other>`.

## 3. Branches and merging

- **Trunk:** `<main>`.
- **Construct branch:** `<pattern, for example stc/<##>-<description>>`, cut from `<trunk>`. One per
  active construct.
- **Closure merge request:** opened by <the lead>. Merged by <the lead once checks are green | the
  operator>.
- **Operator-only gates:** <for example: "the operator promotes trunk to production; agents never
  open or merge that request">, or None.
- **After the merge:** <the pipeline that must go green. A red pipeline is a blocker.>

## 4. Intake and card tracker

- **Intake list:** <`intake.md` in the construct folder, and the branch it is kept on — or tagged
  intake cards in the tracker>.
- **Card tracker (optional):** <system and address>, or "None: status lives in `progress.md`".
  The lines below apply only when there is a tracker.
- **Project key:** `<KEY>`. **Intake card type:** `<type>`. **Intake tag:** `<construct-id>-intake`.
  **Board name:** `<Project> <construct-id>`.
- **States:** `<Open>` → `<In Progress>` → `<Done>`. **Operator-only state:** `<Verified>`, or
  None.
- **Tag for "a ruling is needed":** `<needs-operator>`.
- **Credentials:** <where the token comes from: a secret-store entry or an environment variable.
  Never the token itself.>

## 5. Dispatch

- **Mechanism:** <a scripted dispatch tool in the harness | sub-agent calls from the lead | a
  headless CLI loop | CI jobs>.
- **Where the dispatch definition lives:** `<path>`.
- **Model tiers:** standard (build, integration) = `<model>`; top (adversarial verification only)
  = `<model>`; lightest (housekeeping) = `<model>`.

## 6. Build and test

- **Widest verification:** `<command>` — usual duration <...>.
- **Targeted tests:** `<command for one module>`.
- **Test machines, in order of preference:** <machine, the command that reaches it, the rule when it
  is busy>, or "local only".
- **Long-run rule:** <for example: "the full suite runs once per code state; a docs-only commit
  does not run it again">, or None.
- **What CI already runs on a merge request** (do not run it again locally at closure): <...>.

## 7. Dual-audit bindings

- **Scoped paths:** `<src/ ...>`. **Excluded test paths:** `<...>`.
- **Identifier pattern:** `<the regex, with this project's construct prefix and the tracker's card-ID
  pattern>`.
- **Stub tokens** (matched without regard to case):
  `stub|mock|placeholder|not yet implemented|todo|fixme|hack`, plus <this codebase's own
  markers>.
- **Extra audits this project adds:** <name, command, the string that means "pass">, or None.
- **Stub-exceptions list:** `<path>`.

## 8. Definition-of-done rules specific to this project

<Rules that every construct's acceptance criteria inherit. Examples: "A value is not done until the
screen the user reads shows it." "Every new endpoint has a contract test.">, or "None beyond the
chassis".

## 9. Closed constructs and precedence

- **A construct is closed when:** <its branch merges to trunk>.
- **Work that touches a closed construct's surface goes to:** <the next open construct — see
  `stc-lifecycle-routing`>.
- **When two constructs define the same thing:** <which one wins. Example: "the record published
  first is the source of truth; the later construct refers to it and does not redefine it".>
- **History from before the chassis:** <closed units that keep their old names and paths>, or
  None.

## 10. Versioning

<The scheme and its source of truth>, or "No version scheme".

## 11. Where operator rulings are recorded

<Rulings that last longer than one construct (branch names, gates, license decisions, chassis
overrides) are written in: `<the ADR folder | the conduct file | the project's memory system>`.
Rulings for one construct go in that construct's `decisions.md`.>

## 12. Pinned external inputs

<Reference datasets, oracles, vendored corpora: pinned by commit or version in `<file>`, found
through `<variable>`. Never cited by a local path.>, or None.

## 13. Project patterns

<Named patterns that constructs reuse. Example: "Risky behaviour ships dark behind a flag that
defaults to off. The integration gate proves both modes. The operator turns it on per
environment.">, or None.

## 14. What this overlay does not import

<Machinery from other projects that does not apply here, named so that nobody adds it by habit.
Example: "No license audit — this project ingests no third-party content.">

## 15. Toolkit adoption status

| Stage (see `references/retro-toolkit-ADOPTION.md` in the chassis skill) | Status |
|---|---|
| 1 — the event log | <installed on YYYY-MM-DD, or "not yet"> |
| 2 — the blocker and deferral doctrines | <...> |
| 3 — receipts and gates | <...> |
| 4 — the full construct chassis | <...> |

## Cross-references

- `stc-construct-authoring` — the chassis. Always load it first.
- `stc-lifecycle-routing` — where work goes when it touches a closed construct.
- <the project's architecture doc, glossary, runbooks, dispatch definition>
