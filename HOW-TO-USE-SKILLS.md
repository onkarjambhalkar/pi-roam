How to Use Pi Skills - Complete Guide
Author: Onkar Jambhalkar
Date: January 1, 2027


What is a Skill?

A skill is a specialized instruction file stored as a Markdown file.
When you call a skill, Pi reads the full instructions and follows them exactly for that task.
Think of it as a specialist consultant you can call anytime.
You have 5 custom skills plus access to all installed package skills.


YOUR 5 CUSTOM SKILLS


/skill:pr-checklist

When to use: Before opening every pull request. No exceptions.

How to call it:
    /skill:pr-checklist
    Then describe what changed: "I added the user profile edit feature"

What it checks:
Code quality - 30 line functions, meaningful names, no dead code.
Tests - every new function has a test, edge cases covered.
Security - no hardcoded secrets, inputs validated.
Git hygiene - clean diff, correct commit format, feature branch.
UI completeness - loading, error, and empty states all handled.

Example output you get:

    PR CHECKLIST RESULTS
    PASS - Code Quality (6 of 6)
    FAIL - Testing (4 of 6)
      CRITICAL: No test for updateUserProfile() function
      HIGH: Edge case missing for duplicate email
    PASS - Security (4 of 4)
    PASS - Git (3 of 3)
    OVERALL: FAIL - Fix 1 critical issue before opening PR

Real workflow:
1. Finish feature.
2. Run /skill:pr-checklist
3. Fix all critical and high issues Pi finds.
4. Run /skill:pr-checklist again.
5. When it passes, open the PR.


/skill:architecture-review

When to use: Before writing any code for a new feature or project. Always before building.

How to call it:
    /skill:architecture-review
    Then describe what you want to build.

Example: "I want to build a real-time quiz feature where teachers create quizzes and up to 500 students answer simultaneously. Results show live."

What it reviews:
Scalability - can it handle 1 million users?
Database design - right schema, indexes, normalization.
Security - auth, input validation, data exposure risks.
Reliability - what fails, how to handle failures.
Cost estimate at different user scales.

Example output you get:

    ARCHITECTURE REVIEW
    Scalability: 6 out of 10
    Redis required for real-time updates via WebSocket state.
    Current schema will hit N+1 query problem at 100+ students.

    Security: 9 out of 10
    Room code should be rate-limited to prevent brute force.

    RECOMMENDATIONS:
    1. Use WebSockets (Socket.io) for real-time, not polling.
    2. Store active quiz state in Redis, not PostgreSQL.
    3. Add index on quiz_attempts for student_id column.

Real workflow:
1. Have a feature idea.
2. Run /skill:architecture-review and describe the idea.
3. Fix all red and yellow issues in the design.
4. Only then start coding.


/skill:security-audit

When to use: Before every production deployment. After any authentication changes. After adding any feature that handles user data or payments.

How to call it:
    /skill:security-audit
    Pi will scan all files automatically.

What it finds:
Hardcoded secrets anywhere in the codebase.
SQL injection vulnerabilities.
XSS vulnerabilities where user input is rendered as HTML.
Missing authorization checks.
Sensitive data appearing in logs.
Weak authentication patterns.
Outdated dependencies with known CVEs.

Example output you get:

    SECURITY AUDIT RESULTS
    CRITICAL (fix now, blocks deploy):
    src/routes/users.js line 142
    SQL Injection - raw user input in query
    Current: db.query("SELECT * FROM users WHERE id=" + userId)
    Fix: db.query("SELECT * FROM users WHERE id=$1", [userId])

    HIGH (fix before go-live):
    src/api/auth.js line 67
    No rate limiting on /login endpoint
    Fix: add rate limiter, 5 attempts per IP per minute

    PASS - No hardcoded secrets found
    PASS - All passwords using bcrypt

Real workflow:
1. Before every deploy run /skill:security-audit
2. Fix all critical issues, never deploy with these.
3. Fix all high issues, never go live with these.
4. Schedule medium fixes in next sprint.


/skill:performance-check

When to use: After building any feature that reads or writes data. Before launching to more than 100 users. When the app feels slow.

How to call it:
    /skill:performance-check
    Pi will analyze all files for performance issues.

