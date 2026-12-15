# Construct templates

Every construct is authored from the files in this folder. Copy them. Do not edit them in place,
and never start a new construct from an older construct's own copy — always start from these.

| Template | Makes | What it covers |
|---|---|---|
| [intake-template.md](intake-template.md) | the construct's `intake.md` | The intake list: one row per requirement, in the operator's words. It is written before the package exists. |
| [handover-template.md](handover-template.md) | the construct's `handover.md` | The handover document: the operating method, which files exist and what each is for, the construct snapshot table, the closure obligation. |
| [workflow-instruction-template.md](workflow-instruction-template.md) | the construct's `workflow-instruction.md` | Dispatch mode, the parallel/sequential map, the per-cycle procedure, the dual-audit gate, the receipt schema, epic wrap-up, construct closure. |
| [construct-file-skeletons.md](construct-file-skeletons.md) | the other eleven authored files, plus `progress.md` and `release-notes.md` | The headings each file needs and what goes under them. |
| [overlay-skill-template.md](overlay-skill-template.md) | a project's `stc-<project>-overlay` skill | The project's binding: paths, branches, tracker, commands, audit patterns. A filled sample is in the STC repo, at `samples/stc-almanac-overlay/SKILL.md`. |

## Placeholders

| Placeholder | Meaning | Default |
|---|---|---|
| `<construct-id>` | The construct's ID. | `stc-<##>`, for example `stc-11` |
| `<construct-slug>` | The construct's folder name: `<construct-id>-<description>`. | `stc-11-multi-tenancy` |
| `<construct-root>` | The folder that holds all constructs. | `docs/stc` |
| `<trunk>` | The branch a construct merges into at closure. | the project's main branch |

A project's overlay skill supplies the real values. A project with no overlay writes them in the
construct's own `decisions.md` and `workflow-instruction.md`.

On GitHub, open a template in the Code view. The Preview view hides some `<...>` placeholders.

"Release package" and "construct" mean the same thing: the folder, and the work run from it.

## Rule

Do not implement directly from a scope document. Author the construct's files in the construct's own
folder — `<construct-root>/<construct-slug>/`, in the repo, on the construct's branch. The construct lives
there from authoring through closure. There is no second copy in a drafting area outside the repo.

A `<...>` placeholder is for a human to resolve, never for an agent to invent content for. Every
placeholder left in a construct at launch needs a named resolution point, or it is a launch blocker
(`workflow-instruction-template.md §9` has the grep).
