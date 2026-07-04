---
name: "compliance-review"
description: "Audit systems against regulatory frameworks (GDPR, HIPAA, SOC 2, PCI-DSS) and internal compliance policies"
version: 1.0.0
author: Hermes Agent
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [compliance, audit, governance, risk, frameworks]
    category: safety-auditing
    related_skills: [reliability-audit, security-review]
---

# Compliance Review Skill

Systematically audit systems against regulatory and organizational compliance requirements. Document gaps and remediation.

## When This Skill Activates

Use this skill when the user:
- Asks "Are we compliant with [regulation]?"
- Needs to audit against GDPR, HIPAA, SOC 2, PCI-DSS, or similar
- Wants to prepare for compliance certification
- Needs to document compliance evidence
- Asks about data retention, processing, or privacy requirements

## Common Compliance Frameworks

### GDPR (General Data Protection Regulation)
**Applies to:** Systems handling personal data of EU residents

**Key Requirements:**
- Data minimization: Collect only necessary data
- Purpose limitation: Use data only for stated purposes
- Consent: Users must opt-in (not opt-out)
- Right to access: Users can request their data
- Right to deletion: Users can request "right to be forgotten"
- Data portability: Users can export their data
- Privacy by design: Build privacy into systems, not as an afterthought
- Data processing agreements: Document how vendors handle data
- Breach notification: Report breaches to authorities within 72 hours
- DPO: Appoint Data Protection Officer if handling sensitive data at scale

**Audit Points:**
- [ ] Is consent documented? (timestamp, user opt-in)
- [ ] Can users export their data? (in structured, commonly used format)
- [ ] Can users delete their data? (can it be fully purged?)
- [ ] Is there a privacy policy? (clear, not legal jargon)
- [ ] Is there a data processing agreement with vendors?
- [ ] Are there data retention limits? (delete old data)
- [ ] Is encryption in transit/at rest? (if handling sensitive data)

### HIPAA (Health Insurance Portability and Accountability Act)
**Applies to:** Systems handling Protected Health Information (PHI)

**Key Requirements:**
- Confidentiality: PHI must be encrypted and protected
- Integrity: PHI must not be altered without authorization
- Availability: PHI must be available when needed
- Access controls: Only authorized users can access PHI
- Audit trails: All access to PHI must be logged and audited
- Breach notification: Notify patients if PHI is breached
- Business associate agreements: Contracts with vendors who handle PHI

**Audit Points:**
- [ ] Is all PHI encrypted (at rest and in transit)?
- [ ] Are access logs maintained? (who accessed what, when)
- [ ] Is there role-based access control? (doctors see only patients, not finances)
- [ ] Are there audit logs that cannot be tampered with?
- [ ] Is there a breach notification plan?
- [ ] Are Business Associate Agreements in place with vendors?

### SOC 2 (Service Organization Control)
**Applies to:** SaaS, cloud services, any organization managing customer data

**Key Trust Principles:**
- Security: Systems are protected from unauthorized access
- Availability: Systems are available and perform as intended
- Processing integrity: Data is processed accurately and completely
- Confidentiality: Confidential information is protected
- Privacy: Personal information is collected and used appropriately

**Audit Points:**
- [ ] Is there an information security policy?
- [ ] Are change management processes documented? (who can change what)
- [ ] Are backups tested? (recovery RTO/RPO documented)
- [ ] Is access control implemented? (authentication, authorization)
- [ ] Are security incidents logged and investigated?
- [ ] Are employees trained on security?
- [ ] Is third-party risk managed? (vendor assessments)

### PCI-DSS (Payment Card Industry Data Security Standard)
**Applies to:** Systems processing or storing credit card data

**Key Requirements:**
- No storage of sensitive data: Never store full card numbers, CVV
- Encryption: Card data encrypted in transit and at rest
- Network segmentation: Card data isolated from other systems
- Access controls: Limit who can access card data
- Monitoring: Log and monitor access to card data
- Regular assessments: Quarterly vulnerability scans, annual penetration tests
- Incident response: Plan for card data breaches

**Audit Points:**
- [ ] Is card data never stored in logs or memory?
- [ ] Is card data encrypted in transit (TLS 1.2+)?
- [ ] Is payment processing via PCI-compliant third party? (Stripe, Square, etc.)
- [ ] Are servers segmented (card data isolated)?
- [ ] Are vulnerability scans run quarterly?

## Compliance Audit Template