What it finds:
N+1 query problems, the most common performance killer.
Missing database indexes.
Unnecessary data fetching with SELECT *.
Missing pagination on large result sets.
Memory leaks in JavaScript.
Missing caching where it would help.
Slow frontend patterns like no lazy loading or code splitting.

Example output you get:

    PERFORMANCE CHECK RESULTS
    HIGH (breaks at 10,000 users):
    src/services/posts.js line 34
    N+1 Query Problem
    Fetching posts, then querying author for each post separately.
    This runs 1 plus N queries for N posts.
    Fix: JOIN users table in the original query.
    Expected improvement: 50ms down to 2ms at 100 posts.

    MEDIUM (breaks at 100,000 users):
    src/routes/api/products.js line 89
    Missing pagination, returns ALL products.
    At 10,000 products this is a 5MB payload per request.
    Fix: add LIMIT and OFFSET, return maximum 20 items per page.

Real workflow:
1. Build a feature.
2. Run /skill:performance-check
3. Fix all high issues.
4. Fix medium issues before launch.
5. Schedule low optimizations as app grows.


/skill:deployment-checklist

When to use: Before every single production deployment. Every time. No exceptions.

How to call it:
    /skill:deployment-checklist
    Pi will walk through every item and verify what it can automatically.

What it checks:
All tests passing in CI pipeline.
No failing lint or type errors.
Security audit passed.
Performance check passed.
All environment variables configured in production.
Database migrations ready to run.
Rollback plan documented.
Monitoring and alerting configured.
Health check endpoint working.

Example output you get:

    DEPLOYMENT CHECKLIST
    CODE READINESS: PASS
    All 47 tests passing.
    No lint errors.
    Security audit: PASS.
    console.log found in src/routes/auth.js line 156 - REMOVE FIRST.

    ENVIRONMENT: WARNING
    New env var REDIS_URL not set in Railway - ADD BEFORE DEPLOY.

    RESULT: NOT READY TO DEPLOY
    Fix 2 issues above, then run checklist again.

Real workflow:
1. Ready to deploy.
2. Run /skill:deployment-checklist
3. Fix everything it flags.
4. Run again until it says READY TO DEPLOY.
5. Deploy with confidence.


INSTALLED PACKAGE SKILLS

These come from installed packages and work the same way.

/skill:ctx-stats from context-mode package
When: Session feels slow or Pi seems to be forgetting things.
Use: /skill:ctx-stats to see what is filling Pi's memory and what to compress.

/skill:release-it from agent-rules-books
When: Building features that need to be reliable at scale.
Use: Pi thinks with Release It book principles, timeouts on every external call, retries with exponential backoff, circuit breakers for failing services.

/skill:clean-architecture from agent-rules-books
When: Designing a new service or module.
Use: Pi structures code so UI layer knows nothing about business logic, business logic knows nothing about database, everything is testable.

/skill:designing-data-intensive-applications from agent-rules-books
When: Designing database schema or data pipeline for scale.
Use: Pi thinks about the right data model, replication strategies, transaction isolation, and schema evolution without downtime.


HOW TO CREATE YOUR OWN SKILL

Step 1: Create the folder
    mkdir .pi\skills\my-skill

Step 2: Create SKILL.md inside that folder with this structure at the top:
    name: my-skill
    description: One sentence describing what this skill does and when to use it

Then write detailed instructions below the frontmatter. Be specific. Pi follows these instructions exactly.

Step 3: Test it
    /skill:my-skill

Step 4: Reload after making changes
    /reload


SKILL COMBINATIONS THAT WORK WELL TOGETHER

Before starting any new feature:
    /skill:architecture-review to design it right
    Then build it.
    /skill:pr-checklist before the PR.
    /skill:security-audit before merge.

Before any production deploy:
    /skill:security-audit to find vulnerabilities
    /skill:performance-check to find bottlenecks
    /skill:deployment-checklist to verify everything

Weekly code health check:
    /skill:security-audit on the whole codebase
    /skill:performance-check to find new bottlenecks


QUICK REFERENCE CARD

Before building anything: /skill:architecture-review
Before opening a PR: /skill:pr-checklist
Before deploying: /skill:security-audit then /skill:performance-check then /skill:deployment-checklist
When app is slow: /skill:performance-check
Weekly habit: /skill:security-audit

These 5 skills make you a 10x developer.
You catch problems before they reach production.
You ship faster because you stop fighting production fires.
