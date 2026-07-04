---
name: "threat-modeling"
description: "Systematically identify threat actors, attack vectors, and security requirements"
version: 1.0.0
author: Hermes Agent
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [security, threat-modeling, risk-assessment, attack-vectors]
    category: ethical-pen-testing
---

# Threat Modeling Skill

Use structured threat modeling to identify security risks before they become vulnerabilities. Understand threat actors and attack vectors.

## When This Skill Activates

Use this skill when the user:
- Asks "What are we vulnerable to?"
- Needs to understand attack scenarios
- Wants to identify security requirements upfront
- Asks "Who might attack us and why?"
- Needs to prioritize security work

## Threat Modeling Framework: STRIDE

**STRIDE** identifies 6 threat categories:

### 1. Spoofing (Identity)
**Threat:** Attacker pretends to be someone/something else

**Example:** 
- Fake user account (registration with fake email)
- IP spoofing (send packets with fake source IP)
- Session hijacking (steal session cookie, impersonate user)

**Mitigation:**
- Strong authentication (email verification, MFA)
- Use HTTPS to prevent cookie theft
- Implement CSRF tokens
- Log and monitor account creation

### 2. Tampering (Modification)
**Threat:** Attacker modifies data/code without authorization

**Example:**
- Modify URL parameter to change another user's data
- Intercept and modify API request
- Modify database record directly

**Mitigation:**
- Access control checks on every operation
- Data integrity checks (checksums, signatures)
- HTTPS to prevent man-in-the-middle modification
- Audit logs on sensitive changes

### 3. Repudiation (Denial)
**Threat:** Attacker denies responsibility for their actions

**Example:**
- User claims they didn't delete their data
- Admin claims they didn't make a change
- Attacker denies breaking into system

