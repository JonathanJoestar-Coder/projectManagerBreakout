---
name: "security-review"
description: "Audit for common security vulnerabilities, misconfigurations, and best practices"
version: 1.0.0
author: Hermes Agent
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [security, audit, vulnerabilities, misconfigurations, best-practices]
    category: safety-auditing
    related_skills: [compliance-review, vulnerability-assessment]
---

# Security Review Skill

Audit systems for common security vulnerabilities, misconfigurations, and adherence to best practices. Focus on high-confidence, high-impact issues.

## When This Skill Activates

Use this skill when the user:
- Asks "What are the security issues in this code/config?"
- Wants a security audit of infrastructure or application
- Needs to fix common vulnerabilities (SQL injection, XSS, CSRF, etc.)
- Wants to audit authentication/authorization implementation
- Asks about secrets management or encryption practices

## OWASP Top 10 (2021)

These are the most critical security issues affecting web applications:

### 1. Broken Access Control
**Issue:** Users can access resources they shouldn't (unauthorized data access)

**Examples:**
- User A can view User B's profile by changing URL: /users/456
- Admin endpoint accessible without authentication
- Horizontal escalation: User views peer data by incrementing IDs

**Audit Points:**
- [ ] All endpoints check user authorization
- [ ] Users can only access their own data (unless admin)
- [ ] Admin endpoints require admin role
- [ ] Sensitive data not leaking in error messages

**Fix:**
```python
# BAD: No authorization check
@app.route('/users/<user_id>')
def get_user(user_id):
    return db.query(f"SELECT * FROM users WHERE id = {user_id}")

# GOOD: Check authorization
@app.route('/users/<user_id>')
def get_user(user_id):
    current_user = get_authenticated_user()
    if current_user.id != user_id and not current_user.is_admin:
        return 403 Forbidden
    return db.query(f"SELECT * FROM users WHERE id = {user_id}")
```

### 2. Cryptographic Failures
**Issue:** Sensitive data is not properly encrypted or protected

**Examples:**
- Passwords stored in plaintext
- Sensitive data transmitted without TLS
- Weak encryption algorithms (MD5, DES)
- Keys hardcoded in source code

**Audit Points:**
- [ ] All passwords hashed with bcrypt/Argon2 (not MD5 or SHA-1)
- [ ] All network traffic encrypted (HTTPS, TLS 1.2+)
- [ ] Sensitive data encrypted at rest
- [ ] API keys and secrets not in source code (use environment variables)
- [ ] Certificate validity and renewal tracked

**Fix:**
```python
# BAD: MD5 hash (too weak, can be cracked)
password_hash = hashlib.md5(password).hexdigest()

# GOOD: bcrypt (slow, resistant to brute-force)
import bcrypt
password_hash = bcrypt.hashpw(password.encode(), bcrypt.gensalt())
```

### 3. Injection
**Issue:** Attacker input is executed as code (SQL injection, command injection, etc.)

**Examples:**
- SQL injection: `/search?q=' OR '1'='1`
- Command injection: `; rm -rf /`
- LDAP injection: `*` in auth bypass

**Audit Points:**
- [ ] Parameterized queries used (not string concatenation)
- [ ] User input never directly passed to shell/database
- [ ] Input validation/sanitization on critical operations

**Fix:**
```python
# BAD: SQL injection vulnerable
query = f"SELECT * FROM users WHERE email = '{email}'"
db.query(query)

# GOOD: Parameterized query
query = "SELECT * FROM users WHERE email = ?"
db.query(query, (email,))
```

### 4. Insecure Design
**Issue:** Architecture doesn't consider security from the start

**Examples:**
- No rate limiting (brute-force attacks)
- No multi-factor authentication (weak passwords)
- Sensitive data logged in plain text
- No incident response plan

**Audit Points:**
- [ ] Rate limiting on login, API endpoints
- [ ] Multi-factor authentication available
- [ ] No sensitive data in logs
- [ ] Incident response plan exists

### 5. Security Misconfiguration
**Issue:** Insecure default settings, incomplete updates, exposed configs

**Examples:**
- Debug mode enabled in production
- Default passwords (admin/admin)
- Directory listing enabled (public file access)
- Unnecessary ports/services exposed

**Audit Points:**
- [ ] Debug mode disabled in production
- [ ] Default credentials changed
- [ ] Directory listing disabled
- [ ] Only necessary ports exposed
- [ ] Security headers set (Content-Security-Policy, X-Frame-Options, etc.)

### 6. Vulnerable & Outdated Components
**Issue:** Using libraries with known vulnerabilities

**Examples:**
- Old version of Django/Rails/React with CVEs
- Unpatched operating system
- Old version of JavaScript library with XSS vulnerability

**Audit Points:**
- [ ] Dependency scanning automated (GitHub Dependabot, Snyk, etc.)
- [ ] Critical vulnerabilities patched within 7 days
- [ ] OS patches applied within 30 days
- [ ] Deprecated dependencies removed

