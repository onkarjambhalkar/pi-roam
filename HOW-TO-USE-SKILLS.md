# How to Use Pi Skills — Complete Guide
**Author:** Onkar Jambhalkar | **Date:** January 1, 2027

---

## What is a Skill?

A skill is a specialized instruction set stored as a Markdown file.
When you call a skill, Pi reads the full instructions and follows them exactly for that task.

Think of it as a specialist consultant you can call anytime.
You have 5 custom skills + access to all installed package skills.

---

# YOUR 5 CUSTOM SKILLS

---

## /skill:pr-checklist

**When to use:** Before opening EVERY pull request. No exceptions.

**How to call it:**
```
/skill:pr-checklist
Then describe what changed: "I added the user profile edit feature"
```

**What it checks:**
- Code quality (30-line functions, meaningful names, no dead code)
- Tests (every new function has a test, edge cases covered)
- Security (no hardcoded secrets, inputs validated)
- Git hygiene (clean diff, correct commit format, feature branch)
- UI completeness (loading + error + empty states)

**Output you get:**
```
PR CHECKLIST RESULTS
====================
PASS ✅ Code Quality (6/6)
FAIL ❌ Testing (4/6)
  - CRITICAL: No test for updateUserProfile() function
  - HIGH: Edge case missing: what if email already exists?
PASS ✅ Security (4/4)
PASS ✅ Git (3/3)

OVERALL: FAIL — Fix 1 critical issue before opening PR
```

**Real workflow:**
```
1. Finish feature
2. /skill:pr-checklist
3. Fix all CRITICAL and HIGH issues Pi finds
4. /skill:pr-checklist again
5. PASS → open the PR
```

---

## /skill:architecture-review

**When to use:** BEFORE writing any code for a new feature or project. Always before building.

**How to call it:**
```
/skill:architecture-review
Then describe what you want to build: 
"I want to build a real-time quiz feature where teachers create quizzes 
and up to 500 students answer simultaneously. Results show live."
```

**What it reviews:**
- Scalability (can it handle 1M users?)
- Database design (right schema, indexes, normalization)
- Security (auth, input validation, data exposure)
- Reliability (what fails, how to handle it)
- Cost estimate at different user scales

**Output you get:**
```
ARCHITECTURE REVIEW
===================
Scalability: 6/10 ⚠️
  - Redis required for real-time updates (WebSocket state)
  - Current schema will hit N+1 query problem at 100+ students
  
Security: 9/10 ✅
  - Room code should be rate-limited to prevent brute force

Database: 7/10 ⚠️
  - Missing index on quiz_attempts.student_id
  - Consider partitioning quiz_results by quiz_id for large quizzes

RECOMMENDATIONS:
1. Use WebSockets (Socket.io) for real-time — not polling
2. Store active quiz state in Redis, not PostgreSQL
3. Add index: CREATE INDEX ON quiz_attempts(quiz_id, student_id)
```

**Real workflow:**
```
1. Have a feature idea
2. /skill:architecture-review — describe the idea
3. Fix all RED and YELLOW issues in the design
4. Only then start coding
```

---

## /skill:security-audit

**When to use:** Before every production deployment. After any authentication changes. After adding any feature that handles user data or payments.

**How to call it:**
```
/skill:security-audit
Pi will scan all files automatically
```

Or for a specific file:
```
/skill:security-audit
Check only src/routes/auth.ts and src/middleware/
```

**What it finds:**
- Hardcoded secrets anywhere in the codebase
- SQL injection vulnerabilities
- XSS vulnerabilities
- Missing authorization checks
- Sensitive data in logs
- Weak authentication patterns
- Outdated dependencies with CVEs

**Output you get:**
```
SECURITY AUDIT RESULTS
======================
CRITICAL (fix now, block deploy):
❌ src/routes/users.js:142
   SQL Injection: raw user input in query
   Current: db.query("SELECT * FROM users WHERE id=" + userId)
   Fix:     db.query("SELECT * FROM users WHERE id=$1", [userId])

HIGH (fix before go-live):
⚠️ src/api/auth.js:67
   No rate limiting on /login endpoint
   Fix: add rate limiter: 5 attempts per IP per minute

MEDIUM (fix in next sprint):
ℹ️ Missing security headers (HSTS, CSP)
   Fix: add helmet middleware

PASS ✅ No hardcoded secrets found
PASS ✅ All passwords using bcrypt
```

**Real workflow:**
```
1. Before every deploy: /skill:security-audit
2. Fix all CRITICAL issues — never deploy with these
3. Fix all HIGH issues — never go live with these
4. Schedule MEDIUM fixes in next sprint
```

---

## /skill:performance-check

**When to use:** After building any feature that reads/writes data. Before launching to more than 100 users. When the app feels slow.

**How to call it:**
```
/skill:performance-check
Pi will analyze all files for performance issues
```

Or for a specific concern:
```
/skill:performance-check
Focus on the database queries in src/services/
```

**What it finds:**
- N+1 query problems (the most common performance killer)
- Missing database indexes
- Unnecessary data fetching (SELECT * )
- Missing pagination
- Memory leaks
- Missing caching opportunities
- Slow frontend: no lazy loading, no code splitting

