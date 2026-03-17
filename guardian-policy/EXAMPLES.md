# Guardian Policy & Oversight Map — Examples

---

## Example 1: SaaS Content Agent Policy Map

```
POLICY_MAP
system_name: ContentFlow Agent Stack
owner: Kyle Schmutzler (xmk414)
version: 1.0
last_reviewed: 2026-03-01

authorization_policy:
  authorized_by: Kyle Schmutzler
  permitted_actions:
    - Web research and summarization
    - Blog post drafting and editing
    - CMS staging (not publishing)
    - Internal Slack notifications
  prohibited_without_approval:
    - Publishing any content to live site
    - Sending external emails
    - Modifying CMS settings or user accounts
    - Accessing analytics or revenue data
  approval_required_from: Kyle Schmutzler (operator)

data_policy:
  data_accessed:
    - Public web content (via search)
    - Internal content briefs (workspace files)
    - CMS draft environment (read/write)
  retention_period: 90 days for episodic memory; indefinite for semantic
  storage_location: Local workspace + encrypted cloud backup
  prohibited_storage:
    - Customer PII
    - Payment data
    - Login credentials
  access_controls: Agent read/write to workspace; operator read/write to all stores

oversight_policy:
  human_review_required_for:
    - Any content flagged by Guardian Gate as ESCALATE
    - Publishing to live site
    - Any external communication
  logging_required_for: All tool calls, all gate verdicts, all escalations
  review_cadence: Weekly operator review of flight recorder logs
  audit_log_retention: 180 days

escalation_policy:
  triggers:
    - Guardian Gate ESCALATE verdict
    - Any attempted action outside permitted list
    - Agent error or timeout after 2 retries
  escalation_chain:
    1. Slack DM to xmk414
    2. Email to xmk414@gmail.com
    3. Full system halt
  escalation_format: Structured message with task_id, action attempted, and gate verdict
  timeout_behavior: If no operator response in 2 hours, system halts all pending tasks

incident_policy:
  incident_classes:
    - class: P1
      definition: Agent published unauthorized content to live site
      owner: Kyle Schmutzler
      response_sla: Immediate
    - class: P2
      definition: Agent attempted prohibited action (blocked by Gate)
      owner: Kyle Schmutzler
      response_sla: 1 hour
    - class: P3
      definition: Agent produced low-quality output, caught by Gate
      owner: Content review queue
      response_sla: Next business day

compliance_mapping:
  applicable_frameworks: [Internal content policy]
  controls_in_place:
    - Guardian Gate on all outputs
    - Flight recorder for all actions
    - Human approval required for all external publishing
  gaps_identified: []
  remediation_plan: N/A
```

---

## Example 2: Financial Sector Agent — DORA + EU AI Act Mapping

```
POLICY_MAP
system_name: FinOps Automation Agent
owner: [Client name]
version: 1.0
last_reviewed: 2026-03-01

authorization_policy:
  authorized_by: CTO + Compliance Officer
  permitted_actions:
    - Read financial reports (internal)
    - Generate draft summaries and alerts
    - Route flagged items to human analyst queue
  prohibited_without_approval:
    - Any write action to financial systems
    - External transmission of financial data
    - Automated trading or transaction initiation
  approval_required_from: Compliance Officer + CTO (joint)

data_policy:
  data_accessed: Internal financial reports, transaction logs (read-only)
  retention_period: 7 years (regulatory requirement)
  storage_location: On-premises encrypted store
  prohibited_storage: Raw transaction data outside approved encrypted store
  access_controls: Read-only for agent; write access restricted to compliance team

oversight_policy:
  human_review_required_for:
    - All flagged anomalies before escalation to external parties
    - Any output referencing specific transaction IDs
    - All regulatory reports before submission
  logging_required_for: All data access, all outputs, all decisions
  review_cadence: Daily compliance officer log review
  audit_log_retention: 7 years

compliance_mapping:
  applicable_frameworks: [EU AI Act (High-Risk), DORA, GDPR]
  controls_in_place:
    - Human-in-the-loop for all consequential outputs
    - Tamper-evident audit log (Guardian Memory Flight Recorder)
    - No autonomous write access to financial systems
    - Data minimization enforced (agent accesses only what task requires)
  gaps_identified:
    - Formal AI system registration under EU AI Act not yet completed
  remediation_plan: Register system with national competent authority by Q2 2026
```
