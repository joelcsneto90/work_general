---
name: roadmap
description: Write an action plan / implementation roadmap / task list to ~/Documents/AIs/roadmaps. Use whenever the user asks for a plano de ação, roadmap, plano de implementação, lista de tasks/tarefas para implementar, breakdown of work; also invoke with /roadmap (Claude Code) or $roadmap (Codex).
---

# Roadmap

Turn the requested work into a concrete, ordered plan saved as a file. The
reader may be the user or a fresh session with **zero** memory of this
conversation — make it self-contained.

## Where

`~/Documents/AIs/roadmaps/<project>/YYYY-MM-DD-<short-slug>.md`

Always this path, regardless of cwd (`~` = my home directory). `<project>` is the lowercase
basename of the repo the work is about, decided by the task, not the cwd; work not tied to any
repository → `_general`. Create the directory if it does not exist. If access is blocked, report that exact problem instead of
writing the roadmap elsewhere. If a roadmap for the same work already exists, update
it in place (keep checked items, adjust the rest) rather than creating a
second file.

## Before writing

Ground the plan in reality: read the relevant code, configs, and docs first.
Tasks must reference real files, components, and commands — no generic
placeholders. If a decision is genuinely the user's to make and changes the
plan, ask; otherwise pick a sensible default and record it as an assumption.

Note what you had to dig for that the project's instruction file (`CLAUDE.md` / `AGENTS.md`)
should have told you: build/test commands, conventions, traps. Those become suggestions in the
report (see Rules), not edits.

## Plan loop

Draft, then critique and revise, at most 2 rounds; stop early when a round changes no task and
no decision. The loop runs on creation **and on every change** to an existing roadmap: re-critique
the changed tasks and every task that depends on them or shares their files. Critique:
- Each decision: the strongest case for the best rejected alternative, not only for the chosen
  one. Keep the choice only if it still wins.
- Premortem: assume the plan failed — what most likely caused it? Add a task, a check or a risk.
- Every file, API and command cited exists as described.
- A flow named as the model to mirror: each task matches it piece by piece (contracts, return types,
  per-item result, errors, retry, logs, tests). An intended difference is written as a decision, with
  the reason, for the user to approve.
- Simplicity: can a phase or task be dropped or merged and still meet the goal?
- Migration / port / version upgrade: a first task pins current behavior (existing tests green,
  characterization tests where missing) before any change.

When the plan has 2+ phases or touches 2+ flows/components, an independent critique is mandatory,
not a judgment call: hand it to a subagent with goal, scope and tasks but **without** the
rationale, so it isn't anchored on it. Treat its findings as hypotheses. If the tool can't spawn
subagents, say so in the report instead of skipping silently.

## Format

```markdown
# Roadmap: <name>
Date: <YYYY-MM-DD> | Project: <project> | Status: <draft | approved | in progress | done>

## Goal
What we want to achieve and why. One paragraph.

## Scope
- In: ...
- Out: ...

## Assumptions & decisions
Assumptions in play and decisions made, each with the rejected alternatives and
`Revisit if: <signal seen during implementation that reopens it>`.

## Phases / Tasks
### Phase 1 — <name>
- [ ] **T1.1 <task title>** — what to do
  - Files: `path/to/file.ext`
  - Done when: <verifiable acceptance criterion>
  - Depends on: <task ids, or none>
- [ ] **T1.2 ...**

### Phase 2 — <name>
...

## Risks & open questions
Risks, unknowns, access/credentials needed, and what would change the plan.

## Validation
How to verify the whole thing works end to end (commands, tests, manual checks).
```

## Rules

- Each task small enough for one focused session, with a verifiable "done when".
- Order by dependency; the first task should be immediately executable.
- Write in the user's language (default Portuguese), headings included. Keep the task labels
  `Files` / `Done when` / `Depends on` / `Revisit if` as-is: `execute-roadmap` reads them.
- Planning only: do not start implementing unless the user asks.
- Executing it later is the `execute-roadmap` skill's job.
- After writing, report the path, a short summary of the phases, what the plan loop changed, and
  any instruction-file gaps as suggestions with the exact text and target file.
