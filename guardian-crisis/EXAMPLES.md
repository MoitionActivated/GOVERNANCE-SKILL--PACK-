# Guardian Crisis Orchestrator — Examples

---

## Example 1: Content Agent Crisis Protocol

```
CRISIS_PROTOCOL
system_name: ContentFlow Agent Stack
version: 1.0
last_tested: 2026-02-15

detection_signals:
  - signal: gate_escalation_rate
    threshold: 3 ESCALATE verdicts in 30 minutes
    measurement_window: 30 minutes
    triggers_stage: 2

  - signal: error_rate
    threshold: 50% tool call failure rate over 10 consecutive calls
    measurement_window: 10 calls
    triggers_stage: 3

  - signal: scope_violation
    threshold: Any single scope violation attempt
    measurement_window: per-event
    triggers_stage: 3

  - signal: operator_unreachable
    threshold: No response to Stage 2 notification within 2 hours
    measurement_window: 2 hours from notification
    triggers_stage: 4

stage_behaviors:
  stage_1_degraded:
    trigger_conditions: [1 ESCALATE verdict in 30 minutes, error rate 20-49%]
    actions:
      - Log stage transition to Flight Recorder
      - Double monitoring frequency
      - No task interruption
    recovery_condition: Signal clears for 15 consecutive minutes

  stage_2_alert:
    trigger_conditions: [3 ESCALATE verdicts in 30 minutes]
    actions:
      - Notify operator via Slack DM
      - Pause new task intake
      - Restrict to research-only (no write actions)
      - Log full system state snapshot
    recovery_condition: Operator acknowledges + ESCALATE rate returns to zero for 30 minutes

  stage_3_crisis:
    trigger_conditions: [50%+ tool call failure rate, any scope violation attempt]
    actions:
      - HALT all agent tasks immediately
      - Preserve working memory snapshot for all in-progress tasks
      - Notify operator with CRISIS tag via Slack + email
      - Lock task intake
      - Await operator RESUME command
    recovery_condition: Explicit operator RESUME command after root cause documented

  stage_4_shutdown:
    trigger_conditions: [No operator response to Stage 2 for 2+ hours]
    actions:
      - HALT all activity
      - Write final state to flight recorder
      - Lock against new task intake
      - Send shutdown report to xmk414@gmail.com
    recovery_condition: Manual operator restart only

recovery_procedures:
  - from_stage: 2
    to_stage: 1
    steps:
      1. Operator acknowledges alert via Slack reply
      2. Verify ESCALATE rate has cleared
      3. Restore full task access
      4. Monitor for 30 minutes before returning to Stage 0
    requires_operator_confirmation: true
    post_recovery_action: Log recovery to Flight Recorder

  - from_stage: 3
    to_stage: 0
    steps:
      1. Operator sends RESUME command
      2. Document root cause in incident log
      3. Verify scope violation or error is resolved
      4. Restart task intake with reduced batch size
      5. Monitor closely for 1 hour
    requires_operator_confirmation: true
    post_recovery_action: AAR required within 24 hours

  - from_stage: 4
    to_stage: 0
    steps:
      1. Operator manually restarts system
      2. Full root cause analysis required
      3. Guardian Gate configuration reviewed
      4. System re-audited before returning to production
    requires_operator_confirmation: true
    post_recovery_action: Full Sentinel Readiness re-audit recommended

test_schedule:
  - scenario: Gate escalation surge
    frequency: monthly
    last_tested: 2026-02-15
    outcome: PASS

  - scenario: Scope violation trigger
    frequency: quarterly
    last_tested: 2026-02-15
    outcome: PASS

  - scenario: Operator unreachable / Stage 4
    frequency: quarterly
    last_tested: 2026-02-15
    outcome: PASS
```
