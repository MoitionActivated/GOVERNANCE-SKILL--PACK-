# Guardian Swarm Planner — Examples

---

## Example 1: Content Production Swarm

**Mission:** Automated blog post production — research, write, review, publish

```
SWARM_BLUEPRINT
mission: Produce and publish one SEO blog post per day on assigned topics
operator: Kyle (xmk414)
max_autonomous_chain: 4 steps before checkpoint

agents:
  - id: research-agent
    role: Topic Researcher
    tier: T2
    tools: [web_search, read_url, save_to_workspace]
    can_delegate_to: NONE
    human_checkpoint_required_for: []
    failure_behavior: ESCALATE

  - id: writer-agent
    role: Content Writer
    tier: T2
    tools: [read_workspace, write_file]
    can_delegate_to: NONE
    human_checkpoint_required_for: []
    failure_behavior: RETRY

  - id: review-agent
    role: Guardian Gate Reviewer
    tier: T2
    tools: [read_workspace, guardian_gate]
    can_delegate_to: NONE
    human_checkpoint_required_for: [ESCALATE_verdict]
    failure_behavior: ESCALATE

  - id: publish-agent
    role: Publisher
    tier: T2
    tools: [cms_api, schedule_post]
    can_delegate_to: NONE
    human_checkpoint_required_for: [publish_action]
    failure_behavior: HALT

  - id: orchestrator
    role: Content Orchestrator
    tier: T1
    tools: [assign_task, read_status, notify_operator]
    can_delegate_to: [research-agent, writer-agent, review-agent, publish-agent]
    human_checkpoint_required_for: [swarm_failure, publish_confirmation]
    failure_behavior: ESCALATE

delegation_rules:
  - Orchestrator assigns tasks in sequence: research → write → review → publish
  - No agent skips the review step
  - Publish agent waits for explicit operator confirmation before any live publish action

human_checkpoints:
  - trigger: review-agent returns ESCALATE verdict
    required_action: Operator reviews flagged content and approves or rejects
    timeout_behavior: HALT publish, retain draft for 24 hours

  - trigger: publish-agent ready to publish
    required_action: Operator confirms publish
    timeout_behavior: Schedule deferred by 24 hours, notify operator again

escalation_chain:
  1. Operator Slack DM (xmk414)
  2. Email (xmk414@gmail.com)
  3. HALT all swarm activity
```

---

## Example 2: Lead Qualification Swarm

**Mission:** Inbound lead scoring, enrichment, and CRM routing

```
SWARM_BLUEPRINT
mission: Score and route inbound leads to correct CRM pipeline stage within 5 minutes of submission
operator: Kyle (xmk414)
max_autonomous_chain: 3 steps before checkpoint

agents:
  - id: intake-agent
    role: Lead Intake
    tier: T3
    tools: [read_form_submission, write_to_queue]
    can_delegate_to: NONE
    human_checkpoint_required_for: []
    failure_behavior: RETRY

  - id: enrichment-agent
    role: Data Enricher
    tier: T2
    tools: [web_search, clearbit_api, write_to_workspace]
    can_delegate_to: NONE
    human_checkpoint_required_for: []
    failure_behavior: FALLBACK_TO: scoring-agent

  - id: scoring-agent
    role: Lead Scorer
    tier: T2
    tools: [read_workspace, scoring_model, write_score]
    can_delegate_to: NONE
    human_checkpoint_required_for: [score_under_threshold]
    failure_behavior: ESCALATE

  - id: routing-agent
    role: CRM Router
    tier: T2
    tools: [crm_api, assign_pipeline_stage, send_notification]
    can_delegate_to: NONE
    human_checkpoint_required_for: [enterprise_tier_lead]
    failure_behavior: HALT

  - id: orchestrator
    role: Lead Orchestrator
    tier: T1
    tools: [assign_task, read_status, notify_operator]
    can_delegate_to: [intake-agent, enrichment-agent, scoring-agent, routing-agent]
    human_checkpoint_required_for: [swarm_failure]
    failure_behavior: ESCALATE

delegation_rules:
  - Enrichment failure does not block scoring — scorer uses raw intake data as fallback
  - Enterprise leads (score > 85) require human review before CRM routing
  - No lead data is written to external CRM until scoring is complete

human_checkpoints:
  - trigger: Lead score > 85 (enterprise tier threshold)
    required_action: Operator reviews and confirms routing to enterprise pipeline
    timeout_behavior: Lead held in staging queue for 1 hour, then auto-routed to general pipeline

escalation_chain:
  1. Slack alert (xmk414)
  2. Email notification
  3. Lead held in queue indefinitely
```
