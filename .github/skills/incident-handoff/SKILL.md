---
name: incident-handoff
description: 'Create a concise shift handoff for an active incident from supplied incident notes. Use for incident shift changes or ownership transfers when the responder needs current state, impact, mitigation, next actions, hypotheses, unknowns, and communication commitments without invented facts.'
argument-hint: 'Provide incident notes or identify the source file.'
---

# Incident Handoff

## When to use

Use this skill when producing or reviewing a live shift handoff for an active incident. Do not use it to write an incident post-mortem or to claim that an active incident is resolved.

## Inputs

- Incident notes or another supplied source.
- Optional handoff cutoff time.
- Optional acceptance criteria.

Do not infer values that are absent from the source.

## Procedure

1. Identify the incident name, service, declared severity, current status, current time or cutoff, region, and communication commitment.
2. Separate the source statements into:
   - Confirmed facts: direct observations, completed actions, declared states, and recorded metrics.
   - Hypotheses: suspected causes or explanations that the source explicitly leaves unconfirmed.
   - Missing information: absent facts, owners, deadlines, impact counts, root cause, and resolution evidence.
3. Select only timeline events that affect the current state, recovery work, or incoming responder.
4. Place the current state and first three next actions before the supporting timeline.
5. Preserve source timestamps and time zones. Prefer the supplied cutoff time exactly.
6. Use `Unassigned` for a missing owner and `Not provided` for a missing target time.
7. Present the handoff in the output order below.
8. Internally check it against the completion checks before returning it.

## Rules

- Never invent a root cause, affected-user or order count, owner, deadline, baseline, incident status, or resolution state.
- Keep confirmed facts separate from hypotheses and unknowns.
- Clearly label suspected causes as unconfirmed or hypothesis.
- Do not describe an active, monitoring, or recovering incident as resolved.
- Mark unknown values explicitly instead of omitting or smoothing them over.
- Trace each statement to the supplied source.
- Keep the handoff concise enough for a live shift change.
- If a source is insufficient, ask for the missing source or identify the missing fields in the handoff rather than guessing.

## Output

Use this order:

1. **Current State**: incident, status, severity, cutoff time, service or region, and recovery state.
2. **Next Actions**: first three actions, in priority order, with owner and target time.
3. **Confirmed Facts**: direct observations and completed actions.
4. **Hypotheses**: explicitly unconfirmed explanations.
5. **Open Questions and Missing Information**: unknown root cause, impact counts, owners, deadlines, and resolution evidence.
6. **Key Timeline**: only events that matter to the current response.
7. **Current Impact**: affected service or region, observed metric, and known baseline.
8. **Mitigation and Recovery**: completed and current mitigation, plus unresolved recovery state.
9. **Next Communication**: commitment, update time, and owner when known.

For minimal incidents, omit only sections with no source-supported content, but retain unknown or missing information when it is materially relevant.

## Completion checks

- The current state and first three next actions are visible near the top.
- Incident name, status, severity, and cutoff time are present when supplied.
- Confirmed facts and hypotheses are separated.
- Owners and target times are preserved or marked `Unassigned` or `Not provided`.
- Missing impact counts and root cause remain visible as unknown.
- UTC timestamps and source time zones are preserved.
- The incident is not described as resolved unless the source confirms resolution.
- Each statement is traceable to the notes.
- The handoff is concise enough to scan in under one minute.
