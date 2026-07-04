---
name: "reliability-audit"
description: "Audit disaster recovery plans, backup strategies, and system resilience to failures"
version: 1.0.0
author: Hermes Agent
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [reliability, disaster-recovery, backup, incident-response, resilience]
    category: safety-auditing
---

# Reliability Audit Skill

Systematically audit disaster recovery capabilities, backup strategies, and failure recovery procedures.

## When This Skill Activates

Use this skill when the user:
- Asks "What's our disaster recovery plan?"
- Wants to test backup restoration
- Asks about RTO/RPO (recovery time/point objectives)
- Needs incident response runbooks
- Wants to audit system resilience to failures

## Key Concepts

**RTO (Recovery Time Objective):** How quickly must the system be back online? (e.g., 4 hours)
**RPO (Recovery Point Objective):** How much data loss is acceptable? (e.g., last 15 minutes of transactions)

### RTO/RPO Examples

| System | RTO | RPO |
|--------|-----|-----|
| E-commerce checkout | 30 min | 5 min (current transactions) |
| Blog/CMS | 4 hours | 1 day (can republish) |
| Email | 2 hours | 30 min (users can resend) |
| Banking | <15 min | 0 min (zero data loss) |

## Reliability Audit Checklist

### Backup Strategy

- [ ] **What's being backed up?** (Database? File storage? Configuration?)
- [ ] **How often?** (Every hour? Daily? Real-time replication?)
- [ ] **Where?** (Same datacenter? Different region? Off-site?)
- [ ] **How long retained?** (30 days? 1 year? Compliance requirements?)
- [ ] **Encrypted?** (In transit and at rest?)
- [ ] **Tested?** (Can we actually restore from backups?)

### Disaster Recovery Plan

- [ ] **RTO defined?** (e.g., 4 hours downtime acceptable)
- [ ] **RPO defined?** (e.g., 15 minutes of data loss acceptable)
- [ ] **Runbook documented?** (step-by-step recovery process)
- [ ] **Failover procedure?** (if primary datacenter fails, how do we switch to secondary?)
- [ ] **Communication plan?** (who to notify, how to inform customers)
- [ ] **Tested?** (monthly DR drill required)

### Incident Response

