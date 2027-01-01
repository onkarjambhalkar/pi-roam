Pi Pro Mastery Plan - 1 Million User Scale
Author: Onkar Jambhalkar
Goal: Build production apps that handle 1 million plus users


The Hard Truth First

Pi is your coding partner, not the architecture.
The 1 million user goal needs 3 things.
First, Pi to build fast and correctly.
Second, the right tech stack to handle the load.
Third, the right agent skills to think like a senior engineer.
This doc covers all 3.


PART 1 - MISSING PACKAGES

Already Installed (17 total):
cc-safety-net, pi-web-access, pi-subagents, billion-context, pi-lens, context-mode, openwiki, modern-web-guidance, composio-x-pi, pi-sleep-agent, pi-extensible-workflows, rpiv-ask-user-question, pi-schedule-prompt, pi-background-tasks, pi-claude-bridge, tintinweb/pi-subagents, pi-context-view, plannotator.

Install These Now in Pi:

    pi install npm:@juicesharp/rpiv-todo

Why: A persistent task list that survives long sessions and context compression. Pi will not forget mid-task what it was doing.

    pi install npm:pi-mcp-adapter

Why: If you ever use Cursor, VS Code, or Claude Code alongside Pi, this imports all their MCP servers automatically. One setup, all tools everywhere. Run /mcp-adapter setup after installing.

Install Book Rules from GitHub (Game Changer):

These are AGENTS.md rules distilled from the greatest software engineering books ever written. Pi will code like someone who read all of them.

    npx skills add ciembor/agent-rules-books --all

What this adds to Pi's knowledge:

Release It book: timeouts, retries, circuit breakers, handling failures at scale. Essential for any production system.

Designing Data-Intensive Applications: databases, replication, 1 million user patterns. The bible for scaling data.

Clean Architecture: separation of concerns, testability, maintainability. Makes code that lasts years.

Domain Driven Design: model complex business logic properly. Essential for company-level apps.

Refactoring: improve code without breaking it. The art of making code better over time.

Working with Legacy Code: rescue inherited codebases. Every developer needs this eventually.

Use a specific skill in Pi:
    /skill:release-it
    /skill:designing-data-intensive-applications
    /skill:clean-architecture


PART 2 - CUSTOM SKILLS TO BUILD YOURSELF

These do not exist as packages. You build them. This is what separates a pro from everyone else. Full details in HOW-TO-USE-SKILLS.md.

Skill 1: pr-checklist - 20-point PR readiness check. Already built.
Skill 2: architecture-review - Scale and security design review. Already built.
Skill 3: security-audit - Full security scan before deployment. Already built.
Skill 4: performance-check - Find bottlenecks before they hit production. Already built.
Skill 5: deployment-checklist - Complete pre-deploy verification. Already built.


PART 3 - AGENTS TO BUILD

These are custom Pi extensions for your specific business. Build them as your company grows. Full details in CUSTOM-AGENTS-GUIDE.md.

Agent 1: Issue Triage Agent - build this first.
Reads new GitHub issues every hour, categorizes them, assigns priority, creates branches for P1 bugs, posts summary to Slack.
Build time: 2 to 3 hours.

Agent 2: Code Quality Agent.
Runs automatically on every PR, posts inline findings as comments, blocks merge for critical issues.
Build time: 3 to 4 hours.

Agent 3: Incident Response Agent.
Sentry alert fires, agent finds the code, creates incident branch, attempts auto-fix for known patterns, notifies Slack.
Build time: 4 to 5 hours.

Agent 4: Daily Standup Agent.
Runs at 9am weekdays, reads all GitHub and Linear activity, generates standup per developer, posts to Slack.
Build time: 1 to 2 hours.


PART 4 - THE 1 MILLION USER TECH STACK

Full details with Pi build prompts are in STACK-ARCHITECTURE.md.

