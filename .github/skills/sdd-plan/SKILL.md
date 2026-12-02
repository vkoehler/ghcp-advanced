---
name: sdd-plan
description: Turn an approved spec into a technical plan. Only run when the user invokes /sdd-plan.
argument-hint: <storyId>
disable-model-invocation: true
---
Input: the story id the user passed after the command. If missing, ask for it.

Goal: produce `specs/<storyId>/plan.md` from `specs/<storyId>/spec.md`.

Rules:
- Read the spec first. If it has unresolved "Open questions", stop and ask.
- Do not write code. Do not modify the spec.
- The plan covers: data model, module/file layout, public interfaces,
  external dependencies, testing strategy, risks.
- Stop after writing the plan and wait for approval.