# Guardian Governance Pack
**Governed, Auditable, Compliance-Ready AgentOps for OpenClaw**

A complete governance layer for any agent stack. Seven skills that cover every critical failure mode in autonomous AI systems — from output review to crisis handling to post-incident learning.

Built by [XMK414](https://github.com/MotionActivated) as the operational layer that precedes [Sentinel Protocol](https://github.com/MotionActivated) enterprise deployment.

---

## Skills

| Skill | Purpose | Risk Tier |
|-------|---------|-----------|
| [Guardian Gate](./guardian-gate/) | Review every agent output before it leaves the system | All |
| [Guardian Swarm Planner](./guardian-swarm-planner/) | Design governed multi-agent architectures with clear authority boundaries | Medium–High |
| [Guardian Memory & Flight Recorder](./guardian-memory/) | Structure persistent memory and tamper-evident audit logging | All |
| [Guardian Policy & Oversight Map](./guardian-policy/) | Map your stack to governance, compliance, and human-in-the-loop requirements | High |
| [Sentinel Readiness Blueprint](./sentinel-readiness/) | Audit your agent stack for security and governance gaps | High |
| [Guardian Crisis Orchestrator](./guardian-crisis/) | Design safe, encoded failure modes for autonomous agent systems | High |
| [Guardian AAR Engine](./guardian-aar/) | Convert every incident into structured, actionable learning | All |

---

## Frameworks

The `_frameworks/` directory contains guided operator templates for the support files each skill requires:

- `SOUL_framework.md` — Agent identity, values, and behavioral constraints
- `sol_framework.md` — Operating limits, escalation thresholds, and decision bounds
- `agent_framework.md` — Capability declarations and tool access definitions
- `brief_framework.md` — Mission context and task scoping
- `MyHuman_framework.md` — Human-in-the-loop configuration and override protocols
- `memory_framework.md` — Persistent memory structure and retention policy
- `heartbeat_cron_framework.md` — Nightly self-improvement and health check cron

---

## Build Status

| Skill | SKILL.md | EXAMPLES.md | Status |
|-------|----------|-------------|--------|
| Guardian Gate | ✅ | ✅ | Live |
| Guardian Swarm Planner | ✅ | ✅ | Live |
| Guardian Memory | ✅ | ✅ | Live |
| Guardian Policy | ✅ | ✅ | Live |
| Sentinel Readiness | ✅ | ✅ | Live |
| Guardian Crisis | ✅ | ✅ | Live |
| Guardian AAR Engine | ✅ | ✅ | Live |

---

## Installation

Each skill is a standalone OpenClaw-compatible directory. Install the full pack or individual skills:

```bash
# Full pack
git clone https://github.com/MotionActivated/GOVERNANCE-SKILL--PACK

# Individual skill (copy target folder to your OpenClaw skills directory)
cp -r GOVERNANCE-SKILL--PACK/guardian-gate ~/.openclaw/skills/
```

---

## License

MIT — free to use, modify, and distribute. Attribution appreciated.

Built on the [AHL Protocol](https://github.com/MotionActivated) — Agent Handshake Language for structured AI-to-AI coordination.
