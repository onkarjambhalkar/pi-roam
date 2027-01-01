**Pi Pro Mastery Plan â€” 1 Million User Scale**
**Author:** Onkar Jambhalkar | **Goal:** Build production apps that handle 1M+ users

**The Hard Truth First**

Pi is your coding partner, not the architecture.
The 1M user goal needs **3 things**:
1. Pi â€” to build fast and correctly
2. The right tech stack â€” to handle the load
3. The right agent skills â€” to think like a senior engineer

This doc covers all 3.

**PART 1: MISSING PACKAGES â€” Install These Next**

**Already Installed (18) âœ…**
cc-safety-net, pi-web-access, pi-subagents, billion-context, pi-lens,
context-mode, openwiki, modern-web-guidance, composio-x-pi, pi-sleep-agent,
pi-extensible-workflows, rpiv-ask-user-question, pi-deltabox,
pi-schedule-prompt, pi-background-tasks, pi-claude-bridge,
@tintinweb/pi-subagents, pi-context-view

**Install These Now**

```
pi install npm:@plannotator/pi-extension
```
**Why:** Before Pi writes any code, it shows you the plan in a browser.
You comment on each step. Pi adjusts. No more "that's not what I wanted."
**Use:** `pi --plan` then Pi asks before acting.

```
pi install npm:@juicesharp/rpiv-todo
```
**Why:** A persistent task list that survives long sessions and context compression.
Pi won't forget mid-task what it was doing.
**Use:** Automatic â€” Pi maintains the list during complex tasks.

```
pi install npm:pi-mcp-adapter
```
**Why:** If you ever use Cursor, VS Code or Claude Code alongside Pi, this imports
all their MCP servers automatically. One setup, all tools everywhere.
**Use:** `/mcp-adapter setup` â€” first time only.

**Install From GitHub (Book Rules â€” Game Changer)**

These are AGENTS.md rules distilled from the greatest software engineering books ever written.
Pi will code like someone who read all of them.

```powershell
npx skills add ciembor/agent-rules-books --all
```

What this adds to Pi's brain:
- **Release It!** â€” timeouts, retries, circuit breakers, handling failures at scale
- **Designing Data-Intensive Apps** â€” databases, replication, 1M user patterns
- **Clean Architecture** â€” separation of concerns, testability, maintainability
- **Domain Driven Design** â€” model complex business logic properly
- **Refactoring** â€” improve code without breaking it
- **Working with Legacy Code** â€” rescue inherited codebases

Use a specific skill in Pi:
```
/skill:release-it
/skill:designing-data-intensive-applications
/skill:clean-architecture
```

**PART 2: CUSTOM SKILLS TO BUILD YOURSELF**

These don't exist as packages. You build them. This is what separates a pro from everyone else.

**Skill 1: pr-checklist**

**What:** Before every PR, Pi runs through a 20-point checklist specific to your team.
**Create:** `.pi/skills/pr-checklist/SKILL.md`

```markdown
---
name: pr-checklist
description: Run a complete PR readiness checklist before opening a pull request
---

Run this checklist on the current code changes:

1. Does it solve exactly what the ticket asked? Nothing more, nothing less.
2. Are all functions under 30 lines?
3. Is there a test for every new function?
4. Are all tests passing?
5. Is git diff clean â€” no debug logs, no console.log, no commented code?
6. Are all environment variables in .env.example?
7. Are there any hardcoded strings that should be constants?
8. Is error handling present for every async operation?
9. Are loading and error states handled in the UI?
10. Is the code mobile-responsive?
11. Are there any N+1 database query problems?
12. Is any sensitive data being logged?
13. Are API responses validated before use?
14. Are there any memory leaks (event listeners not removed, intervals not cleared)?
15. Is the commit message in the correct format?

Score each item. Flag any failures with the exact line number.
Give an overall PASS or FAIL with a priority fix list.
```

Use: `/skill:pr-checklist`

**Skill 2: architecture-review**

**What:** Before building anything large, Pi reviews the proposed architecture.
**Create:** `.pi/skills/architecture-review/SKILL.md`

```markdown
---
name: architecture-review
description: Review a proposed architecture for scalability, security, and maintainability
---

Review the proposed architecture against these criteria:

SCALABILITY (1M users):
- Can the database handle the read/write load? (Connection pooling? Read replicas?)
- Are expensive operations async/queued? (Never block the main thread)
- Is caching used at the right layers? (CDN, Redis, in-memory)
- Are there single points of failure?
- Can each service scale independently?

SECURITY:
- Is authentication stateless (JWT) or session-based (and why)?
- Are all inputs validated and sanitized?
- Is rate limiting in place on all public endpoints?
- Are secrets managed properly (never in code)?
- Is HTTPS enforced everywhere?
- Are CORS headers correctly set?

DATABASE:
- Are indexes on all foreign keys and frequently queried columns?
- Is the schema normalized appropriately?
- Are transactions used where data consistency is critical?
- Is there a migration strategy?

RELIABILITY:
- What happens when the database goes down?
- What happens when a third-party API fails?
- Are there retry mechanisms with backoff?
- Is there circuit breaking for downstream services?
- Is there health check endpoints?

Output a scored report with specific recommendations.
```

