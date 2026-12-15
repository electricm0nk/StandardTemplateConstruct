---
name: stc-lifecycle-routing
description: Decide where a bug fix or follow-on work goes when it touches the surface of a closed construct (an STC). Closed constructs are not reopened — the work goes to a construct that is open now, not to the construct that owns the files. Use when a bug is found in code a closed construct shipped, when someone asks to add an epic or story to a closed construct, or when it is unclear which construct should receive new work. Load after `stc-construct-authoring`.
license: MIT
---

# STC Lifecycle Routing

## The rule

**A closed construct is not reopened.** A bug fix or follow-on work that touches old code goes to
**a construct that is open now** (lifecycle routing). It does not go to the construct that owns the file
or folder on disk (code-ownership routing).

Each construct is a bounded lifecycle: a set of requirements for one release. Closure means done. New
work gets new epics, even when it touches old surfaces. Adding stories under a closed construct's
epics is a violation of this rule.

## Why

The natural-looking answer to "there is a bug in `src/updater/`" is "construct 16 built that folder,
so add it to construct 16". That turns every closed construct into a permanent catalogue that is never
done.

One release can carry fixes for code that a dozen closed constructs shipped. Feeding each fix back
into its old construct means a dozen edits to a dozen closed folders. That is trivial for a machine
and unfriendly to the humans who have to keep track. Fixes from many old surfaces ship together,
as one piece of work, in the construct that is open.

## When is a construct closed?

A construct is closed when its branch merges to trunk, or at whatever event the project's overlay
names. The closure epilogue sets `status: closed` in the construct's `handover.md`.

If `handover.md` still says `planning` or `running` but the branch has merged, **treat the construct as
closed and apply the rule.** The merge history is the record. Tell the operator about the
mismatch. Do not quietly patch a closed construct's files to make them agree.

## How to apply

When you are handed a bug or follow-on work:

1. **Confirm the routing with the operator first, in one sentence.** *"Construct 16 closed when its
   branch merged. By lifecycle routing this bug goes to construct 21, which is open — not back into
   construct 16. Confirm?"* One question, then wait. Do not send a five-step plan in one paragraph.
2. **List the open constructs.** Look in the construct root and read each construct's `status`. A folder
   that holds only an `intake.md` is a construct in intake. It is open too.
3. **Pick the natural receiving construct.** Among the open ones, which owns the surface this work
   extends? If none fits, the operator may need to open a new construct. That is the operator's
   decision.
4. **Do not touch the closed construct.** Its acceptance criteria stay valid as a record. Nothing new
   is added under them. Do not cite the closed construct's stories in the receiving construct's titles
   either: name the new epic in the receiving construct's own terms ("Update-screen bug
   remediation"), not in terms of the closed construct's history.
5. **Add the work to the receiving construct**, with `file:line` citations into the code on disk.
   If that construct is still in intake, add one item to its intake list; the package build turns it
   into criteria. If its package is already built, add a new epic. If the work changes code that
   another construct shipped, say so in the receiving construct's `risks-and-open-questions.md`, so
   that its write scope is honest.
6. **Check every `file:line` citation against the live file** before the acceptance criteria are
   fixed. A citation that is off by two lines makes a later cycle's failing test fail for the
   wrong reason.
7. **Ask the branch question.** If the receiving construct's branch does not contain the code that
   must change, tell the operator before any cycle is written. The usual answers are a new construct
   branch beside the receiving construct's, or a fix on the receiving construct's
   branch after it takes the trunk changes in. Never merge a closed construct's branch into the
   receiving construct's branch to get the code — that mixes two releases.

## When the instruction and the rule disagree

If the operator names a receiving construct and the natural receiving construct is a different one, say
so. Name this rule, name the clause that the instruction breaks, and state the cost: a polluted
branch, a closed construct that is no longer a true record, cleanup across constructs later. Then follow
the operator's ruling and record it in `decisions.md`.

If a routing rule that you were never told about comes up mid-session, stop writing files and ask
for the rule. Do not work out who owns a bug from folder names before you know which constructs are
open.

## A worked failure

The operator reported a bug in the update screen — release notes never rendered — and said "add an
epic to construct 21". The lead saw that the files were under the folder construct 16 had built, and
patched four of construct 16's documents. Construct 16 was closed.

All four patches had to come out. The correct result was one new epic in construct 21, written in
construct 21's own terms, with `file:line` citations into the code construct 16 had shipped, and no
change to construct 16 at all.

## Related skills

- `stc-construct-authoring` — the chassis: how any construct is authored, run and closed. Load it
  first.
- `stc-<project>-overlay` — the project's binding. It names the closure event and any project
  routing rule.
