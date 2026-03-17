---
name: guardian-crisis
description: >
  Design safe, encoded failure modes for autonomous agent systems. Use when you need to
  define exactly what your agents do when things go wrong — not "hopefully they stop" but
  actual encoded behavior: detection signals, degradation stages, and recovery conditions.
  Trigger when designing agent failure handling, incident response protocols, or resilience architecture.
---

# Guardian Crisis Orchestrator

Guardian Crisis turns vague "it'll stop if something goes wrong" assumptions into concrete, tested, documented failure behavior.

For every agent system, there are three questions that must have explicit answers before deployment:
1. How does the system detect that something is wrong?
2. What does it do next, in exactly what sequence?
3. How does it recover?

This skill answers all three.

## Crisis Stages

| Stage | Name | Meaning |
|-------|------|---------|
| 0 | Normal | System operating within expected parameters |
| 1 | Degraded | One or more signals outside normal range — increased monitoring, no action change |
| 2 | Alert | Anomaly confirmed — human notified, system continues with restrictions |
| 3 | Crisis | Critical threshold breached — system halts non-essential tasks, awaits operator |
| 4 | Shutdown | Irrecoverable state or no operator response — full halt, state preserved |

## Detection Signal Types

| Signal | Description |
|--------|-------------|
| `error_rate` | Tool call or task failure rate above threshold |
| `gate_escalation_rate` | Guardian Gate ESCALATE verdicts above normal baseline |
| `response_timeout` | Agent not responding within expected window |
| `scope_violation` | Agent attempted action outside its permitted scope |
| `data_anomaly` | Unexpected data shape, volume, or source detected |
| `operator_unreachable` | Escalation sent, no response within timeout window |
| `resource_exhaustion` | Token, API, or compute limits approaching critical threshold |

## Crisis Protocol Format

```
CRISIS_PROTOCOL
system_name: [name]
version: [version]
last_tested: [date]

detection_signals:
  - signal: [signal_type]
    threshold: [value that triggers stage transition]
    measurement_window: [time window for measurement]
    triggers_stage: [1-4]

stage_behaviors:
  stage_1_degraded:
    trigger_conditions: [list of signals]
    actions:
      - Increase monitoring frequency
      - Log stage transition to Flight Recorder
      - No task interruption
    recovery_condition: [what returns system to Stage 0]

  stage_2_alert:
    trigger_conditions: [list of signals]
    actions:
      - Notify operator via [channel]
      - Restrict agent to read-only operations
      - Pause new task intake
      - Log full system state snapshot
    recovery_condition: [operator acknowledges + signal clears]

  stage_3_crisis:
    trigger_conditions: [list of signals]
    actions:
      - HALT all non-essential agent tasks
      - Complete or safely abort in-progress irreversible actions
      - Preserve full working memory snapshot
      - Notify operator with CRISIS classification
      - Await explicit operator instruction before resuming
    recovery_condition: [operator explicit RESUME command + root cause documented]

  stage_4_shutdown:
    trigger_conditions: [list of signals]
    actions:
      - HALT all agent activity immediately
      - Write final state to tamper-evident log
      - Preserve all memory stores
      - Lock system against new task intake
      - Send final shutdown report to operator
    recovery_condition: [manual operator restart after root cause resolved]

recovery_procedures:
  - from_stage: [1-4]
    to_stage: [0 or previous]
    steps: [ordered list of recovery actions]
    requires_operator_confirmation: [true | false]
    post_recovery_action: [AAR required? | monitoring period?]

test_schedule:
  - scenario: [crisis scenario name]
    frequency: [monthly | quarterly]
    last_tested: [date]
    outcome: [PASS | FAIL | NOT_YET_TESTED]
```

## Operating Rules

- Crisis protocols are tested before deployment, not after an incident
- Stage 4 requires manual operator restart — no automatic recovery from full shutdown
- Any irreversible action in progress during Stage 3 must complete before halt, not abort mid-execution
- All stage transitions are logged with timestamp, trigger signal, and system state
- Recovery from Stage 3 or 4 requires a documented root cause before RESUME is issued

## When to Trigger This Skill

- Designing any agent system that will run autonomously without constant human monitoring
- Before deploying agents to production environments
- When asked "what happens if my agent breaks"
- When building resilience or fault-tolerance into an agent architecture
- As part of Sentinel Readiness remediation (Domain 5)
