---
name: guardian-memory
description: >
  Structure persistent agent memory and tamper-evident audit logging. Use when an agent
  needs to retain information across sessions, when you need a retrievable record of what
  an agent did and why, or when building systems that must be auditable. Trigger for any
  task involving agent memory design, session persistence, or audit trail architecture.
---

# Guardian Memory & Flight Recorder

Guardian Memory gives agents structured, queryable memory and a tamper-evident flight recorder. Together they make agent behavior reproducible, auditable, and recoverable.

Two components. One skill.

## Component 1: Structured Memory

Persistent memory organized into named stores with defined schemas, retention policies, and access controls.

### Memory Store Types

| Store | Purpose | Retention |
|-------|---------|-----------|
| `episodic` | What happened — events, tasks, outcomes | Configurable (default: 90 days) |
| `semantic` | What the agent knows — facts, preferences, learned context | Indefinite until explicitly cleared |
| `procedural` | How to do things — learned workflows, refined instructions | Indefinite |
| `working` | Current task state — active context, in-progress data | Session-scoped, cleared on task close |
| `operator` | Human-provided instructions and overrides | Indefinite, operator-managed |

### Memory Entry Format

```
MEMORY_ENTRY
store: [episodic | semantic | procedural | working | operator]
id: [unique identifier]
timestamp: [ISO 8601]
agent_id: [source agent]
task_id: [associated task, if any]
content: [the memory content]
confidence: [HIGH | MEDIUM | LOW]
source: [how this was learned: observation | operator_input | inference]
expires_at: [ISO 8601 or NEVER]
tags: [list for retrieval]
```

### Memory Operating Rules

- Working memory is never persisted across sessions unless explicitly promoted
- Low-confidence memories are tagged and not acted on without verification
- Operator store entries always override conflicting semantic or procedural entries
- Memory retrieval returns confidence score alongside content — agents must not treat LOW confidence memories as facts
- Memory can be read by any authorized agent; write access is agent-scoped

---

## Component 2: Flight Recorder

An append-only audit log of every significant agent action, decision, and state change. The flight recorder answers: what did the agent do, when, why, and what was the outcome.

### Flight Recorder Entry Format

```
FLIGHT_LOG
id: [unique log entry id]
timestamp: [ISO 8601]
agent_id: [acting agent]
task_id: [task context]
action_type: [DECISION | TOOL_CALL | MEMORY_READ | MEMORY_WRITE | ESCALATION | HANDOFF | ERROR]
action_detail: [what was done or decided]
inputs: [what the agent received that prompted this action]
outputs: [what the agent produced]
gate_verdict: [PASS | FIX | ESCALATE | N/A]
operator_notified: [true | false]
duration_ms: [execution time]
notes: [any relevant context]
```

### Flight Recorder Rules

- Append-only — no entry is ever modified or deleted
- Every tool call is logged — no silent execution
- Every Guardian Gate verdict is logged against its task
- Escalations are logged with full context before operator notification
- Log integrity is verified on each read — hash chain maintained
- Logs are retained for minimum 90 days (operator may extend)

---

## Combined Usage Pattern

```
[Task begins]
→ Agent reads relevant episodic + semantic memory for context
→ Working memory initialized for this task
→ Flight Recorder: LOG task_start

[Agent executes]
→ Each action logged to Flight Recorder
→ Working memory updated with interim state

[Task complete]
→ Guardian Gate reviews output
→ Gate verdict logged to Flight Recorder
→ If PASS: promote key learnings from working memory to episodic/semantic store
→ If ESCALATE: full working memory snapshot saved before halt

[Session end]
→ Working memory cleared
→ Episodic store updated with task summary
→ Flight Recorder entry: LOG task_close
```
