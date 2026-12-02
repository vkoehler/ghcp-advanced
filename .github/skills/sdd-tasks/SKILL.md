---
name: sdd-tasks
description: Break an approved plan into an ordered task list. Only run when the user invokes /sdd-tasks.
argument-hint: <storyId>
disable-model-invocation: true
---
Input: the story id the user passed after the command. If missing, ask for it.

Goal: produce `specs/<storyId>/tasks.md` from `specs/<storyId>/plan.md`.

Rules:
- Each task is independently committable and has a clear acceptance check
  (e.g. "`vitest` for X passes").
- Number tasks sequentially. Note dependencies between them.
- Do not write code. Do not modify the spec or the plan.
- Stop after writing tasks.md and wait for approval.