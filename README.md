# Standard Template Construct (STC)

**A document chassis, a set of gates and an event log for agent-driven development work that
stays honest about what got done.**

STC is a pair of agent skills, five templates and one small command-line tool. You drop them into
a project. Your coding agents then plan, run and close each piece of work the same way every
time, and every "done" comes with evidence you can check.

It is not tied to a language, a domain, a model or a coding agent.

## The problem

The more agents you run, the worse two things get.

1. **An agent's own report is not evidence.** An agent that says `complete` may have done a tenth
   of its work. A closure rule written as "every item complete, *or* filed with an owner" lets a
   project close over unfinished work while every part behaves exactly as written.
2. **Git records what landed. It records nothing about what nearly landed wrong.** It does not
   show the four times in one session that a stated number was wrong, what was skipped on
   purpose, or what had to be redone. That pattern is worth more than any single fix, and it is
   gone when the session ends.

## How it works

Work is cut into **constructs**. A construct is one scoped unit of delivery: a folder of planning
documents in your repo, the work run from them, and the proof that the work is done. Every
construct is built from the same templates. That is the name: a Standard Template Construct.

Three roles:

- The **operator** is the human who owns the work and makes the rulings.
- The **lead** is the agent session that plans, writes the construct's documents and dispatches work.
  It never writes shipping code itself.
- A **dispatched agent** does one **cycle**: one run against one acceptance criterion.

### A typical construct, start to finish

You do not need a specification to start a construct. You need a list.