Frontend: Next.js 15 with TypeScript and Tailwind on Vercel.
Backend: Node.js with Fastify on Railway.
Database: PostgreSQL with connection pooling via PgBouncer.
Cache: Redis for API caching, sessions, rate limiting, job queues.
Files: Cloudflare R2 for images, videos, and documents.
CDN: Cloudflare for global static asset delivery and DDoS protection.
Auth: JWT access tokens (15 min) plus refresh tokens (7 days).
Jobs: BullMQ with Redis for background processing.
Errors: Sentry for error tracking and alerting.
Monitoring: Datadog or Better Stack for performance metrics.
CI/CD: GitHub Actions for automated testing and deployment.

Why This Stack Handles 1 Million Users:

Too many database reads: Redis cache serves from memory, not database.
Slow API responses: Fastify is 2 times faster than Express.
Frontend too slow: Next.js SSR plus Cloudflare CDN at the edge.
Database overload: PostgreSQL read replicas split the load.
File serving: S3 or R2 with CDN, never serve files from app server.
Auth at scale: JWT is stateless, no session store database queries.
Background jobs: BullMQ queue system, never block the main thread.
Monitoring: Datadog plus Sentry, know about problems before users do.


PART 5 - INDUSTRY CONSIDERATIONS

EdTech like Anirey Academy:

Critical things at 1 million users:
Video streaming: use Cloudflare Stream or Mux, never self-host video.
Progress tracking: design schema for millions of student records from day 1.
Real-time updates: WebSockets for live classes and quiz timers.
Offline support: Service Worker for poor connectivity areas in India.
Payment: Razorpay for India, handle failed payments gracefully.
Compliance: DPDP Act India for student data privacy.

Pi skills to build for EdTech:
video-upload-workflow: handles upload, transcoding, thumbnail generation.
student-progress-schema: proper database design for learning data at scale.
quiz-engine: real-time quiz with anti-cheat measures.

Fintech:
Every transaction must use double-entry bookkeeping with debit and credit.
Use idempotency keys to prevent duplicate payments.
Audit log every money movement forever.
Comply with PCI-DSS for cards and RBI guidelines for India.
Never make payment confirmation asynchronous, synchronous only.

Ecommerce:
Inventory locking with database-level locks to prevent overselling.
Redis TTL for cart sessions to handle cart abandonment.
Elasticsearch or Algolia for search, never SQL LIKE operator.
Automatic WebP conversion for all product images with multiple sizes.


PART 6 - THE ROADMAP

Month 1: Foundation.
Install missing packages (rpiv-todo, pi-mcp-adapter, book rules).
Confirm all 5 custom skills are working.
Set up AGENTS.md in every real project you work on.
Build first full-stack project with Pi, a real feature not a demo.

Month 2: Real Project.
Pick one real business problem to solve.
Run architecture-review with Pi before writing a single line.
Build with Next.js plus PostgreSQL plus Redis stack.
Set up proper CI/CD with GitHub Actions.
Connect Sentry and basic monitoring.

Month 3: Scale Preparation.
Load test with k6 or Artillery before launch.
Add Redis caching to hot endpoints.
Set up read replica for database.
Build Issue Triage Agent.
Build Code Quality Agent for PRs.

Month 4 and beyond: Production.
Launch with real users.
Monitor, fix, and iterate with Pi.
Build Incident Response Agent.
Add Daily Standup Agent.
Start contributing your own Pi packages to the community.


THE SUMMARY

Right now this week:
Install pi install npm:@juicesharp/rpiv-todo
Install pi install npm:pi-mcp-adapter
Run npx skills add ciembor/agent-rules-books --all from PowerShell
Confirm all 5 custom skills are in .pi/skills folder

This month:
Pick a real project.
Use /skill:architecture-review before starting.
Build with the 1 million user stack from STACK-ARCHITECTURE.md
Set up CI/CD.

This year:
Build all 4 custom agents from CUSTOM-AGENTS-GUIDE.md
Launch a product.
Reach 1 million users.

The tools are ready. The plan is ready. Build something real.
