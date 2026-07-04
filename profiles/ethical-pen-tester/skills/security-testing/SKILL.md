---
name: "security-testing"
description: "Execute targeted security tests to verify attack vectors and validate defenses"
version: 1.0.0
author: Hermes Agent
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [security, testing, penetration-testing, validation, defenses]
    category: ethical-pen-testing
    related_skills: [vulnerability-assessment, threat-modeling]
---

# Security Testing Skill

Execute targeted security tests to verify threat scenarios and validate defensive controls.

## When This Skill Activates

Use this skill when the user:
- Asks to "test if X vulnerability can be exploited"
- Wants to validate a security control works
- Needs to verify authentication/authorization
- Asks to test for specific attack vectors
- Wants to simulate attacker behavior

## Security Testing Methodology

### Step 1: Define Test Scope & Objectives

**Questions:**
- Which vulnerability or threat are we testing?
- What's the test objective? (Is this exploitable? Does the defense work?)
- What are we authorized to do? (read-only? modify? delete?)
- What's out of bounds? (don't harm production, don't access PII)

**Document:**
- Test scenario (what we're simulating)
- Testing timeframe (when we'll run tests)
- Rollback plan (how to restore if something breaks)
- Emergency contact (if something goes wrong)

### Step 2: Test Specific Attack Vectors

#### Test 1: SQL Injection

**Objective:** Verify the application is protected against SQL injection

**Test Cases:**

```sql
-- Test 1: Basic OR condition
Input: ' OR '1'='1
Expected: Filter accepted without executing injected logic
Result: ✓ Parameterized query blocks injection

-- Test 2: Comment-based injection
Input: ' OR '1'='1' --
Expected: Error or no results
Result: ✓ Blocked

-- Test 3: Union-based injection
Input: ' UNION SELECT * FROM users --
Expected: Error or no results
Result: ✓ Blocked

-- Test 4: Time-based blind injection
Input: '; WAITFOR DELAY '00:00:05' --
Expected: Response time normal (<100ms)
Result: ✓ Normal response time (injection blocked)
```

**Pass Criteria:**
- All SQL injection payloads blocked
- No sensitive error messages exposed
- Response time normal (not affected by injected delays)

#### Test 2: Authentication Bypass

**Objective:** Verify authentication cannot be bypassed

**Test Cases:**

```
Test 1: Login without password
- Send: POST /login with email=test@example.com, password=""
- Expected: 401 Unauthorized
- Result: ✓ Rejects empty password

Test 2: Weak session token
- Login successfully, capture session token
- Guess random tokens (brute-force 1000 tokens)
- Expected: All guesses fail (token randomness high)
- Result: ✓ Tokens are unpredictable

Test 3: Session fixation
- Pre-set session cookie to known value
- Login with that cookie
- Expected: Server assigns new session
- Result: ✓ Server generates new session, old cookie discarded

Test 4: SQL injection in login
- Email: ' OR '1'='1' --
- Password: anything
- Expected: Login fails
- Result: ✓ Injection blocked by parameterized query
```

**Pass Criteria:**
- Cannot login without valid credentials
- Session tokens are cryptographically random
- Session fixation attacks blocked
- SQL injection in auth fields blocked

#### Test 3: Authorization Bypass

**Objective:** Verify users can only access authorized data

**Test Cases:**

```
Test 1: Access other user's profile
- Login as User A
- Access /users/123 (another user's ID)
- Expected: 403 Forbidden
- Result: ✓ Cannot access

Test 2: Escalate to admin
- Login as regular user
- Modify API request to include is_admin=true
- Expected: Request ignored or 403 Forbidden
- Result: ✓ Admin flag in request ignored, user remains regular

Test 3: Horizontal privilege escalation
- Login as User A, try to modify User B's profile
- Expected: 403 Forbidden
- Result: ✓ Cannot modify other users' data

Test 4: Vertical privilege escalation
- Login as regular user, try to access /admin/dashboard
- Expected: 403 Forbidden or redirect to login
- Result: ✓ Admin endpoint requires admin role
```

**Pass Criteria:**
- Users can only access their own data
- Privilege escalation attempts blocked
- Admin endpoints require admin authentication
- Request parameter manipulation doesn't grant access

#### Test 4: XSS (Cross-Site Scripting)

**Objective:** Verify user input cannot execute JavaScript

**Test Cases:**

```javascript
// Test 1: Stored XSS
Input: <script>alert('xss')</script>
Expected: Script escaped, not executed
Result: ✓ Stored as literal text, not executed

// Test 2: Reflected XSS
URL: /search?q=<script>alert('xss')</script>
Expected: Script escaped in response
Result: ✓ Script shown as text, not executed

// Test 3: Event handler injection
Input: <img src=x onerror="alert('xss')">
Expected: Event handler stripped or escaped
Result: ✓ Malicious event not triggered

// Test 4: DOM-based XSS
JavaScript: element.innerHTML = userInput
Expected: Input sanitized before setting innerHTML
Result: ✓ HTML sanitization prevents injection
```

**Pass Criteria:**
- All XSS payloads escaped/blocked
- User input displayed as text, not HTML
- No JavaScript execution from user input
- CSP (Content Security Policy) headers present

#### Test 5: CSRF (Cross-Site Request Forgery)

**Objective:** Verify state-changing requests require valid CSRF tokens

**Test Cases:**

```
Test 1: POST without CSRF token
- Craft request to /change-password (state-changing)
- Submit without CSRF token
- Expected: 403 Forbidden or request rejected
- Result: ✓ Request requires valid CSRF token

Test 2: Forged request with stale token
- Use CSRF token from previous session
- Expected: Request rejected (token expired or invalid)
- Result: ✓ Token validated, request rejected

Test 3: CSRF protection on sensitive operations
- Logout, password change, account deletion all require CSRF
- Expected: All state-changing operations protected
- Result: ✓ CSRF tokens verified
```

**Pass Criteria:**
- All POST/PUT/DELETE requests require valid CSRF token
- Tokens are unique per session
- Tokens expire appropriately
- Tokens cannot be reused

### Step 3: Test Security Controls

**Test:** Encryption in transit

```bash
# Verify HTTPS is enforced
curl -I https://api.example.com
# Expected: HSTS header present
# Result: ✓ Strict-Transport-Security: max-age=31536000

# Attempt HTTP connection
curl -I http://api.example.com
# Expected: Redirect to HTTPS or refused connection
# Result: ✓ Redirects to HTTPS
```

**Test:** Authentication enforcement

```bash
# Try accessing API without token
curl -X GET https://api.example.com/users
# Expected: 401 Unauthorized
# Result: ✓ Auth required

# Try with invalid token
curl -X GET https://api.example.com/users \
  -H "Authorization: Bearer invalid-token"
# Expected: 401 Unauthorized
# Result: ✓ Invalid token rejected
```

**Test:** Rate limiting

```bash
# Send 150 requests in 1 minute (limit: 100/min)
for i in {1..150}; do curl https://api.example.com/search; done

# Expected: Requests 1-100 succeed, 101-150 get 429 Too Many Requests
# Result: ✓ Rate limiting enforced
```

### Step 4: Document Test Results

**Test Report:**

```markdown
# Security Test Report: [System]

## Test Scope
- System: [API, Web App, etc.]
- Test Date: [Date]
- Tester: [Name]
- Authorization: [Written approval on file]

## Test Results Summary

| Attack Vector | Test Result | Severity if Failed |
|----------------|-------------|--------------------|
| SQL Injection | ✓ Blocked | Critical |
| Authentication Bypass | ✓ Protected | Critical |
| Authorization Bypass | ✓ Protected | Critical |
| XSS | ✓ Blocked | High |
| CSRF | ✓ Protected | High |
| Rate Limiting | ✓ Enforced | Medium |

## Detailed Findings

### Finding 1: Authentication Bypass Attempt
**Test:** Login with empty password
**Expected:** 401 Unauthorized
**Result:** ✓ PASS - Empty password rejected

### Finding 2: SQL Injection Attempt
**Test:** Payload: `' OR '1'='1`
**Expected:** No injection
**Result:** ✓ PASS - Parameterized queries blocked injection

### Finding 3: XSS Prevention
**Test:** Payload: `<script>alert('xss')</script>`
**Expected:** Script escaped
**Result:** ✓ PASS - Script displayed as text

## Conclusion

All critical and high-priority attack vectors tested successfully blocked.
System is resilient to tested attack vectors.

## Limitations

- Testing limited to stated scope
- Manual testing; some edge cases may be missed
- Automated scanning not performed
- Social engineering testing not included
```

## Common Test Scenarios

**E-commerce:**
- Can you purchase items for $0?
- Can you apply coupon twice?
- Can you access orders before paying?

**Social Network:**
- Can you view private profiles?
- Can you delete someone else's posts?
- Can you impersonate another user?

**SaaS:**
- Can you access another tenant's data?
- Can you escalate to admin?
- Can you modify billing information?

## Pass/Fail Criteria

Tests **PASS** when:
- All attack payloads are blocked
- Expected defensive behavior occurs
- No sensitive data is exposed
- No system state is corrupted

Tests **FAIL** when:
- Attack succeeds (vulnerability confirmed)
- Defensive control doesn't work
- Sensitive data is accessible
- System state is modified by attacker

## After Testing

1. **Document findings** (test results, vulnerabilities discovered)
2. **Remediate failures** (fix controls that didn't work)
3. **Re-test** (verify fixes work)
4. **Certify** (declare system secure for stated threat model)

## Common Pitfalls

- ❌ Testing outside authorized scope
- ❌ Breaking the system during tests (DoS, data deletion)
- ❌ Not documenting test methodology
- ❌ Over-reporting false positives
- ❌ Not verifying fixes after remediation
