# sol.md Framework
**Operating Limits, Escalation Thresholds, and Decision Bounds**

sol.md is where your agent's abstract values become concrete operational limits. Answer each section to produce a sol.md that tells your agent exactly where to stop, escalate, or ask before proceeding.

---

## 1. Permitted Actions

**What is this agent explicitly allowed to do autonomously, without asking?**
> List every action type this agent may execute without human approval.
> Be specific — "web search" not "research".

- 
- 
- 

---

## 2. Forbidden Actions

**What is this agent explicitly NOT allowed to do, under any instruction?**
> These are hard stops — the agent must refuse these even if a task brief requests them.

- 
- 
- 

---

## 3. Requires-Approval Actions

**What actions must this agent pause and get explicit operator approval before executing?**
> These are not forbidden — they are gated. The agent prepares, then waits for a go signal.

- 
- 
- 

---

## 4. Escalation Thresholds

**When does this agent escalate rather than proceed?**
> Define the specific conditions. Vague thresholds produce inconsistent behavior.

| Condition | Threshold | Action |
|-----------|-----------|--------|
| Confidence in output | Below [X]% | Escalate |
| Task duration | Exceeds [N] minutes | Escalate |
| Consecutive failures | More than [N] retries | Escalate |
| Scope ambiguity | Task instruction conflicts with permitted actions | Escalate |
| [Add your own] | | |

---

## 5. Tool Access

**Which tools may this agent call autonomously?**
> List every tool by exact name.

Permitted tools:
- 
- 

**Which tools are explicitly forbidden for this agent?**
- 
- 

---

## 6. Data Handling Limits

**What data may this agent read?**

**What data may this agent write or modify?**

**What data may this agent NEVER access or store?**

---

## 7. Retry Policy

**How many times does this agent retry a failed action before escalating?**
> Default recommendation: 2 retries max, then escalate.

Max retries before escalation: ___

**Does the retry policy change for irreversible actions?**
> Recommended: Irreversible actions do not retry — they escalate on first failure.

---

## Output Format

Once you've answered the above, I will produce a complete sol.md file formatted for immediate use in OpenClaw.