- [ ] **Incident severity levels defined?** (P1: severe, P4: low)
- [ ] **Escalation path clear?** (who to contact at each level)
- [ ] **On-call rotation?** (who's responsible when?)
- [ ] **Blameless post-mortems?** (learn from incidents, not punish)
- [ ] **Root cause analysis?** (fix root cause, not just symptoms)

### Monitoring & Alerting

- [ ] **Key metrics monitored?** (CPU, memory, disk, database latency)
- [ ] **Thresholds set?** (alert if CPU > 80%)
- [ ] **Actionable alerts?** (not spam, only real issues)
- [ ] **Escalation automated?** (page on-call if alert not acked in 5 min)

## Reliability Audit Report

```markdown
# Reliability Audit: [System]

## System Overview
- Purpose: [What does it do?]
- Current availability: [99% / 99.9% / 99.99%?]
- Target availability: [Customer SLA / Internal requirement]
- Users: [Count and geography]
- Data volume: [Database size, transaction rate]

## RTO/RPO Analysis

### Current RTO/RPO
- Estimated time to recover: [X hours]
- Data loss if failure: [Y minutes of transactions]

### Target RTO/RPO
- Acceptable downtime: [Defined by SLA or business need]
- Acceptable data loss: [Defined by criticality]

### Gap
- If current > target: [Improvement needed]
- Remediation plan: [How to meet targets]

## Backup Strategy Audit

| Aspect | Current State | Required | Gap | Remediation |
|--------|---------------|----------|-----|-------------|
| What's backed up | Database only | DB + files + config | Files, config not backed up | Add file/config backups by 2024-03-01 |
| Frequency | Daily | Hourly | Too infrequent (16h data loss) | Increase to hourly by 2024-02-15 |
| Location | Same datacenter | Different region | All in one place (regional outage = total loss) | Enable cross-region backup by 2024-03-15 |
| Retention | 30 days | 1 year (compliance) | Insufficient | Extend retention to 1 year by 2024-02-28 |
| Tested | Never | Monthly | Not tested (unknown if restorable) | Test restoration monthly, starting 2024-02-01 |

## Disaster Recovery Plan Audit

| Component | Current | Required | Gap | Remediation |
|-----------|---------|----------|-----|-------------|
| Runbook | Not documented | Step-by-step procedures | Missing | Create runbook by 2024-02-10 |
| RTO target | Not defined | 4 hours | Unknown | Define and document by 2024-01-25 |
| RPO target | Not defined | 15 minutes | Unknown | Define and document by 2024-01-25 |
| Failover procedure | Not documented | Automated or manual steps | Unknown | Test failover by 2024-02-20 |
| Communication plan | Informal | Documented notification sequence | Unclear | Create communication plan by 2024-02-05 |
| DR drill | Never done | Monthly | Not tested | Schedule first drill for 2024-02-15 |

## Incident Response Audit

| Component | Current | Required | Gap | Remediation |
|-----------|---------|----------|-----|-------------|
| Severity definitions | Not defined | P1-P4 levels | Ambiguous | Define severity levels by 2024-01-20 |
| On-call rotation | Informal | Scheduled + automated paging | Ad-hoc | Set up PagerDuty by 2024-02-01 |
| Escalation path | Verbal/email | Documented + automated | Slow, unreliable | Create escalation runbook by 2024-01-25 |
| Post-mortems | Sometimes | After every P1/P2 | Inconsistent | Require post-mortem within 24h of incident by 2024-02-01 |
| Root cause analysis | Not done | Systematic (5 whys) | Surface-level fixes | Train team on RCA by 2024-02-10 |

## Monitoring Audit

| Metric | Current | Required | Gap |
|--------|---------|----------|-----|
| Database latency | Not monitored | Alert if P95 > 100ms | Add monitoring by 2024-02-01 |
| Error rate | Manual checks | Alert if > 1% | Automate alerts by 2024-02-05 |
| Disk usage | Not monitored | Alert if > 80% | Add monitoring by 2024-02-01 |
| Backup completion | Email reports | Alert if backup fails | Automate alerts by 2024-02-10 |

## Key Findings

### High Priority: No Backup Testing
**Current:** Backups exist, but never tested (don't know if they work)
**Risk:** If primary fails, we can't restore (100% data loss)
**Remediation:** Test backup restoration monthly
**Timeline:** Start 2024-02-01
**Owner:** DevOps team

### High Priority: No Disaster Recovery Plan
**Current:** No documented recovery procedure
**Risk:** If disaster strikes, we don't know how to recover (hours of downtime)
**Remediation:** Document RTO/RPO targets and recovery steps
**Timeline:** Complete by 2024-02-15
**Owner:** DevOps + Product teams

### Medium Priority: Incomplete Monitoring
**Current:** CPU/memory monitored, but not database latency or error rate
**Risk:** Slow queries or errors undetected until customer complains
**Remediation:** Add database and application monitoring
**Timeline:** Complete by 2024-02-28
**Owner:** DevOps team

## Remediation Plan

| Finding | Priority | Owner | Due Date |
|---------|----------|-------|----------|
| Test backups | High | DevOps | 2024-02-01 |
| DR plan | High | DevOps | 2024-02-15 |
| Monitoring | Medium | DevOps | 2024-02-28 |
| On-call setup | Medium | DevOps | 2024-02-01 |

## Next Steps

1. Executive review of findings (2024-01-30)
2. Prioritize remediation (2024-02-01)
3. Assign owners and kickoff (2024-02-05)
4. Track progress weekly
5. Re-audit quarterly
```

## Common Reliability Gaps

- ❌ Backups exist but never tested (unknown if restorable)
- ❌ No disaster recovery plan (can't recover systematically)
- ❌ RTO/RPO not defined (unknown acceptable downtime)
- ❌ Single point of failure (if one component fails, entire system down)
- ❌ No cross-region redundancy (regional outage = total loss)
- ❌ Insufficient monitoring (issues go undetected)
- ❌ No incident response process (chaos when production fails)
- ❌ Post-mortems not conducted (same issues repeat)