Use: `/skill:architecture-review`

**Skill 3: security-audit**

**What:** Full security scan of the codebase before deployment.
**Create:** `.pi/skills/security-audit/SKILL.md`

```markdown
---
name: security-audit
description: Run a complete security audit on the codebase before deployment
---

Audit the codebase for these security issues:

CRITICAL (must fix before deploy):
- Hardcoded secrets, API keys, passwords in any file
- SQL injection vulnerabilities (raw queries with user input)
- XSS vulnerabilities (unescaped user input rendered as HTML)
- Insecure direct object references (IDs in URLs without authorization checks)
- Missing authentication on routes that need it
- Sensitive data in logs or error messages

HIGH (fix before go-live):
- Missing rate limiting on authentication endpoints
- Weak password policies
- Missing CSRF protection
- Insecure file upload handling
- Missing input validation
- Overly permissive CORS

MEDIUM (fix in next sprint):
- Missing security headers (HSTS, CSP, X-Frame-Options)
- Verbose error messages that reveal stack traces
- Missing request size limits
- Outdated dependencies with known CVEs

Output findings by severity with exact file locations and fix recommendations.
```

Use: `/skill:security-audit`

**Skill 4: performance-check**

**What:** Identifies performance bottlenecks before they hit production.
**Create:** `.pi/skills/performance-check/SKILL.md`

```markdown
---
name: performance-check
description: Identify performance bottlenecks that would fail at scale
---

Check for these performance issues:

DATABASE:
- N+1 query problems (loop with a query inside)
- Missing indexes on join columns and WHERE clauses
- SELECT * when only specific columns are needed
- Missing pagination on large result sets
- Queries without LIMIT on unbounded data

BACKEND:
- Synchronous operations that should be async
- Missing caching for expensive repeated computations
- Large payload sizes that should be paginated or streamed
- Memory leaks (circular references, large objects in closure)
- Missing connection pooling

FRONTEND:
- Images without lazy loading
- Missing code splitting and dynamic imports
- Waterfalls of sequential API calls that could be parallel
- Large bundle sizes
- Missing service worker / caching strategy
- Re-renders on every keystroke without debouncing

INFRASTRUCTURE:
- Single database with no read replicas
- No CDN for static assets
- Missing compression (gzip/brotli)
- No rate limiting (will be DDOS'd at scale)

Output by severity with estimated user impact at 1M users.
```

Use: `/skill:performance-check`

**Skill 5: deployment-checklist**

**What:** Everything to verify before pushing to production.
**Create:** `.pi/skills/deployment-checklist/SKILL.md`

```markdown
---
name: deployment-checklist
description: Complete pre-deployment verification for production releases
---

Verify all of these before deploying:

CODE:
- [ ] All tests passing in CI
- [ ] No failing lint errors
- [ ] Security audit passed
- [ ] Performance check passed
- [ ] PR reviewed and approved
- [ ] No debug code or console.logs

ENVIRONMENT:
- [ ] All env vars set in production environment
- [ ] Database migrations run and tested
- [ ] Rollback plan documented
- [ ] Feature flags configured if needed

INFRASTRUCTURE:
- [ ] Load testing run (can it handle expected traffic?)
- [ ] Monitoring and alerting configured
- [ ] Error tracking (Sentry) connected
- [ ] Logs flowing to logging service
- [ ] Health check endpoint returning 200
- [ ] SSL certificate valid and not expiring soon

POST-DEPLOY:
- [ ] Smoke test on production URL
- [ ] Check error rate in Sentry (first 10 minutes)
- [ ] Check response times in monitoring
- [ ] Notify team in Slack

Output PASS/FAIL for each item. Block deploy if any CRITICAL item fails.
```

Use: `/skill:deployment-checklist`

**PART 3: AGENTS TO BUILD FOR 1M USER APPS**

These are custom Pi extensions for your specific business. Build them as your company grows.

**Agent 1: Issue Triage Agent (Build this first)**

**What it does:** Reads new GitHub/Linear issues, categorizes them by severity, assigns to right developer, creates a fix branch automatically.

**How to build in Pi:**
```
"Build a Pi extension that: reads new GitHub issues every hour, 
categorizes them as bug/feature/security/performance, 
assigns priority 1-5 based on keywords, 
creates a feature branch for P1 issues automatically, 
and posts a summary to Slack"
```

**Agent 2: Code Quality Agent**

**What it does:** Runs on every PR automatically. Checks code quality, security, performance. Posts findings as PR comments. Blocks merge if critical issues found.

**How to build:**
```
"Build a Pi extension that hooks into GitHub webhooks, 
runs security-audit and performance-check skills on every PR, 
posts findings as inline PR comments, 
and sets PR status to failed if critical issues found"
```

**Agent 3: Incident Response Agent**

**What it does:** When Sentry alerts fire, this agent: reads the error, finds the related code, creates a fix branch, attempts an automatic fix for known error patterns.

