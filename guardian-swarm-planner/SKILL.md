---
name: guardian-swarm-planner
description: >
  Design governed multi-agent architectures with clear authority boundaries, task delegation
  rules, and human oversight checkpoints. Use when building systems with more than one agent,
  when defining which agents can do what, or when you need a blueprint for a swarm that
  won't go off the rails. Trigger for any multi-agent coordination or orchestration planning task.
---

# Guardian Swarm Planner

Guardian Swarm Planner produces governed architecture blueprints for multi-agent systems. It defines authority, delegation, communication protocols, oversight checkpoints, and failure behavior before a single agent is deployed.

A swarm without a governance plan is a liability. This skill makes governance the first deliverable.

## What It Produces

- Agent roster with clearly defined roles and authority tiers
- Delegation map: who can assign tasks to whom
- Tool access matrix: which agent can use which tools
- Human-in-the-loop checkpoints: when humans must approve before agents proceed
- Failure mode definitions: what each agent does when it cannot complete a task
- Communication protocol: how agents report status and hand off work
- Escalation chain: who gets notified and in what order when things go wrong

## Authority Tiers

| Tier | Label | Description |
|------|-------|-------------|
| T1 | Orchestrator | Assigns tasks, monitors status, handles escalation routing |
| T2 | Specialist | Executes bounded tasks within defined scope |
| T3 | Sub-agent | Single-purpose execution, no delegation authority |
| T4 | Observer | Read-only access, monitoring and logging only |

## Core Planning Questions

Before producing a blueprint, establish:

1. What is the top-level mission of this swarm?
2. What are the discrete task types the swarm will handle?
3. Which tasks require human approval before execution?
4. Which tasks are irreversible and need explicit confirmation?
5. What external systems does the swarm touch?
6. What is the maximum autonomous action chain length before a human checkpoint?
7. What happens when an agent fails, times out, or produces low-confidence output?
8. Who is the human operator? What is their availability and escalation preference?

## Blueprint Format

```
SWARM_BLUEPRINT
mission: [top-level objective]
operator: [human owner]
max_autonomous_chain: [N steps before checkpoint]

agents:
  - id: [agent_id]
    role: [role name]
    tier: [T1-T4]
    tools: [list of permitted tools]
    can_delegate_to: [list of agent_ids, or NONE]
    human_checkpoint_required_for: [list of action types]
    failure_behavior: [RETRY | ESCALATE | HALT | FALLBACK_TO: agent_id]

delegation_rules:
  - [rule description]

communication_protocol:
  status_reporting: [frequency and format]
  handoff_format: [structure for passing work between agents]

human_checkpoints:
  - trigger: [condition]
    required_action: [what human must do]
    timeout_behavior: [what happens if no response in N minutes]

escalation_chain:
  1. [first contact]
  2. [second contact]
  3. [final fallback]
```

## Operating Rules

- No agent operates without a defined failure_behavior
- No T2 or below agent can delegate to a T1 agent
- Any action touching external systems, financial data, or user-facing output requires a human checkpoint unless explicitly pre-authorized
- Maximum autonomous chain length must be defined — no open-ended agent loops
- All swarm communication is logged — no silent agent-to-agent calls
- Blueprint must be reviewed and signed off by the human operator before deployment

## When to Trigger This Skill

- Planning any system with 2+ agents working together
- Designing an orchestrator + specialist agent pattern
- Setting up automated pipelines with branching logic
- Before deploying agents with tool access to external systems
- When asked "how should I structure my agents"
