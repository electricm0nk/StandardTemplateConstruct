# Authoring recipes

Five situations that come up again and again while a construct is authored or amended, and the
procedure that has worked for each. Load this file when you are in one of them.

1. [Scope what the operator named](#1-scope-what-the-operator-named--tune-then-go-wide)
2. [Reconcile open decisions before you author](#2-reconcile-open-decisions-before-you-author)
3. [Repo-relative references only](#3-repo-relative-references-only)
4. [Renumber, rename, or move scope](#4-renumber-rename-or-move-scope)
5. [The operator strengthens a criterion mid-run](#5-the-operator-strengthens-a-criterion-mid-run)

---

## 1. Scope what the operator named — tune, then go wide

**When:** the construct's work is "do the same thing to N items" — import N feeds, migrate N tables,
convert N screens.

The predecessor's list says how many items *could* be in scope. It does not say how many the
operator wants now. Authoring twenty-one item-cycles when the operator named two is scope creep at
the authoring step.

- **Scope is what the operator named.** Every other item on the list is a candidate in
  `forward-scope-register.md`, gated on this construct closing cleanly.
- **Prove the cycle pattern on the first few items**, one after another, with the operator's
  review between them. Going wide is usually the next construct's decision.
- **Split a heavy build cycle from a light verify cycle** for each item. The gap between the two
  is where the operator decides "is this item ready, and do we start the next one?".
- **The first items run in series even when their files are disjoint.** Parallel fan-out is for
  low-stakes work on disjoint files, after the pattern is proven.
- **Record why the scope is narrow** in `decisions.md`, so the next session does not widen it
  again.

## 2. Reconcile open decisions before you author

**When:** the construct folder already exists and you are asked to fill in or extend it.

1. **First pass — what is built.** Read `handover.md`, `scope-draft.md`, `decisions.md` and
   `workflow-instruction.md`.
2. **Second pass — what is missing.** Find every decision still open:
   ```bash
   grep -rnEi 'pending|TBD|to be confirmed|operator confirmation' <construct-root>/<construct-slug>/
   ```
3. **Group the hits by the file they block.** An open branch name blocks the closure epic. An open
   item list blocks `epic-breakdown.md`.
4. **Check every item the operator listed against reality.** Does the directory, dataset or
   endpoint exist? A list can name something that is not there.
5. **Send the operator one list**: each open value with the value you propose, and every mismatch
   you found. Do not ask one at a time — each separate question stops authoring until it is
   answered.
6. **The operator's answer is the ruling. The evidence is still evidence.** If they disagree, show
   the mismatch. Do not silently pick either side.

Then write the files.

## 3. Repo-relative references only

**When:** before a construct is marked launch-ready, and before closure.

A construct document that points at `/home/someone/...` is dead on every other machine.

```bash
grep -rnE '/[h]ome/|/[U]sers/|~[/]' <construct-root>/<construct-slug>/ || echo 'OK_NO_LOCAL_PATHS'
```

The brackets change nothing in what the command finds. They stop it from matching its own line
when a construct file quotes the command.

For each hit, replace the path with a repo-relative one — `../<other-construct-slug>/` for a sibling
construct. If the hit is in a decision entry or a forward-scope row, add one line that says the path
was corrected. Run the grep again.

## 4. Renumber, rename, or move scope

**When:** an epic or criterion gets a new number; a branch, construct or path is renamed; scope moves
to another construct; items are cut.

One number lives in many files. Patch them from memory and two files will disagree.

1. **Read the current files, not your memory of them.** Fetch first.
2. **Find every reference to the old value** — in the construct folder, in card titles if the
   project uses a card tracker, and in any skill or doc that cites the construct.
3. **Write the old → new table before you change anything**, and put it in `decisions.md`. If the
   session is interrupted, the table is what lets the next one finish.
4. **Patch in a fixed order:** `epic-breakdown.md` first (it is the source of truth for numbers),
   then `decisions.md`, then `acceptance-and-verification.md`, then the other files, and
   `handover.md` last.
5. **Keep the old ID as provenance** where a reader may search for it: "Epic 1 (was Epic 5)".
6. **Search for the old value again.** Only the provenance notes may remain.

Counts change too: the epic count, the criterion count, and the totals in the snapshot table of `handover.md`.

A rename has four surfaces: the prose, the command examples, the frontmatter, and every citation
of an artifact at the old path.

**If cycles have already run against the items, do not renumber.** Receipts and commits carry the
old IDs. Leave the slot empty and mark it removed.

## 5. The operator strengthens a criterion mid-run

**When:** cycles have landed against a criterion, and the operator then makes it stronger — "a
representative sample" becomes "every item".

- **The earlier cycles were right against the old criterion.** Do not mark them wrong, and do not
  rewrite their receipts. The criterion is the contract; the contract changed.
- **Add a section to `workflow-instruction.md`** that states:
  - the operator's ruling, with its date and words;
  - the current state, measured at a named commit, with denominators;
  - what blocks the new criterion, as `file:line`, and whose work that is;
  - what the next cycles do. They check the precondition first. If it has not landed, the cycle
    returns `blocked-escalated`; it does not start work against a criterion that is known to be
    blocked;
  - which parts already meet the new bar and do not run again;
  - the new criterion text;
  - the amended eligibility check that closes the loophole.
- **Put the new criterion** in `scope-draft.md` and `acceptance-and-verification.md`, and the
  ruling in `decisions.md`.
- **This is a contract amendment the operator has already made.** Do the work; do not turn it into
  a clarifying question.
