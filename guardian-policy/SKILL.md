---
name: guardian-policy
description: >
  Map your agent stack to governance, compliance, and human-in-the-loop requirements.
  Use when you need to document who is responsible for what in an AI system, when a client
  or stakeholder needs to understand your oversight model, or when preparing for compliance
  review. Produces a structured Policy & Oversight Map readable by engineers, legal, and ops.
---

# Guardian Policy & Oversight Map

Guardian Policy produces a structured document that answers the question every serious buyer, partner, or regulator will eventually ask: "Who is responsible for what, and where do humans stay in the loop?"

It maps your agent stack to clear governance policies, accountability assignments, and oversight checkpoints — in language that engineers, legal, and compliance can all read.

## What It Produces

- Accountability matrix: who owns each agent's behavior
- Human-in-the-loop map: where humans are required before agents proceed
- Policy inventory: what rules govern the system
- Data handling declaration: what data agents access, store, and transmit
- Incident response ownership: who handles what when something goes wrong
- Compliance mapping: how the system addresses applicable frameworks

## Core Policy Domains

**1. Authorization Policy**
What agents are allowed to do, by whom they were authorized, and what they are explicitly prohibited from doing without human approval.

**2. Data Policy**
What data agents can access, how long they retain it, who can view it, and what cannot be stored under any circumstance.

**3. Oversight Policy**
Which actions require human review before execution, which actions must be logged and reported, and what the review cadence is.

**4. Escalation Policy**
What triggers an escalation, who receives it, in what format, and what the timeout behavior is if no response is received.

**5. Incident Policy**
How incidents are classified, who owns response for each class, what the communication chain is, and what constitutes resolution.

## Policy Map Format

```
POLICY_MAP
system_name: [name of the agent system]
owner: [human responsible for the system]
version: [version number]
last_reviewed: [date]

authorization_policy:
  authorized_by: [who approved this system]
  permitted_actions: [list]
  prohibited_without_approval: [list]
  approval_required_from: [role or person]

data_policy:
  data_accessed: [types of data the system touches]
  retention_period: [how long data is kept]
  storage_location: [where data lives]
  prohibited_storage: [what cannot be stored]
  access_controls: [who can read/write]

oversight_policy:
  human_review_required_for: [list of action types]
  logging_required_for: [list — default: all actions]
  review_cadence: [how often a human reviews system behavior]
  audit_log_retention: [duration]

escalation_policy:
  triggers: [list of conditions that require escalation]
  escalation_chain: [ordered list of contacts]
  escalation_format: [how the notification is delivered]
  timeout_behavior: [what happens if no response in N time]

incident_policy:
  incident_classes:
    - class: P1
      definition: [what qualifies]
      owner: [who responds]
      response_sla: [target time]
    - class: P2
      definition: [what qualifies]
      owner: [who responds]
      response_sla: [target time]
    - class: P3
      definition: [what qualifies]
      owner: [who responds]
      response_sla: [target time]

compliance_mapping:
  applicable_frameworks: [list — e.g., EU AI Act, SOC 2, GDPR, DORA]
  controls_in_place: [list]
  gaps_identified: [list, if any]
  remediation_plan: [if gaps exist]
```

## When to Trigger This Skill

- Before sharing your agent system with any external party
- When onboarding an enterprise client who will ask about AI governance
- During security or compliance review
- When building a system that touches regulated data (financial, health, legal)
- When asked "how do I document my AI system's governance"
