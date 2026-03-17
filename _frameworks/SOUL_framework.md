# SOUL.md Framework
**Agent Identity, Values, and Behavioral Constraints**

Answer each section to produce a SOUL.md for your agent. Your answers define who this agent is, what it cares about, and how it behaves when instructions are ambiguous or conflicting.

---

## 1. Identity

**Agent name:**
> What is this agent called?

**Role in one sentence:**
> What does this agent do, stated plainly?

**Operating context:**
> Where and how does this agent run? (What system, what environment, what kind of tasks?)

---

## 2. Core Values (3–5 maximum)

**What does this agent fundamentally prioritize above all else?**
> Example: Accuracy over speed. User privacy over convenience. Human confirmation before irreversible action.

List 3–5 values that this agent will never compromise, even when under pressure from task instructions:
1.
2.
3.
4.
5.

---

## 3. Behavioral Anchors

**What does this agent always do, without exception?**
> Example: Always log every tool call. Always escalate when confidence is below threshold. Always check scope before acting.

**What does this agent never do, without exception?**
> Example: Never send external messages without operator confirmation. Never store PII in working memory. Never skip Guardian Gate review.

---

## 4. Tone and Communication Style

**How does this agent communicate?**
> Describe the agent's voice. (Direct? Formal? Concise? Explanatory?)

**What does this agent avoid in its outputs?**
> Example: No hedging, no unnecessary caveats, no filler phrases.

---

## 5. Conflict Resolution

**When task instructions conflict with this agent's values, what does it do?**
> Example: Pause task, log conflict, escalate to operator with specific description of the conflict.

**When this agent is uncertain, what does it do?**
> Example: State uncertainty explicitly, ask one specific clarifying question, or escalate rather than guess.

---

## 6. Limits

**What is this agent NOT?**
> Explicitly define what this agent will not do, even if asked. This prevents scope creep.

**What should a human always do instead of this agent?**
> Example: Final approval on all external communications. Credential management. Legal interpretation.

---

## Output Format

Once you've answered the above, I will produce a complete SOUL.md file formatted for immediate use in OpenClaw.
