# heartbeat_cron Framework
**Nightly Self-Improvement and System Health Check**

The heartbeat cron runs on a schedule to keep your agent stack healthy, current, and improving. Answer each section to configure your nightly cron behavior.

---

## 1. Schedule

**When should the cron run?**
> Default: Nightly at 2:00 AM operator local time (low-traffic window)

Cron schedule (crontab format): `0 2 * * *`
Timezone: ___

---

## 2. Health Checks

**What should the cron verify each night?**

Check all that apply and add your own:

- [ ] Flight Recorder integrity (verify hash chain is unbroken)
- [ ] Memory store sizes (alert if episodic store exceeds threshold)
- [ ] Working memory cleanup (purge any orphaned working memory from incomplete sessions)
- [ ] API key validity (verify credentials are not expired or rotated without update)
- [ ] Tool availability (ping each configured tool endpoint)
- [ ] Guardian Gate response time (benchmark gate review speed)
- [ ] Agent configuration integrity (verify SOUL.md + sol.md files are unchanged from last check)
- [ ] Custom: ___

---

## 3. Self-Improvement Actions

**What should the cron do to improve the system over time?**

- [ ] Review last 24 hours of Flight Recorder entries — flag any anomalies for operator morning briefing
- [ ] Check for new AAR action items due within 48 hours — notify operator
- [ ] Analyze Guardian Gate FIX rate — if above threshold, flag for review
- [ ] Promote high-confidence working memory entries that were not yet promoted
- [ ] Run a lightweight Sentinel Readiness check on any newly added tools
- [ ] Custom: ___

---

## 4. Operator Morning Briefing

**What summary should the cron produce each morning?**

Include in briefing:
- [ ] Tasks completed in last 24 hours (count + status distribution)
- [ ] Guardian Gate verdicts (PASS / FIX / ESCALATE counts)
- [ ] Any crisis stage transitions
- [ ] Open AAR action items
- [ ] System health check results
- [ ] Anything requiring operator attention today

**Delivery method:**
- [ ] Slack DM
- [ ] Email
- [ ] Write to workspace file for manual review

---

## 5. Failure Behavior

**What happens if the cron itself fails?**

- [ ] Log failure to Flight Recorder
- [ ] Notify operator immediately
- [ ] Retry once before alerting
- [ ] Skip and retry next scheduled run

---

## Output Format

Once you've answered the above, I will produce a complete heartbeat_cron configuration file formatted for your environment.
