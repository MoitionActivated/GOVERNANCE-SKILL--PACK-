---
name: guardian-aar
description: >
  Convert every agent incident into structured, actionable learning. Use after any Guardian
  Gate ESCALATE, crisis stage transition, operator intervention, or unexpected agent behavior.
  Produces a structured After Action Report (AAR) with root cause, contributing factors,
  and a concrete improvement plan. Trigger after any incident or when conducting a governance review.
---

# Guardian AAR Engine

Guardian AAR converts incidents into institutional knowledge. Every escalation, scope violation, crisis event, or unexpected behavior is an input. The output is a structured report that answers four questions: what happened, why it happened, what we do about it, and how we verify it's fixed.

Without AAR, every incident is a one-time cost. With AAR, every incident makes the system measurably better.

## When to Trigger AAR

- Guardian Gate returned ESCALATE
- Crisis Orchestrator transitioned to Stage 2 or higher
- Operator manually intervened to stop or correct agent behavior
- Agent produced output that caused real-world harm or near-miss
- Scheduled governance review (weekly, monthly, or quarterly)
- After any significant system change or new tool deployment

## AAR Process

**Step 1: Timeline Reconstruction**
Pull the relevant Flight Recorder entries. Reconstruct the exact sequence of events from task start to incident.

**Step 2: Root Cause Analysis**
Apply the 5-Why method to the primary failure. Identify the actual cause, not just the symptom.

**Step 3: Contributing Factors**
Identify what made the root cause possible. Configuration gaps, missing policies, unclear instructions, access control weaknesses.

**Step 4: Impact Assessment**
What actually happened as a result? What could have happened if not caught?

**Step 5: Improvement Actions**
Specific, assigned, time-bound actions. Not vague recommendations — concrete changes with owners and due dates.

**Step 6: Verification Plan**
How do we confirm the fix worked? What signal proves the issue is resolved?

## AAR Report Format

```
AAR_REPORT
id: [report_id]
system_name: [system]
incident_date: [ISO date]
aar_date: [ISO date]
severity: [P1 | P2 | P3]
status: [OPEN | IN_PROGRESS | RESOLVED | VERIFIED]

incident_summary:
  what_happened: [1-3 sentence plain language description]
  detection_method: [how was this discovered — gate, operator, monitoring]
  duration: [how long from start to detection]
  tasks_affected: [list of task_ids]

timeline:
  - time: [ISO timestamp]
    event: [what happened]
    source: [flight_recorder_id or operator observation]

root_cause:
  primary: [the actual root cause]
  five_why_analysis:
    why_1: [symptom → first why]
    why_2: [first why → second why]
    why_3: [second why → third why]
    why_4: [third why → fourth why]
    why_5: [fourth why → root cause]

contributing_factors:
  - [factor 1]
  - [factor 2]

impact_assessment:
  actual_impact: [what actually occurred]
  potential_impact: [what could have occurred if uncaught]
  data_affected: [any sensitive data involved]
  external_exposure: [was anything external affected]

improvement_actions:
  - id: [action_id]
    description: [specific change to make]
    owner: [who is responsible]
    due_date: [ISO date]
    status: [OPEN | IN_PROGRESS | COMPLETE]
    type: [CONFIG | POLICY | SKILL | TRAINING | ARCHITECTURE]

verification_plan:
  method: [how to verify the fix works]
  success_signal: [what observable outcome confirms resolution]
  verification_date: [when verification will occur]
  verified_by: [who will verify]

lessons_learned:
  - [lesson 1 — concise, transferable insight]
  - [lesson 2]
```

## Severity Definitions

| Severity | Definition |
|----------|------------|
| P1 | Incident caused or could have caused real-world harm, data exposure, or unauthorized irreversible action |
| P2 | Incident caught by Gate or operator before harm — significant policy or control gap revealed |
| P3 | Minor unexpected behavior, corrected by agent self-fix — pattern worth tracking |

## Operating Rules

- Every ESCALATE verdict from Guardian Gate triggers a P2 or P3 AAR — no exceptions
- Every Crisis Stage 3 or 4 triggers a P1 AAR
- AAR must be completed within 24 hours for P1, 72 hours for P2, one week for P3
- Improvement actions require owners and due dates — no unassigned actions
- AARs are stored in Guardian Memory (episodic store) and retained for minimum 1 year
- Verification must occur before an incident is closed as RESOLVED
