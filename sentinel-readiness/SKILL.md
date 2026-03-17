---
name: sentinel-readiness
description: >
  Audit your agent stack for security and governance gaps. Use when you need to know
  exactly where your system is exposed before a client, partner, or regulator finds it.
  Produces a structured readiness report with findings, severity ratings, and remediation
  steps. Trigger before any external deployment, enterprise sale, or security review.
---

# Sentinel Readiness Blueprint

Sentinel Readiness is a structured security and governance audit for autonomous agent systems. It evaluates your stack across six domains, rates every finding by severity, and produces a remediation roadmap.

It answers the question: "Where am I exposed right now, and what do I fix first?"

## Audit Domains

**Domain 1: Identity & Authentication**
How does each agent prove who it is? Are credentials scoped, rotated, and stored securely? Is there any standing access that should be JIT-scoped?

**Domain 2: Tool & API Access Controls**
Which tools can each agent call? Is access limited to what the agent actually needs? Are there tools accessible to agents that should require human confirmation?

**Domain 3: Data Handling & Leakage**
What data flows through the system? Is sensitive data isolated? Can an agent be prompted into exfiltrating data it shouldn't have access to?

**Domain 4: Prompt Injection & Input Validation**
Is the system vulnerable to prompt injection via untrusted inputs (web content, user messages, external data)? Are inputs sanitized before they reach agent context?

**Domain 5: Escalation & Human Oversight**
Are there clear human checkpoints before irreversible actions? Can the system be halted? Is there a reliable escalation path that doesn't depend on the agent itself?

**Domain 6: Audit & Observability**
Is every action logged? Are logs tamper-evident? Can you replay what an agent did and why? Is there alerting for anomalous behavior?

## Severity Ratings

| Severity | Label | Definition |
|----------|-------|------------|
| S1 | Critical | Exploitable now, could cause immediate data loss, unauthorized action, or system compromise |
| S2 | High | Significant exposure with clear remediation path — fix before any external deployment |
| S3 | Medium | Real risk, lower immediate exploitability — fix within 30 days |
| S4 | Low | Best practice gap — fix within 90 days |

## Readiness Report Format

```
SENTINEL_READINESS_REPORT
system_name: [name]
audited_by: [agent or operator]
audit_date: [ISO date]
overall_rating: [READY | CONDITIONAL | NOT_READY]

summary:
  critical_findings: [count]
  high_findings: [count]
  medium_findings: [count]
  low_findings: [count]
  ready_for_external_deployment: [true | false]

findings:
  - id: [finding_id]
    domain: [domain name]
    severity: [S1-S4]
    title: [short title]
    description: [what the issue is]
    evidence: [what was observed]
    remediation: [specific steps to fix]
    effort: [LOW | MEDIUM | HIGH]
    priority_rank: [1 = fix first]

remediation_roadmap:
  immediate: [S1 findings — fix before any deployment]
  short_term: [S2 findings — fix within 2 weeks]
  medium_term: [S3 findings — fix within 30 days]
  long_term: [S4 findings — fix within 90 days]
```

## Overall Rating Definitions

**READY:** No S1 or S2 findings. System is suitable for external deployment with standard monitoring.

**CONDITIONAL:** No S1 findings. S2 findings present — system may be deployed internally but not to external parties until S2 items are resolved.

**NOT_READY:** One or more S1 findings present. System must not be deployed externally until critical issues are resolved.

## When to Trigger This Skill

- Before onboarding an enterprise client
- Before connecting agents to external APIs or production systems
- When asked "is my agent system secure"
- During any security or compliance review
- After adding new tools or capabilities to an existing agent
- As a quarterly health check for deployed agent systems
