---
name: sdd-spec
description: Turn a user story into a reviewable spec. Only run when the user invokes /sdd-spec.
argument-hint: <storyId>
disable-model-invocation: true
---
Input: the story id the user passed after the command (e.g. `browse-catalog`).
If no story id was given, ask for it before doing anything else.

Goal: produce `specs/<storyId>/spec.md` from `../user-stories/<storyId>.md`.

Rules:
- Read the user story file first. Treat it as raw input, not as a spec.
- Ask clarifying questions ONE at a time. Use the "Open questions" section of the user story as a starting point but go beyond it.
- Do not write code or any file other than `specs/<storyId>/spec.md`.
- When you have enough information, write the spec using this outline:
  Problem, Users, Scope (in/out), Functional requirements,
  Non-functional requirements, Acceptance criteria, Open questions.
- Stop after writing the spec and wait for approval.