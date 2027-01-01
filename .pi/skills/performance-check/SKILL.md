---
name: performance-check
description: Identify performance bottlenecks that would cause failures at 1 million users. Covers database, backend, frontend, and infrastructure.
---

Analyze the codebase for performance issues. Think at scale — how does each issue behave with 1 million users?

**DATABASE — most critical layer:**
- N+1 query problems: a query inside a loop (each iteration hits the DB)
  Example: fetching a list then querying each item's details separately
  Fix: use JOIN or batch fetch with WHERE id IN (...)
- Missing indexes on JOIN columns, WHERE clause columns, ORDER BY columns
- SELECT * when only specific columns are needed (wastes bandwidth + memory)
- Missing pagination — queries that return unbounded result sets
- Missing query timeouts — one slow query can block the connection pool
- Queries inside transactions that should be outside (keeps locks longer)

**BACKEND:**
- Synchronous blocking operations that should be async (file I/O, external APIs)
- Missing caching for expensive repeated computations (same query every request)
- Large response payloads that should be paginated or streamed
- Memory leaks: event listeners added but never removed, large objects in closures
- Missing connection pooling for database and Redis
- Sequential API calls that could be parallel (Promise.all vs await one by one)
- No request timeout on external API calls

**FRONTEND:**
- Images without lazy loading (loads everything on page open)
- No code splitting — entire app bundle downloaded upfront
- Sequential data fetches that could be parallel
- Expensive computations in render cycle without useMemo/useCallback
- Missing debounce on search inputs (fires API on every keystroke)
- Large bundle size — check with bundle analyzer
- No service worker for repeat visitors

**INFRASTRUCTURE:**
- Single database instance with no read replicas (all reads hit primary)
- Static assets served from app server instead of CDN
- Missing gzip/brotli compression on API responses
- No rate limiting (will be flooded at scale)
- Missing horizontal scaling strategy

For each issue output:
- Severity at scale: HIGH (breaks at 10K users) / MEDIUM (breaks at 100K) / LOW (breaks at 1M)
- File and line number
- Estimated performance impact
- Exact fix with code example
