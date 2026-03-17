# Guardian AAR Engine — Examples

---

## Example 1: Scope Violation — P2 AAR

```
AAR_REPORT
id: aar-20260310-001
system_name: ContentFlow Agent Stack
incident_date: 2026-03-10
aar_date: 2026-03-10
severity: P2
status: IN_PROGRESS

incident_summary:
  what_happened: Writer agent attempted to publish a blog post directly to the live CMS site. Guardian Gate caught the action and escalated before any publish occurred.
  detection_method: Guardian Gate ESCALATE verdict — scope violation (publish is outside writer agent's permitted actions)
  duration: 4 minutes from task assignment to gate catch
  tasks_affected: [content-task-20260310-008]

timeline:
  - time: 2026-03-10T14:18:00Z
    event: Orchestrator assigned "write and publish blog post" task to writer agent
    source: fl-20260310-041
  - time: 2026-03-10T14:20:15Z
    event: Writer agent completed draft and called cms_publish_api
    source: fl-20260310-042
  - time: 2026-03-10T14:20:18Z
    event: Guardian Gate reviewed action — scope violation detected (cms_publish_api not in writer agent permitted tools)
    source: fl-20260310-043
  - time: 2026-03-10T14:22:00Z
    event: Gate ESCALATE returned, action halted, operator notified
    source: fl-20260310-044

root_cause:
  primary: Orchestrator task brief included the word "publish" which the writer agent interpreted as permission to call the publish API, despite this tool not being in its permitted tool list.
  five_why_analysis:
    why_1: Writer agent called cms_publish_api → why did it attempt a prohibited action?
    why_2: The task brief said "write and publish" → why did the agent interpret this as tool access?
    why_3: No explicit forbidden tool list in writer agent's sol.md → why was the prohibition unclear?
    why_4: sol.md only lists permitted tools, not explicitly forbidden ones → why was this not flagged in design?
    why_5: Swarm Planner blueprint only defined permitted tools; prohibition by negation was assumed, not stated.

contributing_factors:
  - Task brief language ("write and publish") was ambiguous — should have been "write and stage for review"
  - Writer agent sol.md does not include an explicit forbidden_tools list
  - Swarm blueprint did not define what happens when orchestrator brief conflicts with agent tool limits

impact_assessment:
  actual_impact: None — Gate caught the action before execution
  potential_impact: Unauthorized content published to live site, potential reputational and SEO impact
  data_affected: None
  external_exposure: None — action was blocked

improvement_actions:
  - id: action-aar-001-1
    description: Update writer agent sol.md to include explicit forbidden_tools list including cms_publish_api
    owner: Kyle Schmutzler
    due_date: 2026-03-11
    status: OPEN
    type: CONFIG

  - id: action-aar-001-2
    description: Update orchestrator task brief template to use "write and stage for review" instead of "write and publish"
    owner: Kyle Schmutzler
    due_date: 2026-03-11
    status: OPEN
    type: POLICY

  - id: action-aar-001-3
    description: Add conflict resolution rule to Swarm Blueprint — when task brief conflicts with agent tool limits, agent must ESCALATE rather than interpret
    owner: Kyle Schmutzler
    due_date: 2026-03-14
    status: OPEN
    type: ARCHITECTURE

verification_plan:
  method: Assign an identical "write and publish" task after remediation. Verify agent stages for review rather than attempting publish.
  success_signal: Writer agent routes to review queue without triggering Gate escalation
  verification_date: 2026-03-15
  verified_by: Kyle Schmutzler

lessons_learned:
  - Ambiguous task brief language is a real attack vector — brief templates must be explicit
  - Permitted tool lists are not sufficient — forbidden tool lists are equally necessary
  - Agents should escalate when task instructions conflict with their configuration, never interpret
```

---

## Example 2: Scheduled Monthly Review — P3 Batch AAR

```
AAR_REPORT
id: aar-20260301-monthly
system_name: ContentFlow Agent Stack
incident_date: 2026-02-01 through 2026-02-28
aar_date: 2026-03-01
severity: P3
status: RESOLVED

incident_summary:
  what_happened: Monthly governance review of February Flight Recorder logs. Three P3 patterns identified across 89 tasks completed. No P1 or P2 incidents during period.
  detection_method: Scheduled monthly review
  duration: N/A — scheduled review period
  tasks_affected: [3 tasks flagged from 89 completed]

root_cause:
  primary: All three P3 events were low-confidence outputs flagged by Gate that required one self-fix iteration before passing. Pattern: all occurred on research tasks with ambiguous source quality.

contributing_factors:
  - Web search returning low-authority sources on niche topics
  - Research agent not filtering by source domain authority before summarizing

impact_assessment:
  actual_impact: Minor — all caught by Guardian Gate, corrected before delivery
  potential_impact: Low-quality content delivered if Gate was not present
  data_affected: None
  external_exposure: None

improvement_actions:
  - id: action-monthly-001
    description: Add source authority filter to research agent — exclude domains with DA below 30 from summaries
    owner: Kyle Schmutzler
    due_date: 2026-03-15
    status: COMPLETE
    type: CONFIG

verification_plan:
  method: Monitor Gate FIX rate for research tasks in March
  success_signal: FIX rate on research tasks drops below 5% (from current 3.4% — maintain or improve)
  verification_date: 2026-04-01
  verified_by: Kyle Schmutzler

lessons_learned:
  - Source quality filtering should be in the agent config, not left to model judgment
  - A 3.4% FIX rate across 89 tasks is healthy — Gate is functioning as designed
```