### 7. Authentication Failures
**Issue:** Weak or broken authentication implementation

**Examples:**
- Passwords not required for critical operations
- Weak password policies (allows "123456")
- No account lockout after failed attempts
- Sessions don't expire

**Audit Points:**
- [ ] Password policy enforced (min 12 chars, complexity)
- [ ] Account lockout after 5 failed attempts
- [ ] Sessions expire after inactivity (30 min)
- [ ] MFA available for sensitive operations
- [ ] Password reset links expire quickly (15 min)

### 8. Software & Data Integrity Failures
**Issue:** CI/CD pipeline or updates are not properly secured

**Examples:**
- Unsigned package updates (attacker can modify)
- No code review before deployment
- Dependencies pulled from untrusted sources
- Automatic updates from untrusted repos

**Audit Points:**
- [ ] Code review required before merge
- [ ] Dependencies from trusted sources
- [ ] Package signatures verified
- [ ] Artifact signing in place

### 9. Logging & Monitoring Failures
**Issue:** Security events not logged or monitored

**Examples:**
- Failed login attempts not logged
- No alerting for suspicious activity
- Logs tampered with or not retained
- Slow response to security incidents

**Audit Points:**
- [ ] Failed login attempts logged
- [ ] Unusual access patterns flagged
- [ ] Logs immutable (cannot be deleted by users)
- [ ] Alerts configured for security events
- [ ] Incident response time < 1 hour

### 10. SSRF (Server-Side Request Forgery)
**Issue:** Attacker causes server to make requests to unintended targets

**Examples:**
- Server fetches user-supplied URL without validation
- Request to internal service (metadata API, admin panel)
- Cloud metadata endpoint exposure (AWS credentials)

**Audit Points:**
- [ ] User-supplied URLs validated (no internal addresses)
- [ ] AWS metadata API not accessible (169.254.169.254 blocked)
- [ ] No server-side requests to internal services without auth

## Security Audit Report Template

```markdown
# Security Audit: [System]

## Executive Summary
- Overall Risk Level: [Critical / High / Medium / Low]
- Critical Issues: [N]
- High Issues: [N]
- Recommendations: [List]

## Findings

### Critical Issue 1: SQL Injection in Search
**Location:** /api/search endpoint, query parameter
**Risk:** Attacker can extract all database contents
**Proof of Concept:** 
\`\`\`
GET /api/search?q=' OR '1'='1
Returns all users in database
\`\`\`
**Remediation:** Use parameterized queries
**Timeline:** Fix immediately (before next deploy)

### High Issue 1: Hardcoded API Keys
**Location:** config.py, secrets.json
**Risk:** Anyone with code access can impersonate the service
**Remediation:** Move to environment variables, rotate existing keys
**Timeline:** 7 days

### Medium Issue 1: Weak Password Policy
**Location:** User registration
**Risk:** Users can choose weak passwords (e.g., "123456")
**Remediation:** Enforce min 12 characters, complexity
**Timeline:** 14 days

## Checklist by Category

### Authentication
- [ ] Multi-factor authentication available
- [ ] Password policy enforced (min 12 chars)
- [ ] Account lockout after 5 attempts
- [ ] Sessions expire (30 min)
- [ ] Password reset links expire (15 min)

### Authorization
- [ ] Access control checks on all endpoints
- [ ] Role-based access control (RBAC) implemented
- [ ] Admin endpoints require admin role
- [ ] No horizontal escalation (can't view peer data)

### Data Protection
- [ ] HTTPS everywhere (TLS 1.2+)
- [ ] Passwords hashed with bcrypt/Argon2
- [ ] Sensitive data encrypted at rest
- [ ] API keys in environment variables
- [ ] No sensitive data in logs

### Input Validation
- [ ] Parameterized queries for database access
- [ ] User input sanitized
- [ ] File upload restrictions (size, type)
- [ ] Rate limiting on sensitive endpoints

### Monitoring & Logging
- [ ] Failed login attempts logged
- [ ] Admin actions logged
- [ ] Security events alerted on
- [ ] Logs retained for 90+ days

## Remediation Priority

| Issue | Severity | Owner | Due Date |
|-------|----------|-------|----------|
| SQL injection | Critical | Backend | Immediately |
| Hardcoded keys | High | DevOps | 7 days |
| Weak passwords | Medium | Backend | 14 days |

## Next Steps

1. [Prioritize critical issues]
2. [Assign owners]
3. [Schedule fixes]
4. [Verify remediation]
5. [Re-audit in 30 days]
```

## Common Security Mistakes

- ❌ SQL injection (user input in database queries)
- ❌ Hardcoded secrets (API keys, passwords in code)
- ❌ No rate limiting (brute-force attacks)
- ❌ Weak password policies
- ❌ No HTTPS (sensitive data transmitted in plain text)
- ❌ Debug mode enabled in production
- ❌ No authentication on admin endpoints
- ❌ No logging of security events
- ❌ Outdated dependencies with known CVEs
- ❌ No input validation
