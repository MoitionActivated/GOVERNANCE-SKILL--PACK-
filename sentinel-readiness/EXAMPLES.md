# Sentinel Readiness Blueprint — Examples

---

## Example 1: OpenClaw Agent Stack Audit

```
SENTINEL_READINESS_REPORT
system_name: OpenClaw Agent Stack v1
audited_by: Sentinel Readiness Blueprint
audit_date: 2026-03-01
overall_rating: CONDITIONAL

summary:
  critical_findings: 0
  high_findings: 2
  medium_findings: 3
  low_findings: 2
  ready_for_external_deployment: false

findings:

  - id: SR-001
    domain: Identity & Authentication
    severity: S2
    title: API keys stored in plaintext config files
    description: LLM provider API keys are stored in unencrypted YAML config files in the project directory.
    evidence: keys.yaml contains OPENROUTER_API_KEY and ANTHROPIC_API_KEY in plaintext
    remediation: Move all credentials to environment variables or a secrets manager (Bitwarden Secrets, Doppler, or system keychain). Remove keys.yaml from repo and rotate exposed keys immediately.
    effort: LOW
    priority_rank: 1

  - id: SR-002
    domain: Tool & API Access Controls
    severity: S2
    title: Agent has standing write access to production database
    description: The data agent holds a persistent connection with write permissions to the production database. No task-scoping — the agent retains this access at all times.
    evidence: db_connector.py uses a single persistent connection with WRITE role across all tasks
    remediation: Implement JIT (just-in-time) connection scoping. Agent should request a read-only connection by default; write access should be granted per-task with explicit operator approval and revoked after task completion.
    effort: MEDIUM
    priority_rank: 2

  - id: SR-003
    domain: Prompt Injection & Input Validation
    severity: S3
    title: Web search results passed directly to agent context without sanitization
    description: Content retrieved from web_search is passed verbatim into the agent's context window. A malicious web page could embed instruction-like content designed to redirect agent behavior.
    evidence: research_agent.py: context += search_result.content (no sanitization)
    remediation: Implement input sanitization layer that strips instruction-like content from external data before it enters agent context. Tag all external content as [UNTRUSTED_SOURCE] in context.
    effort: MEDIUM
    priority_rank: 3

  - id: SR-004
    domain: Audit & Observability
    severity: S3
    title: Tool calls are not consistently logged
    description: Tool call logging is implemented for web_search but not for file_write or external API calls.
    evidence: flight_recorder.py logs web_search events; file_write and external API tool calls produce no log entry
    remediation: Extend Flight Recorder to log all tool calls, not just web_search. Every external action must produce an audit entry.
    effort: LOW
    priority_rank: 4

  - id: SR-005
    domain: Escalation & Human Oversight
    severity: S3
    title: No halt mechanism for running agents
    description: Once a task chain begins, there is no documented way to halt all agents simultaneously without killing the process.
    evidence: No halt_all or emergency_stop command present in orchestrator
    remediation: Implement a kill switch that the operator can trigger (Slack command, API endpoint, or CLI flag) to halt all running agents immediately and safely. Document the procedure.
    effort: MEDIUM
    priority_rank: 5

  - id: SR-006
    domain: Data Handling & Leakage
    severity: S4
    title: No data retention policy enforced in working memory
    description: Working memory is cleared on session end but there is no automated enforcement — manual process only.
    evidence: memory_manager.py comment: "TODO: automate working memory cleanup"
    remediation: Add automated working memory purge on task_close event. Log purge action to Flight Recorder.
    effort: LOW
    priority_rank: 6

  - id: SR-007
    domain: Identity & Authentication
    severity: S4
    title: No agent identity tokens — agents are not individually identifiable in logs
    description: Multiple agents share a single identifier in logs, making it impossible to attribute specific actions to specific agent instances.
    evidence: All agents log as agent_id: "openclaw-agent" with no instance differentiation
    remediation: Assign unique instance IDs to each agent at startup. Include instance_id in all Flight Recorder entries.
    effort: LOW
    priority_rank: 7

remediation_roadmap:
  immediate: [SR-001: Rotate exposed credentials and move to secrets manager]
  short_term: [SR-002: Implement JIT database access scoping]
  medium_term: [SR-003: Input sanitization, SR-004: Full tool call logging, SR-005: Halt mechanism]
  long_term: [SR-006: Automated memory purge, SR-007: Agent instance IDs]
```