```markdown
# Compliance Audit: [System] vs [Framework]

## System Overview
- Purpose: [What does it do?]
- Data: [What data does it process? (PII, PHI, payment data?)]
- Users: [Who uses it? (customers, employees, public?)]
- Applicable Frameworks: [GDPR, HIPAA, SOC 2, etc.]

## Executive Summary
- Overall Compliance Level: [Compliant / Gaps Identified / Non-Compliant]
- High-Priority Gaps: [Count]
- Medium-Priority Gaps: [Count]
- Low-Priority Gaps: [Count]
- Remediation Timeline: [By date]

## Framework Audit: [Framework Name]

### Control Area: Authentication & Access

| Control | Required | Current State | Compliant? | Gap | Remediation |
|---------|----------|---------------|-----------|-----|-------------|
| Multi-factor auth | Yes | Only password | No | MFA required | Enable MFA for all users by 2024-03-01 |
| Access logs | Yes | Logs present | Yes | None | — |
| Role-based access | Yes | All-or-nothing | No | Granular roles needed | Design role matrix by 2024-02-01 |

### Control Area: Data Protection

| Control | Required | Current State | Compliant? | Gap | Remediation |
|---------|----------|---------------|-----------|-----|-------------|
| Encryption in transit | Yes | TLS 1.2 | Yes | None | — |
| Encryption at rest | Yes | None | No | Enable AES-256 | Implement within 2024-03-15 |
| Data retention | Yes | Indefinite | No | Delete after 90 days | Update deletion policy by 2024-02-01 |

### Control Area: Incident Response

| Control | Required | Current State | Compliant? | Gap | Remediation |
|---------|----------|---------------|-----------|-----|-------------|
| IR plan | Yes | Not documented | No | Write and test plan | Complete by 2024-02-15 |
| Breach notification | Yes | No process | No | Define notification path | Document process by 2024-02-20 |
| Post-incident review | Yes | Not done | No | Conduct after next incident | Establish process by 2024-02-10 |

## Key Findings

### High Priority: Data Encryption at Rest
**Control:** PCI-DSS 3.4, SOC 2 Security
**Current:** Card data stored unencrypted in database
**Risk:** Unauthorized access to payment data → compliance violation, legal liability
**Remediation:** Enable AES-256 encryption on database
**Timeline:** 30 days
**Owner:** Database team

### Medium Priority: Audit Logging Incomplete
**Control:** HIPAA Audit & Accountability, SOC 2 Monitoring
**Current:** Application logs present, but database access not logged
**Risk:** Can't detect unauthorized data access
**Remediation:** Enable database audit logging for PHI tables
**Timeline:** 14 days
**Owner:** Database + Security team

### Low Priority: Privacy Policy Outdated
**Control:** GDPR Article 13, SOC 2 Privacy
**Current:** Policy doesn't mention new data retention policy
**Risk:** Users unaware of how their data is used
**Remediation:** Update privacy policy and publish
**Timeline:** 7 days
**Owner:** Legal + Product team

## Remediation Plan

| Finding | Priority | Owner | Due Date | Status |
|---------|----------|-------|----------|--------|
| Encryption at rest | High | DB Team | 2024-03-15 | Not started |
| Audit logging | Medium | DB + Security | 2024-02-28 | In progress |
| Privacy policy | Low | Legal | 2024-02-20 | Not started |

## Certification Path

To achieve [Framework] certification:
1. [Remediate all high-priority findings]
2. [Complete external audit/assessment]
3. [Submit evidence to certifying body]
4. [Receive certification (valid for 1 year)]

## Next Steps

1. Review findings with leadership (by 2024-02-01)
2. Prioritize remediation (by 2024-02-05)
3. Assign owners (by 2024-02-05)
4. Track progress in compliance dashboard
5. Re-audit quarterly
```

## Audit Frequency

- **Before launch:** Full compliance audit
- **Annually:** Formal compliance assessment
- **Quarterly:** Spot checks on key controls
- **Continuously:** Monitoring of audit logs and access

## Common Compliance Gaps

- ❌ Incomplete data retention policies (no deletion schedule)
- ❌ Logging not implemented or incomplete
- ❌ Access controls too permissive (everyone has admin access)
- ❌ Incident response plan not documented or untested
- ❌ No data processing agreements with vendors
- ❌ Encryption not implemented or weak
- ❌ No user consent mechanisms (GDPR)

## Remediation Prioritization

1. **Critical:** Compliance violation, legal exposure, data loss risk
2. **High:** Significant gap, easy to fix
3. **Medium:** Moderate gap, moderate effort to fix
4. **Low:** Minor gap, nice-to-have improvements
