---
name: security-audit
description: Run a complete security audit on the codebase. Finds critical vulnerabilities, injection risks, auth issues, and data exposure before deployment.
---

Audit the entire codebase for security issues. Search every file. Miss nothing.

**CRITICAL — Block deploy if found:**
- Hardcoded secrets, API keys, passwords, tokens in ANY file (including comments)
- SQL injection: raw queries built with string concatenation using user input
- XSS: unescaped user input rendered directly as HTML
- Insecure Direct Object Reference: accessing records by ID in URL without ownership check
- Missing authentication on routes that require login
- Sensitive data (passwords, tokens, SSNs) in logs or error messages
- Command injection: user input passed to shell commands

**HIGH — Fix before go-live:**
- Missing rate limiting on login, signup, password reset, OTP endpoints
- Weak or missing CSRF protection on state-changing requests
- JWT tokens with no expiry or very long expiry (>24h for access tokens)
- Passwords stored without bcrypt/argon2 hashing
- Missing input length limits (DoS via large payloads)
- Overly permissive CORS (allowing all origins with credentials)
- File uploads without type validation and size limits
- Error messages that reveal stack traces or internal details to users

**MEDIUM — Fix in next sprint:**
- Missing security headers: HSTS, CSP, X-Frame-Options, X-Content-Type-Options
- Dependencies with known CVEs (check npm audit)
- Missing request size limits
- Unencrypted sensitive data at rest in database
- Sessions not invalidated on logout

**LOW — Good practice:**
- Missing audit logs for sensitive operations (login, payment, data export)
- No account lockout after failed login attempts
- Missing 2FA for admin accounts

For each finding output:
- Severity: CRITICAL / HIGH / MEDIUM / LOW
- File path and line number
- Description of the vulnerability
- Exact fix with code example