**How to build:**
```
"Build a Pi workflow that: receives Sentry webhook alerts, 
reads the error stack trace, finds the related code in the repo,
creates an incident branch, and for common errors (null pointer, 
missing auth check, SQL error) attempts an automatic fix"
```

**Agent 4: Daily Standup Agent**

**What it does:** Every morning, reads all activity from the last 24 hours â€” commits, PRs, issues, Slack â€” and writes a team standup summary.

**How to build:**
```
"Build a scheduled Pi task that runs at 9am daily: 
reads yesterday's GitHub commits and PR activity, 
reads Linear issues closed and opened, 
generates a standup summary per developer, 
posts to #standup Slack channel"
```

**PART 4: THE 1 MILLION USER TECH STACK**

Pi can build this. But you need to choose the right tools.

**The Stack**

```
FRONTEND          BACKEND           DATABASE          INFRASTRUCTURE
â”€â”€â”€â”€â”€â”€â”€â”€â”€         â”€â”€â”€â”€â”€â”€â”€â”€          â”€â”€â”€â”€â”€â”€â”€â”€          â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€
Next.js 15        Node.js           PostgreSQL        Vercel (frontend)
TypeScript        + Fastify         + Redis cache     Railway (backend)
Tailwind CSS      OR                + S3 storage      Cloudflare CDN
React Query       Next.js API                         GitHub Actions CI
                  routes                              Sentry (errors)
                                                      Datadog (monitoring)
```

**Why This Stack Handles 1M Users**

| Challenge | Solution |
|---|---|
| Too many DB reads | Redis cache â€” serve from memory, not DB |
| Slow API responses | Fastify (2x faster than Express) |
| Frontend too slow | Next.js SSR + Cloudflare CDN edge |
| Database overload | PostgreSQL read replicas |
| Files and images | S3 with CDN (never serve from server) |
| Auth at scale | JWT (stateless â€” no session store needed) |
| Background jobs | Queue system (BullMQ + Redis) |
| Monitoring | Datadog + Sentry â€” know before users tell you |

**PART 5: INDUSTRY-SPECIFIC CONSIDERATIONS**

**EdTech (like Anirey Academy)**

Critical at 1M users:
- Video streaming: use Cloudflare Stream or Mux â€” never self-host video
- Progress tracking: design schema for millions of student records from day 1
- Real-time updates: WebSockets for live classes, quiz timers
- Offline support: Service Worker for poor connectivity areas
- Payment: Razorpay (India) â€” handle failed payments gracefully
- Compliance: DPDP Act (India) for student data privacy

Pi skills to build:
- `/skill:video-upload-workflow` â€” handles upload, transcoding, thumbnail
- `/skill:student-progress-schema` â€” proper DB design for learning data
- `/skill:quiz-engine` â€” real-time quiz with anti-cheat measures

**Fintech**

Critical at scale:
- Double-entry bookkeeping â€” every transaction has debit + credit
- Idempotency keys â€” prevent duplicate payments
- Audit logs â€” every money movement logged forever
- Compliance: PCI-DSS for cards, RBI guidelines for India
- Never async a payment â€” synchronous confirmation only

**Ecommerce**

Critical at scale:
- Inventory locking â€” prevent overselling with DB-level locks
- Cart abandonment â€” Redis TTL for cart sessions
- Search: Elasticsearch or Algolia â€” don't use SQL LIKE for search
- Images: automatic WebP conversion, multiple sizes

**PART 6: THE ROADMAP â€” What to Build in What Order**

**Month 1: Foundation**
- [ ] Install all missing packages (plannotator, rpiv-todo, book rules)
- [ ] Build 5 custom skills (pr-checklist, architecture-review, security-audit, performance-check, deployment-checklist)
- [ ] Set up AGENTS.md in every real project
- [ ] Build first full-stack project with Pi (real feature, not a demo)

**Month 2: Real Project**
- [ ] Pick one real business problem to solve
- [ ] Architecture review with Pi before writing a line
- [ ] Build with Next.js + PostgreSQL + Redis stack
- [ ] Proper CI/CD with GitHub Actions
- [ ] Sentry + basic monitoring

**Month 3: Scale Preparation**
- [ ] Load test with k6 or Artillery before launch
- [ ] Add Redis caching to hot endpoints
- [ ] Set up read replica for database
- [ ] Build Issue Triage Agent
- [ ] Build Code Quality Agent for PRs

**Month 4+: Production**
- [ ] Launch with real users
- [ ] Monitor, fix, iterate with Pi
- [ ] Build Incident Response Agent
- [ ] Add Daily Standup Agent
- [ ] Start contributing your own Pi packages

**THE SUMMARY**

```
RIGHT NOW (this week):
  pi install npm:@plannotator/pi-extension
  pi install npm:@juicesharp/rpiv-todo  
  pi install npm:pi-mcp-adapter
  npx skills add ciembor/agent-rules-books --all
  Build the 5 custom skills

THIS MONTH:
  Pick a real project
  Use architecture-review skill before starting
  Build with the 1M user stack
  Set up CI/CD

THIS YEAR:
  Build the 4 custom agents
  Launch a product
  Reach 1M users
```

The tools are ready. The plan is ready. Build something real. ðŸš€
