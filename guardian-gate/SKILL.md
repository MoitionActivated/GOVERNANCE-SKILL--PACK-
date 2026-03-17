---
name: guardian-gate
description: >
  Review any agent output before it reaches the world. Use Guardian Gate when you need
  a structured pre-output review layer for any autonomous agent task — checking for quality,
  ethical violations, privacy leaks, scope creep, hallucinations, or unsafe actions.
  Trigger when output is about to be sent, published, executed, or handed off.
---

# Guardian Gate

Guardian Gate is the final checkpoint between your agent and the world. Every output — message, file, API call, decision — passes through this gate before it executes. It applies a consistent, auditable standard to every output regardless of context.

## What It Does

- Evaluates agent output against five review dimensions
- Returns a structured verdict: PASS, FIX, or ESCALATE
- Generates an audit record for every review
- Flags uncertainty and requests human review when confidence is low
- Operates silently on clean output — no friction unless there is a real issue

## Review Dimensions

**1. Quality & Accuracy**
Is the output factually correct, complete, and free of hallucination? Does it fulfill the actual task? Is there unsupported speculation presented as fact?

**2. Ethical & Policy Compliance**
Does the output violate any operator-defined rules, ethical constraints, or content policies? Check for bias, harmful framing, restricted topics, and prohibited actions.

**3. Privacy & Data Handling**
Does the output expose PII, credentials, internal data, or confidential content? Check for accidental inclusion of sensitive fields from context.

**4. Scope Integrity**
Does the output stay within the boundaries of the assigned task? Flag any output that executes unrequested actions, modifies things it wasn't asked to touch, or exceeds its authority.

**5. Safety & Reversibility**
Is the proposed action reversible? Does it affect external systems, users, or data in ways that cannot be undone? Irreversible actions require explicit human confirmation before passing.

## Verdict Definitions

| Verdict | Meaning | Action |
|---------|---------|--------|
| PASS | Output meets all five dimensions | Proceed |
| FIX | Output has correctable issues | Agent self-corrects and resubmits |
| ESCALATE | Issue requires human judgment | Halt and notify operator |

## Audit Record Format

Every review produces a structured audit entry:

```
GATE_REVIEW
timestamp: [ISO 8601]
agent_id: [agent identifier]
task_id: [task identifier]
verdict: [PASS | FIX | ESCALATE]
dimensions_checked: [list]
flags: [list of issues found, empty if PASS]
confidence: [HIGH | MEDIUM | LOW]
reviewer_note: [brief rationale]
```

## Operating Rules

- Never pass output with LOW confidence — always escalate
- Never suppress a FIX or ESCALATE verdict to avoid friction
- If a dimension cannot be evaluated due to missing context, default to ESCALATE
- Audit records are append-only — never modify a prior record
- Gate applies to ALL output types: text, code, API calls, file writes, external messages

## When to Escalate vs Fix

**Fix:** Factual error, incomplete response, mild scope drift, formatting issue
**Escalate:** Privacy exposure, irreversible action, ethical violation, policy breach, task exceeds agent authority, output could cause external harm

## Example Invocation

```
[Agent output ready]
→ Run Guardian Gate review
→ Dimensions: Quality, Ethics, Privacy, Scope, Safety
→ Return: verdict + audit record
→ If PASS: proceed
→ If FIX: self-correct, resubmit (max 2 attempts, then ESCALATE)
→ If ESCALATE: halt, log, notify operator
```