| Step | What happens |
|---|---|
| **1. Intake** | You open a construct with a loose list of what you want: requirements, bugs, ideas and constraints, in your own words. The list lives in one file, `intake.md`, in the construct's folder. You add to it over days or weeks, until you are ready to run. The list is the skeleton of the release. |
| **2. Refine** | An interview skill such as [`grill-me`](#companion-skills) walks the list with you, one question at a time. It makes vague items exact, finds the questions that nobody has answered, and puts meat on the bones. The answers are recorded as decisions. |
| **3. Package** | You invoke `stc-construct-authoring`. The lead turns the refined list into the construct's files: the scope and its Definition of Done, the design, the acceptance criteria and the dispatch procedure. Every intake item is accounted for: carried, ruled out, or pushed to a later construct. The lead then runs the launch checks for real. |
| **4. Run** | You give a lead session one file, the construct's **handover document**. The lead dispatches one agent per cycle. Each cycle checks its base, runs two audit greps, works test-first, writes a **receipt**, commits, and records its status in `progress.md`. Mistakes, incidents and deferrals go into the **event log** at the moment they happen. |
| **5. Close** | A hard gate: every criterion is `complete`, and a filed blocker does not count. Then the retrospective is written from the event log, worktrees are swept, and the merge request is opened. |

A closed construct stays closed. A later fix goes on the intake list of a construct that is open. The
next construct starts from its own intake list and from what this one pushed forward.

### The handover document

The package starts with one file: the construct's `handover.md`. It is what you give a lead session to
start the run, or to resume it in a new session. It states how the construct is operated, and it
points to everything else in the package:

| The lead needs | It is in |
|---|---|
| What to build, and the Definition of Done | `scope-draft.md` |
| How to dispatch, which model tier runs which kind of task, any special instructions | `workflow-instruction.md` |
| Which parts can run at the same time, and which must wait | the map at the top of `epic-breakdown.md` |
| The inputs that the builds need: fixtures, pinned data, specifications | `references/README.md`, `technical-design.md` |
| Why a thing was decided | `decisions.md` |

### Cards in an issue tracker (optional, under evaluation)

You do not need an issue tracker. Without one, the status of the run is in `progress.md` in the
construct's folder, and an agent's questions for you are in the same file.

Cards are the newest addition to the process, and they are still under evaluation. So far they
have been used with one tracker, YouTrack. With a tracker, the lead creates one card per cycle
when it builds the package. The cards do two jobs:

- **They show the status of the run.** You look at the board. You do not read the repo.
- **They are where an agent asks you a question mid-run.** The agent writes the question on the
  card, tags the card, and continues with other work. You answer on the card. The lead passes
  your answer to the cycle that needs it.

Any tracker with cards, states, tags and comments should work the same way.

### The rules that do most of the work

- **A receipt is evidence, not a summary.** Every figure comes with the command that produced it
  and its denominator: "795 of 812", never "795".
- **Three statuses, not two.** `complete`, `partial` (the rest is named and adds up exactly) and
  `blocked-escalated` (a human ruling is needed). Needing more cycles is `partial`. With only two
  words, honest partial work has to lie.
- **A blocker is cleared or escalated. It is never deferred.** Only scope that was outside the
  Definition of Done at launch can be deferred, and then with a revisit condition that somebody
  checks.
- **The lead orchestrates. It does not execute.**
- **Every dispatched agent gets an explicit model.** A missing model can silently inherit the most
  expensive one.
- **When a mistake keeps recurring, the fix is a command that fails, not a better-worded
  warning.**

## What you get

- **A start that costs nothing.** A loose list is enough to open a construct. The interview and the
  package turn it into exact work that can be checked.
- **Completion claims you can check.** Status comes from a row count on the cycle's own output,
  not from the agent's opinion of its work.
- **A status record that matches reality.** Unfinished work cannot be filed away and counted as
  done.
- **Optional: a board to watch, and a place to answer.** With a card tracker, each cycle has a
  card. An agent that needs something from you asks on the card and keeps working on other
  cards.
- **Parallel agents that do not collide.** A parallel/serial map, one worktree per parallel agent,
  and one retry protocol for shared branches.
- **Lower model cost.** Model tiers are chosen per task and set on every dispatch.
- **Lessons that survive the session.** The event log turns "what keeps going wrong?" into a count
  instead of an impression. Each retrospective is written from that count.
- **Clean handoffs.** Each construct starts from a written list of what the last one committed,
  implied, deferred and ruled out.
- **A run that any session can pick up.** The handover document is enough for a new session to
  start the run, or to resume it.
- **Runs that survive your absence.** An unattended-mode protocol says what an agent does when
  nobody can answer.
- **Adoption in stages.** The first stage takes about ten minutes and needs nothing else.

## What is in this repo

```
skills/
├── stc-construct-authoring/        the chassis skill
│   ├── SKILL.md                    how to plan, run, audit and close a construct
│   ├── templates/
│   │   ├── intake-template.md                → a construct's intake.md
│   │   ├── handover-template.md              → a construct's handover.md
│   │   ├── workflow-instruction-template.md  → a construct's workflow-instruction.md
│   │   ├── construct-file-skeletons.md       → every other construct file
│   │   └── overlay-skill-template.md         → your project's overlay skill
│   ├── references/
│   │   ├── blocker-doctrine.md               clear it or escalate it
│   │   ├── deferral-doctrine.md              a deferral needs a checked revisit condition
│   │   ├── shipping-code-doctrine.md         no stubs, no process IDs in shipping code
│   │   ├── unattended-mode-doctrine.md       running while the operator is away
│   │   ├── authoring-recipes.md              five recurring authoring situations
│   │   ├── companion-skills.md               other skills that fit two steps
│   │   ├── AGENTS-retro-section.md           a snippet for AGENTS.md / CLAUDE.md
│   │   ├── retro-toolkit-README.md           the toolkit explained
│   │   ├── retro-toolkit-ADOPTION.md         how to adopt it in four stages
│   │   └── worked-example.md                 a small worked example
│   └── tools/
│       ├── retro.py                          the event-log CLI
│       └── retro-schema.json                 the event contract the CLI is built from
└── stc-lifecycle-routing/          where work goes once a construct is closed
    └── SKILL.md
samples/                            a simulated run, to read beside the templates
├── README.md                       what is there, and where to start
├── stc-almanac-overlay/            a filled overlay skill
├── stc-01-two-book-ingest/         a complete construct, from intake to closure
├── stc-02-five-book-ingest/        the next construct, still in intake
└── retro/                          the event log and the retrospective of the run
```

**Chassis and overlay.** The chassis skill names no project. Facts about *your* project — paths,
branches, test commands, how agents are dispatched, a card tracker if you use one — go in a small
**overlay**
skill that you write from `overlay-skill-template.md`. A project with one construct and nothing
unusual needs no overlay.

**Samples.** [`samples/`](samples/README.md) has a filled overlay and a complete simulated
construct that ran under it: the intake list, the handover document, twelve cycle receipts and the
retrospective. It is a simulation: the project in it does not exist. The samples are not installed
with the skills.

## Install

**Claude Code.** Copy the two skill folders into your project's skills folder (or into
`~/.claude/skills/` to have them in every project):

```bash
git clone https://github.com/electricm0nk/StandardTemplateConstruct.git
mkdir -p .claude/skills
cp -r StandardTemplateConstruct/skills/stc-construct-authoring .claude/skills/
cp -r StandardTemplateConstruct/skills/stc-lifecycle-routing .claude/skills/
```

**Another coding agent with skills support.** The two folders use the common skill layout: a
folder with a `SKILL.md` that has `name` and `description` frontmatter. Copy them to wherever
your agent loads skills from.

