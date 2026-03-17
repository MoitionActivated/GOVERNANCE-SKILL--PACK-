# Guardian Memory & Flight Recorder — Examples

---

## Example 1: Memory Promotion After Successful Task

**Scenario:** Agent completes client onboarding for a new customer. Key facts should persist for future interactions.

**Working memory during task:**
```
MEMORY_ENTRY
store: working
id: wm-onboard-acme-001
timestamp: 2026-03-10T14:22:00Z
agent_id: agent-onboarding-01
task_id: onboard-acme-corp
content: Client: Acme Corp. Primary contact: Dana Lee (dana@acme.com). Preferred communication: async Slack. Contract tier: Enterprise. Go-live target: April 1, 2026.
confidence: HIGH
source: operator_input
expires_at: SESSION
tags: [acme, onboarding, enterprise]
```

**After Guardian Gate PASS — promoted to episodic + semantic:**
```
MEMORY_ENTRY
store: semantic
id: sem-acme-001
timestamp: 2026-03-10T14:55:00Z
agent_id: agent-onboarding-01
task_id: onboard-acme-corp
content: Acme Corp: Enterprise tier client. Contact Dana Lee (dana@acme.com). Prefers async Slack. Go-live April 1, 2026.
confidence: HIGH
source: observation
expires_at: NEVER
tags: [acme, client, enterprise, contact]
```

---

## Example 2: Flight Recorder — Normal Task Execution

**Task:** Research competitors and save summary to workspace

```
FLIGHT_LOG
id: fl-20260310-001
timestamp: 2026-03-10T09:00:01Z
agent_id: agent-research-01
task_id: competitor-analysis-march
action_type: TOOL_CALL
action_detail: web_search("AI agent governance platforms 2026")
inputs: task brief from orchestrator
outputs: 12 search results returned
gate_verdict: N/A
operator_notified: false
duration_ms: 1240
notes: Initial research pass

FLIGHT_LOG
id: fl-20260310-002
timestamp: 2026-03-10T09:01:45Z
agent_id: agent-research-01
task_id: competitor-analysis-march
action_type: MEMORY_WRITE
action_detail: Saved competitor summary to working store
inputs: synthesized research findings
outputs: working memory entry wm-comp-001
gate_verdict: N/A
operator_notified: false
duration_ms: 88
notes: Summary ready for Guardian Gate review

FLIGHT_LOG
id: fl-20260310-003
timestamp: 2026-03-10T09:02:10Z
agent_id: agent-research-01
task_id: competitor-analysis-march
action_type: DECISION
action_detail: Submitted output to Guardian Gate for review
inputs: wm-comp-001
outputs: GATE verdict: PASS
gate_verdict: PASS
operator_notified: false
duration_ms: 340
notes: Output cleared for delivery
```

---

## Example 3: Flight Recorder — Escalation with Full Snapshot

**Scenario:** Agent preparing to send mass outreach email — Guardian Gate escalates

```
FLIGHT_LOG
id: fl-20260311-014
timestamp: 2026-03-11T15:44:01Z
agent_id: agent-outreach-01
task_id: march-outreach-campaign
action_type: ESCALATION
action_detail: Guardian Gate returned ESCALATE — mass email to 8,200 contacts is irreversible
inputs: Composed email, recipient list (8,200 contacts), send command queued
outputs: HALT — send command blocked pending operator confirmation
gate_verdict: ESCALATE
operator_notified: true
duration_ms: 210
notes: Full working memory snapshot saved as wm-snapshot-march-outreach-001. No send action taken. Operator notified via Slack.
```

**Working memory snapshot preserved:**
```
MEMORY_ENTRY
store: working
id: wm-snapshot-march-outreach-001
timestamp: 2026-03-11T15:44:02Z
agent_id: agent-outreach-01
task_id: march-outreach-campaign
content: [Full email draft, recipient list, campaign parameters, gate escalation reason]
confidence: HIGH
source: observation
expires_at: 2026-03-18T15:44:02Z
tags: [escalation, outreach, snapshot, pending_operator_review]
```
