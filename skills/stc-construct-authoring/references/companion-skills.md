# Companion skills

The chassis needs no other skill. Two steps of the process go better with one. This file names
those skills, says where they fit, and says what each step needs when the skill is not installed.

## The two that matter

| Step in the STC process | Companion skill | What the step needs if you have no such skill |
|---|---|---|
| The **Refine** step: after the operator says that the intake list is ready, and before `scope-draft.md` is signed. Also when the operator accepts the forward-scope register, and before an overlay is written. | **`grill-me`** (it runs the `grilling` skill): a relentless interview about a plan or design. | Walk the intake list item by item. Ask one question at a time. Give your recommended answer with each question. Settle a decision before the decisions that depend on it. When the code can answer a question, read the code instead of asking. Continue until every item is exact or ruled out, and the lead and the operator describe the construct the same way. Write every answer into `decisions.md`. |
| Step 3 of every cycle: "implement the criterion test-first". | **`tdd`**: red-green-refactor. | Write one failing test for one behaviour. Confirm that it fails for the intended reason. Write the least code that makes it pass. Repeat. Test through the public interface, not the internals. Keep the red and the green output in the cycle receipt. |

**Interview or batch?** Use the interview for design decisions: scope, boundaries, the Definition
of Done. Use one batched list for values that only need a yes: branch name, board name, version
number (`authoring-recipes.md`, recipe 2).

**Never in unattended mode.** The interview needs the operator. Do it before the operator leaves
(`unattended-mode-doctrine.md`).

**Dispatched agents start with zero context.** If a cycle is to use `tdd`, the dispatch prompt
must name the skill, and the skill must be installed where the dispatched agent runs. Otherwise
put the rule from the table into the prompt.

## Useful, not required

| When | Skill |
|---|---|
| The project keeps ADRs and a glossary, and the scope interview should write them as it goes. | `grill-with-docs` |
| A `decisions.md` entry should become a project-level ADR, or the construct needs agreed domain terms. | `domain-modeling` |
| A cycle hits a hard bug or a performance regression. | `diagnosing-bugs` |
| The adversarial verification step, or the final completeness scan before closure. | `code-review` |
| Writing the overlay skill or the agent-conduct file. | `writing-for-agents` |

## Where to get them

The names above are from Matt Pocock's skills collection: <https://github.com/mattpocock/skills>
(MIT license). Its README has the install steps for each coding agent.

Any skill that does the same job works. STC does not depend on that collection, and none of its
files are copied here.
