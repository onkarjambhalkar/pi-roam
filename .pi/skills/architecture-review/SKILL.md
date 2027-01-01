---
name: architecture-review
description: Review a proposed system architecture for scalability to 1M users, security, reliability, and maintainability before building begins.
---

Review the proposed architecture thoroughly. Ask for details if anything is unclear before starting.

**SCALABILITY (target: 1 million users):**
- Can the database handle the read/write load? Are read replicas planned?
- Is connection pooling configured? (PgBouncer for PostgreSQL)
- Are expensive operations async and queued? (BullMQ + Redis)
- Is caching at the right layers? (CDN for static, Redis for API, in-memory for hot data)
- Are there single points of failure?
- Can each service scale independently (horizontal scaling)?
- Is there rate limiting on all public endpoints?
- What is the database indexing strategy for high-traffic queries?

**SECURITY:**
- Is authentication stateless (JWT) or session-based — and is the choice justified?
- Are all inputs validated server-side (never trust the client)?
- Is HTTPS enforced everywhere including internal services?
- Are CORS headers correctly and minimally set?
- Is there brute-force protection on auth endpoints?
- Are secrets managed via environment variables, never in code?

**DATABASE DESIGN:**
- Are indexes on all foreign keys and frequently queried columns?
- Is the schema normalized appropriately for the use case?
- Are transactions used where data consistency is critical?
- Is there a migration strategy with rollback support?
- Is there soft delete vs hard delete considered?

**RELIABILITY:**
- What happens when the database goes down? (Graceful degradation)
- What happens when a third-party API fails? (Timeouts + retries + circuit breaker)
- Are there health check endpoints for all services?
- Is there a retry mechanism with exponential backoff?
- What is the deployment strategy? (Blue-green, canary, rolling)

**COST AT SCALE:**
- What is the estimated infrastructure cost at 10K / 100K / 1M users?
- Are there any operations that will become very expensive at scale?

Output a scored report (1-10) for each section with specific recommendations and red flags.
