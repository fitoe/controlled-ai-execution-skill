---
name: controlled-ai-execution
description: Run multi-step implementation work with strict scope control, isolated execution, staged reviews, and hard verification gates. Use when a task is too large for one unchecked pass, when you need to keep a single mainline under control, when subagents or separate worktrees should be coordinated, or when you want repeatable execution quality across feature work, refactors, migrations, or staged delivery.
---

# Controlled AI Execution

## Overview

Use this skill to keep complex work on one controlled mainline.  
The goal is not to make AI do more at once. The goal is to make AI do less at a time, with better boundaries.

Core rule:

- one fact source
- one main goal
- one small task at a time
- implementation first, then spec review, then quality review
- verification before claiming progress

## Workflow

### 1. Fix the fact source

Before implementation, identify the documents or artifacts that define truth.

Typical fact sources:

- requirements docs
- technical design docs
- API contracts
- migration plans
- current execution plan

Do not let implementation invent requirements that are missing from the fact source.

### 2. Fix the current main goal

Only one major stream should move at a time.

Good examples:

- finish backend foundation
- finish admin shell
- finish one page minimum workflow

Bad examples:

- build admin and mini together
- refactor the whole app in one pass
- let one task silently expand into adjacent systems

### 3. Shrink work into one bounded task

A task should:

- solve one clear problem
- stay within one app or one shared package when possible
- have a clear done condition
- be reviewable without reading the whole codebase

If the task touches too many files, too many layers, or multiple unfinished systems, split it again.

### 4. Define the task explicitly

Every execution task should state:

- goal
- in-scope items
- out-of-scope items
- writable paths
- forbidden paths
- required validation commands
- required output format

Use this template:

```md
Goal:
- <what this task must achieve>

Scope:
- <what to build or change>

Do not do:
- <features or systems explicitly excluded>

Writable paths:
- <allowed directories>

Do not touch:
- <forbidden directories>

Validation:
- <typecheck command>
- <test command>

Report back:
- changed files
- how the goal was met
- failing test first, then green summary
- final validation results
```

### 5. Execute in isolation

Prefer an isolated worktree or equivalent isolated workspace for any meaningful task.

Rules:

- one main goal per isolated workspace
- do not mix unrelated work in the same dirty directory
- do not treat a candidate implementation as confirmed mainline without review

### 6. Use separate agents for separate roles

Use different agents for:

- implementation
- spec compliance review
- code quality review

Do not let a reviewer modify code.  
Do not let an implementer self-approve.

### 7. Review in the right order

Always review in this order:

1. spec compliance
2. code quality

Spec review checks:

- requirement coverage
- scope violations
- missing required behavior

Quality review checks:

- maintainability
- hidden coupling
- duplicated sources of truth
- temporary structures becoming permanent

If spec review fails, fix that first. Do not start quality review early.

### 8. Verify before advancing

Minimum verification per task:

- typecheck
- tests

If the task changes shared packages or backend layers, run the relevant extra checks too.

Do not report success from inspection alone.

## TDD Rule

For new behavior, prefer test-first execution.

Minimum acceptable loop:

1. write a failing test
2. run it and confirm the failure is the right one
3. write the smallest implementation
4. run tests again until green
5. refactor only after green

If a task genuinely cannot use TDD, state why explicitly and still verify behavior with commands.

## Mainline Protection Rules

Keep the mainline stable by enforcing these rules:

- one major objective at a time
- no silent scope expansion
- no code changes without an explicit task boundary
- no merging candidate work into the mainline without review
- no “done” without command-based verification

If an agent starts drifting into adjacent work, stop it and restate the task.

## When Work Is Going Off The Rails

Typical warning signs:

- the task starts touching multiple apps unexpectedly
- the agent starts changing docs, schema, and UI together without being asked
- the reviewer returns implementation plans instead of findings
- validation commands are skipped
- the task keeps growing while the done condition stays vague

Corrective actions:

1. stop expansion
2. restore the explicit task boundary
3. discard or revert out-of-scope changes
4. re-dispatch the same bounded task

## Practical Heuristics

Choose speed by reducing scope, not by removing controls.

Fast and good usually means:

- build the minimum closed loop first
- postpone advanced behaviors
- absorb only safe pieces from existing candidate code
- review aggressively before broadening scope

## Completion Standard

A task is complete only when all of the following are true:

- the requested scope is implemented
- excluded scope stayed excluded
- spec review passed
- quality review passed
- required validation commands passed
- the next task can be described without ambiguity

## Default Prompt Pattern

When using this skill, start with:

`Use $controlled-ai-execution to keep this task on a single mainline, split it into one bounded step, define writable paths and validation, then execute with implementation, spec review, quality review, and verification in order.`