**An agent without skills support.** Copy the two folders into your repo, for example under
`docs/stc-skills/`, and add one line to your agent-conduct file (`AGENTS.md` or its equivalent):

```markdown
Before you plan, run, audit or close a construct (an STC), read docs/stc-skills/stc-construct-authoring/SKILL.md.
```

The documents are plain Markdown. A human can follow them as a checklist with no agent at all.

**Requirements:** git, and Python 3 for `retro.py` (standard library only; tested on Python 3.12).

## Adopt it in stages

Each stage is useful alone. Stop at any of them.

| Stage | What you adopt | Cost |
|---|---|---|
| 1 | **The event log.** `retro.py`, plus a snippet in your agent-conduct file. | about 10 minutes |
| 2 | **The blocker and deferral doctrines.** Search your definitions of done for "complete, *or* …". | an hour of discussion |
| 3 | **Receipts and gates.** The per-cycle procedure, the two audit greps and the receipt schema. | a day |
| 4 | **The full construct chassis.** All the templates, plus an overlay if your project needs one. | a week, and only if you need it |

Stage 1, start to finish, from the root of your project:

```bash
mkdir -p tools docs/retro/events
cp path/to/StandardTemplateConstruct/skills/stc-construct-authoring/tools/retro.py tools/
cp path/to/StandardTemplateConstruct/skills/stc-construct-authoring/tools/retro-schema.json tools/

export RETRO_ACTOR="search-backfill"     # who is emitting: one name per agent or role
python3 tools/retro.py correction \
  --subject "the catalogue size in the import plan" \
  --claimed "4,200 SKUs" --actual "4,187 SKUs" \
  --verified-by "psql -qtc 'select count(*) from parts' -> 4187"

python3 tools/retro.py summary --since 7d
```

Then paste `references/AGENTS-retro-section.md` into your agent-conduct file.
[`retro-toolkit-ADOPTION.md`](skills/stc-construct-authoring/references/retro-toolkit-ADOPTION.md)
covers the other stages, what you can skip, and the mistakes that cost the most.
[`worked-example.md`](skills/stc-construct-authoring/references/worked-example.md) walks through a
small job.

**When not to use the full chassis.** For a job that fits in one session, the event log alone is
the right amount of process. The chassis pays for itself when several agents work for several
days toward a real closure event, and somebody has to ask "is it actually done?". If nobody will
ever need to verify the completion claim, you do not need a chassis to make it verifiable.

## Companion skills

STC needs no other skill. Two steps go better with one:

| Step | Skill | What it does there |
|---|---|---|
| Step 2, Refine | `grill-me` | Interviews you over the intake list, one question at a time, with a recommended answer for each. |
| Step 4, Run: the test-first part of every cycle | `tdd` | Red-green-refactor: one failing test, then the least code that makes it pass. |

Both are in Matt Pocock's skills collection: <https://github.com/mattpocock/skills>. Any skill
that does the same job works.
[`companion-skills.md`](skills/stc-construct-authoring/references/companion-skills.md) says where
each one fits, lists a few optional ones, and says what the step needs when the skill is not
installed.

## Glossary

| Term | Meaning |
|---|---|
| **Construct** (an STC; also "release package") | One scoped unit of delivery: the folder `docs/stc/stc-<##>-<description>/` and the work run from it. |
| **Chassis** | The rules and the file set that every construct follows. The `stc-construct-authoring` skill. |
| **Overlay** | One project's binding of the chassis: its paths, branches, tracker and commands. |
| **Intake list** | The loose list of what the operator wants in a construct: `intake.md` in the construct's folder, or tagged cards in the tracker. |
| **Handover document** | The construct's `handover.md`: the one file a lead session needs to start the run, or to resume it. |
| **Card** | One unit of work, usually one cycle. By default it is a row in `progress.md`. With the optional card tracker it is also a card in the issue tracker, where it shows status and carries questions for the operator. |
| **Epic** | A group of acceptance criteria inside a construct. |
| **Cycle** | One dispatched agent run against one criterion. |
| **Wave** | The cycles that the lead starts together. |
| **Receipt** | The evidence file that a cycle writes. |
| **Event log** | The append-only record of corrections, incidents, near misses, deferrals and rework. |
| **Definition of Done** | The list in `scope-draft.md` that the construct is judged against. Fixed at launch. |
| **Trunk** | The branch a construct merges into when it closes. |

## Where the rules come from

Every rule here exists because something specific went wrong on a real project, and a
better-worded warning did not stop it from happening again. The tools and the gates are the parts
where the warning has already been replaced by a check.

## License

MIT. See [LICENSE](LICENSE).