**Mitigation:**
- Comprehensive audit logs (who did what, when, where)
- Immutable logs (users can't delete evidence)
- Digital signatures on critical actions
- Log retention policy (3-7 years minimum for sensitive systems)

### 4. Information Disclosure (Privacy)
**Threat:** Attacker accesses sensitive data they shouldn't

**Example:**
- View other users' personal data
- Extract database via SQL injection
- Read unencrypted data in transit
- Expose API keys / secrets

**Mitigation:**
- Access control (users only access their own data)
- Encryption in transit (HTTPS)
- Encryption at rest (database encryption)
- Data minimization (don't collect unnecessary data)
- Secrets in environment variables, not code

### 5. Denial of Service
**Threat:** Attacker makes system unavailable to legitimate users

**Example:**
- Send millions of requests (overwhelm server)
- Trigger expensive operation repeatedly (database overload)
- Delete all data (data unavailable)

**Mitigation:**
- Rate limiting (limit requests per user/IP)
- Input validation (reject obviously expensive queries)
- Redundancy (if one server down, others handle traffic)
- Backups (can recover from data deletion)
- Auto-scaling (handle traffic spikes)

### 6. Elevation of Privilege
**Threat:** Attacker gains higher permissions than they should have

**Example:**
- Regular user gains admin access
- Customer views other customers' data
- Non-admin user deletes content

**Mitigation:**
- Role-based access control (RBAC)
- Check permissions on every action
- No overly permissive defaults
- Audit admin actions carefully

## Threat Modeling Process

### Step 1: Map the System

**Create a data flow diagram (DFD):**

```
External User → [Web App] → [API] → [Database] → [File Storage]
                      ↓
                 [Cache] (Redis)
                 
Interactions:
- User ←→ Web App (HTTPS)
- Web App ←→ API (internal, but vulnerable)
- API ←→ Database (SQL queries)
- API ←→ File Storage (S3, local filesystem)
```

### Step 2: Identify Threats by STRIDE

**For each component and interaction, ask:**
- Could identity be spoofed?
- Could data be tampered with?
- Could actions be denied?
- Could data be disclosed?
- Could the system be denied service?
- Could privileges be escalated?

**Example - Web App to API Communication:**
```
Threat: Data could be tampered with (Tampering)
- Attacker intercepts API request
- Modifies request (change amount, user ID)
- Application trusts the modified request

Threat: Data could be disclosed (Information Disclosure)
- API responses contain sensitive data
- Attacker intercepts response (if not HTTPS)
- Attacker reads the data

Threat: Privilege escalation (Elevation)
- Attacker modifies API request to include admin flag
- Application doesn't validate permission, honors flag
- Attacker gains admin access
```

### Step 3: Assess Risk

For each threat, assess:
- **Likelihood:** How easy is it for an attacker to exploit?
- **Impact:** How bad if exploited?
- **Risk = Likelihood × Impact**

**Risk Matrix:**

| Likelihood | Low Impact | Medium Impact | High Impact |
|-----------|-----------|---------------|-----------|
| High | Medium | High | Critical |
| Medium | Low | Medium | High |
| Low | Low | Low | Medium |

### Step 4: Identify Mitigations

For each threat, identify controls:

| Threat | Likelihood | Impact | Risk | Mitigation | Effort |
|--------|-----------|--------|------|-----------|--------|
| Tampering with API requests | High | High | Critical | Use HTTPS + signatures | Low |
| SQL injection | High | High | Critical | Parameterized queries | Low |
| Privilege escalation via API | Medium | High | High | Enforce auth checks | Medium |
| DoS via expensive queries | Medium | Medium | Medium | Rate limiting, input validation | Medium |

### Step 5: Track Security Requirements

From threat modeling, extract security requirements:

```
Requirement 1: All API communication must use HTTPS
- Prevents eavesdropping and tampering
- Implements mitigations for Information Disclosure, Tampering

Requirement 2: All database access must use parameterized queries
- Prevents SQL injection
- Implements mitigation for Information Disclosure

Requirement 3: Every API request must validate user has permission
- Prevents elevation of privilege
- Implements mitigation for Elevation of Privilege

Requirement 4: Rate limit API endpoints (100 requests/min per IP)
- Prevents denial of service
- Implements mitigation for DoS
```

## Threat Modeling Report Template

```markdown
# Threat Model: [System]

## System Overview
- Purpose: [What does it do?]
- Users: [Who accesses it?]
- Data: [What sensitive data does it handle?]

## Architecture Diagram
[DFD showing components and interactions]

## Threat Analysis

### Component: API Server

#### Threat 1: SQL Injection
**STRIDE Category:** Information Disclosure, Tampering, Denial of Service
**Attack Vector:** Attacker sends malicious SQL in user input
**Likelihood:** High (common, easy to exploit)
**Impact:** High (attacker can access/modify/delete all data)
**Risk:** CRITICAL

**Mitigation:** Use parameterized queries
**Status:** Implemented

---

#### Threat 2: Denial of Service
**STRIDE Category:** Denial of Service
**Attack Vector:** Attacker sends millions of requests, overwhelming server
**Likelihood:** Medium (requires some effort)
**Impact:** High (users can't access system)
**Risk:** HIGH

**Mitigation:** Implement rate limiting (100 req/min per IP)
**Status:** Not implemented (add to backlog)

---

## Risk Summary

| Risk Level | Count | Examples |
|-----------|-------|----------|
| Critical | 2 | SQL injection, hardcoded keys |
| High | 3 | Missing auth, weak passwords, DoS |
| Medium | 5 | Information disclosure, CSRF, etc. |

## Security Roadmap

### Phase 1 (ASAP)
- [ ] Mitigate critical threats (SQL injection, keys)
- Effort: 3 days
- Owner: Backend team

### Phase 2 (Next sprint)
- [ ] Mitigate high-risk threats (auth, rate limiting)
- Effort: 5 days
- Owner: Backend + DevOps

### Phase 3 (Backlog)
- [ ] Mitigate medium-risk threats
- Effort: 10 days
- Owner: Security team

## Re-Assessment

Threat model should be revisited:
- When architecture changes
- When new features added
- Quarterly (standard review)
- After a security incident
```

## Common Threat Actors

- **External Attacker:** Wants to access data, disrupt service, or ransom
- **Malicious Insider:** Employee with system access who abuses it
- **Nation-State:** Advanced persistent threat, highly skilled
- **Script Kiddie:** Uses automated tools, limited skill but high volume
- **Competitor:** Wants to steal trade secrets or sabotage

## Tools for Threat Modeling

- **Microsoft Threat Modeling Tool:** Free, STRIDE-based
- **IriusRisk:** Commercial, visual threat modeling
- **OWASP Threat Dragon:** Open source, web-based
- **Draw.io:** Free diagramming tool (for manual DFDs)

## Common Pitfalls

- ❌ Threat modeling in isolation (no stakeholder input)
- ❌ Over-focusing on unlikely threats (ignore real risks)
- ❌ Not updating threat model as system evolves
- ❌ Identifying threats but never addressing them