**Output you get:**
```
PERFORMANCE CHECK RESULTS
=========================
HIGH (breaks at 10K users):
❌ src/services/posts.js:34
   N+1 Query Problem
   Current: fetching posts, then querying author for each post
   This runs 1 + N queries for N posts
   Fix: JOIN users table in the original query
   Expected improvement: 50ms → 2ms at 100 posts

MEDIUM (breaks at 100K users):
⚠️ src/routes/api/products.js:89
   Missing pagination — returns ALL products
   At 10K products: 5MB payload per request
   Fix: add LIMIT/OFFSET, return max 20 items per page

LOW (breaks at 1M users):
ℹ️ Consider caching /api/categories (changes rarely)
   Add Redis cache with 1 hour TTL
   Estimated savings: 200 DB queries/minute
```

**Real workflow:**
```
1. Build a feature
2. /skill:performance-check
3. Fix all HIGH issues
4. Fix MEDIUM issues before launch
5. Schedule LOW optimizations as app grows
```

---

## /skill:deployment-checklist

**When to use:** Before EVERY production deployment. Every single time. No exceptions.

**How to call it:**
```
/skill:deployment-checklist
Pi will walk through every item and verify what it can automatically
```

**What it checks:**
- All tests passing
- No failing lint or type errors  
- Security audit passed
- Performance check passed
- All environment variables configured
- Database migrations ready
- Rollback plan exists
- Monitoring configured
- Health check working

**Output you get:**
```
DEPLOYMENT CHECKLIST
====================
CODE READINESS: ✅ PASS
  ✅ All 47 tests passing
  ✅ No lint errors
  ✅ Security audit: PASS
  ✅ Performance check: PASS
  ✅ PR reviewed and approved
  ❌ console.log found in src/routes/auth.js:156 — REMOVE FIRST

ENVIRONMENT: ⚠️ WARNING
  ✅ All existing env vars present in production
  ❌ New env var REDIS_URL not set in Railway — ADD BEFORE DEPLOY

INFRASTRUCTURE: ✅ PASS
  ✅ Health check endpoint: 200 OK
  ✅ SSL valid for 89 more days
  ✅ Sentry connected

RESULT: ❌ NOT READY TO DEPLOY
Fix 2 issues above, then run checklist again.
```

**Real workflow:**
```
1. Ready to deploy
2. /skill:deployment-checklist
3. Fix everything it flags
4. Run again until: READY TO DEPLOY ✅
5. Deploy with confidence
```

---

# INSTALLED PACKAGE SKILLS

These come from installed packages. Use them the same way.

## /skill:ctx-stats (from context-mode)
**When:** Session feels slow or Pi seems to be forgetting things
**Use:** `/skill:ctx-stats` — shows what's filling Pi's memory, what to compress

## /skill:issue-triage (after building Agent 1)
**When:** Large backlog of GitHub issues
**Use:** `/skill:issue-triage` — Pi reads all issues, categorizes, prioritizes

## /skill:release-it (from agent-rules-books)
**When:** Building features that need to be reliable at scale
**Use:** `/skill:release-it` — Pi thinks with Release It! book principles:
- timeouts on every external call
- retries with exponential backoff
- circuit breakers for failing services
- bulkheads to isolate failures

## /skill:clean-architecture (from agent-rules-books)
**When:** Designing a new service or module
**Use:** `/skill:clean-architecture` — Pi structures code with clean architecture:
- UI layer knows nothing about business logic
- Business logic knows nothing about database
- Everything is testable and replaceable

## /skill:designing-data-intensive-applications (from agent-rules-books)
**When:** Designing database schema or data pipeline for scale
**Use:** Pi thinks with DDIA principles:
- right data model for the use case
- replication and partitioning strategies
- transaction isolation levels
- schema evolution without downtime

---

# HOW TO CREATE YOUR OWN SKILL

1. Create the folder:
```powershell
mkdir .pi\skills\my-skill
```

2. Create SKILL.md:
```markdown
---
name: my-skill
description: One sentence describing what this skill does and when to use it
---

# Detailed instructions for Pi here

What to check, how to check it, what format to output results in.
Be specific. Pi follows these instructions exactly.
```

3. Test it:
```
/skill:my-skill
```

4. Reload after changes:
```
/reload
```

---

# SKILL COMBINATIONS (Power Moves)

## Before starting any new feature:
```
/skill:architecture-review → design it right
Then build it
/skill:pr-checklist → before the PR
/skill:security-audit → before merge
```

## Before any production deploy:
```
/skill:security-audit → no vulnerabilities
/skill:performance-check → no bottlenecks
/skill:deployment-checklist → everything verified
```

## Weekly code health check:
```
/skill:security-audit → check whole codebase
/skill:performance-check → find new bottlenecks
```

## New developer onboarding:
```
Ask Pi: "Using the architecture-review skill, explain how this codebase is structured
and what the main design decisions were"
```

---

# QUICK REFERENCE CARD

```
BEFORE BUILDING:   /skill:architecture-review
BEFORE PR:         /skill:pr-checklist
BEFORE DEPLOY:     /skill:security-audit
                   /skill:performance-check  
                   /skill:deployment-checklist
WHEN APP IS SLOW:  /skill:performance-check
WEEKLY HABIT:      /skill:security-audit
```

These 5 skills make you a 10x developer.
You catch problems before they reach production.
You ship faster because you don't fix production fires.
