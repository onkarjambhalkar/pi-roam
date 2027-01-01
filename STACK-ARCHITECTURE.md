**Stack Architecture â€” 1 Million User Scale**
**Author:** Onkar Jambhalkar | **Date:** January 1, 2027

**The Goal**

Build a product that can grow from 0 to 1,000,000 users without rewriting the architecture.
Most startups rewrite at 10K users because they chose the wrong foundation.
This doc gives you the right foundation from day 1.

**THE FULL STACK**

```
â”Œâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”
â”‚                         USER                                     â”‚
â”‚                    (browser / mobile)                            â”‚
â””â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”¬â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”˜
                             â”‚
                             â–¼
â”Œâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”
â”‚                    CLOUDFLARE (CDN + DDoS)                       â”‚
â”‚  â€¢ Serves static files from edge (150+ locations worldwide)      â”‚
â”‚  â€¢ Blocks DDoS attacks automatically                             â”‚
â”‚  â€¢ SSL termination                                               â”‚
â”‚  â€¢ Rate limiting at the edge                                     â”‚
â””â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”¬â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”˜
                             â”‚
              â”Œâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”´â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”
              â–¼                             â–¼
â”Œâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”       â”Œâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”
â”‚   FRONTEND          â”‚       â”‚   BACKEND API            â”‚
â”‚   Next.js 15        â”‚       â”‚   Node.js + Fastify      â”‚
â”‚   (Vercel)          â”‚       â”‚   (Railway)              â”‚
â”‚                     â”‚       â”‚                          â”‚
â”‚  â€¢ SSR for SEO      â”‚       â”‚  â€¢ REST or GraphQL       â”‚
â”‚  â€¢ Static pages     â”‚       â”‚  â€¢ JWT authentication    â”‚
â”‚  â€¢ Image optim.     â”‚       â”‚  â€¢ Request validation    â”‚
â”‚  â€¢ Edge functions   â”‚       â”‚  â€¢ Rate limiting         â”‚
â””â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”˜       â””â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”¬â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”˜
                                           â”‚
                    â”Œâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”¼â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”
                    â–¼                      â–¼                      â–¼
        â”Œâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”   â”Œâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”   â”Œâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”
        â”‚   PostgreSQL      â”‚   â”‚   Redis Cache    â”‚   â”‚   S3 Storage     â”‚
        â”‚   (Primary DB)    â”‚   â”‚                  â”‚   â”‚   (Files/Images) â”‚
        â”‚                  â”‚   â”‚  â€¢ Session store  â”‚   â”‚                  â”‚
        â”‚  â€¢ User data     â”‚   â”‚  â€¢ API cache      â”‚   â”‚  â€¢ User uploads  â”‚
        â”‚  â€¢ App data      â”‚   â”‚  â€¢ Job queue      â”‚   â”‚  â€¢ Videos        â”‚
        â”‚  â€¢ Read replica  â”‚   â”‚  â€¢ Rate limit     â”‚   â”‚  â€¢ Documents     â”‚
        â”‚  â€¢ Migrations    â”‚   â”‚    counters       â”‚   â”‚  â€¢ Backups       â”‚
        â””â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”˜   â””â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”˜   â””â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”˜
                    â”‚
                    â–¼
        â”Œâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”
        â”‚  BACKGROUND JOBS â”‚
        â”‚  BullMQ + Redis  â”‚
        â”‚                  â”‚
        â”‚  â€¢ Emails        â”‚
        â”‚  â€¢ Notifications â”‚
        â”‚  â€¢ Heavy tasks   â”‚
        â”‚  â€¢ Scheduled jobsâ”‚
        â””â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”˜
```

**EACH LAYER EXPLAINED**

**1. Cloudflare â€” The Shield**

**What:** Sits between the internet and your servers. Handles 100M+ requests per day for companies worldwide.

**Why:** Without this, your server handles every request. With Cloudflare, 80% of requests are served from the nearest edge location â€” instant, and your server never sees them.

**What it does at 1M users:**
- Serves static files (JS, CSS, images) from 150+ global locations
- Blocks DDoS attacks (someone sending millions of fake requests)
- SSL certificates managed automatically
- Rate limits suspicious traffic before it reaches your server

**Setup with Pi:**
```
"Set up Cloudflare for my domain. Configure:
- DNS pointing to Vercel (frontend) and Railway (backend)  
- SSL/TLS encryption mode: Full (strict)
- Rate limiting: 100 requests per minute per IP on /api/auth routes
- Cache rules: cache static assets for 1 year, never cache /api routes
- DDoS protection: automatic"
```

**Cost at 1M users:** Free plan handles most of this. Pro plan ($20/month) for advanced rules.

**2. Frontend â€” Next.js on Vercel**

**What:** The website users see. Next.js is React with server-side rendering built in.

**Why Next.js:**
- Pages load fast because HTML is pre-rendered on the server
- SEO works because search engines see real content (not blank page waiting for JS)
- Image optimization automatic (WebP, lazy loading, responsive sizes)
- API routes built in for simple backends
- Edge functions for ultra-fast global responses

**Why Vercel:**
- Zero config deployment (connect GitHub, auto-deploy on push)
- Global CDN built in
- Preview deployments for every PR (team can review before merge)
- Free tier handles 100K visitors/month

**Key patterns at scale:**
```
Static pages (landing, blog):  â†’ Statically generated at build time â†’ instant
Dynamic pages (dashboard):     â†’ Server-side rendered â†’ fresh data
User-specific pages (profile): â†’ Client-side render â†’ personalized
Heavy pages (reports):         â†’ Incremental static regen â†’ best of both
```

**Build with Pi:**
```
"Create a Next.js 15 project with TypeScript and Tailwind.
Set up: app router, middleware for auth, image optimization,
environment variable validation with zod,
and Vercel deployment config"
```

**3. Backend â€” Node.js + Fastify on Railway**

**What:** The server that handles business logic, authentication, and database operations.

**Why Fastify over Express:**
- 2x faster than Express (handles 2x more requests per second)
- Built-in TypeScript support
- Built-in validation and serialization
- Plugin system is cleaner

**Why Railway:**
- Simpler than AWS, Heroku-like experience but modern
- Auto-deploy from GitHub
- Scales horizontally with one click
- PostgreSQL, Redis included
- $5-20/month for small apps, scales to enterprise

**API structure:**
```
src/
â”œâ”€â”€ routes/
â”‚   â”œâ”€â”€ auth.ts          â† login, signup, refresh token
â”‚   â”œâ”€â”€ users.ts         â† user CRUD
â”‚   â””â”€â”€ [feature].ts     â† one file per feature
â”œâ”€â”€ middleware/
â”‚   â”œâ”€â”€ auth.ts          â† JWT verification
â”‚   â”œâ”€â”€ rate-limit.ts    â† rate limiting
â”‚   â””â”€â”€ validate.ts      â† request validation
â”œâ”€â”€ services/
â”‚   â”œâ”€â”€ auth.service.ts  â† business logic
â”‚   â””â”€â”€ [feature].service.ts
â”œâ”€â”€ db/
â”‚   â”œâ”€â”€ schema.ts        â† database schema
â”‚   â””â”€â”€ migrations/      â† migration files
â””â”€â”€ jobs/
    â””â”€â”€ [job].ts         â† background job handlers
```

**Build with Pi:**
```
"Create a Fastify API with TypeScript. Set up:
- JWT authentication (access token 15min, refresh token 7 days)
- Rate limiting (100 req/min general, 5 req/min for auth routes)
- Request validation with Zod
- Database connection with Prisma + PostgreSQL
- Redis connection for caching
- Error handling middleware
- Health check endpoint at /health
- Logging with Pino"
```

**4. Database â€” PostgreSQL**

**What:** The main data store. Stores everything permanently.

**Why PostgreSQL over MongoDB:**
- ACID transactions â€” money and critical data is safe
- Complex queries with JOINs â€” much more powerful than MongoDB
- Better performance for relational data (which most apps have)
- Read replicas for scaling reads
- Industry standard for serious applications

**Schema design for scale:**
```sql
-- Always add these to every table:
id          UUID PRIMARY KEY DEFAULT gen_random_uuid()
created_at  TIMESTAMP DEFAULT NOW()
updated_at  TIMESTAMP DEFAULT NOW()
deleted_at  TIMESTAMP  -- soft delete, never hard delete

-- Always index:
-- Foreign keys
-- Columns used in WHERE clauses
-- Columns used in ORDER BY
-- Columns used in JOIN conditions

-- For 1M users, partition large tables:
-- messages, events, logs â€” partition by date
-- user_activity â€” partition by user_id range
```

**Connection pooling (critical at scale):**
```
Without pooling: each request opens a new DB connection
                 PostgreSQL max ~100 connections
                 1000 concurrent users = server crashes

With PgBouncer:  1000 concurrent users â†’ 20 DB connections
                 PgBouncer manages the queue
                 No crashes, fast responses
```

**Build with Pi:**
```
"Design a PostgreSQL schema for [your app] with:
- Proper indexes on all foreign keys and query columns
- Soft delete on all tables
- UUID primary keys
- Audit timestamps (created_at, updated_at)
- Prisma schema file
- Initial migration
- Seed data for development
Run /skill:architecture-review on the schema before building"
```

**5. Redis â€” The Speed Layer**

**What:** An in-memory database. Extremely fast because it stores data in RAM, not on disk.

**Why:** Database queries take 5-50ms. Redis responses take 0.1-1ms. For frequently accessed data, Redis is 50-500x faster.

**4 things Redis does in your app:**

**5a. API Caching**
```
Request â†’ Check Redis â†’ HIT: return cached response (0.1ms)
                     â†’ MISS: query DB (20ms) â†’ store in Redis â†’ return response

Use for: user profiles, product lists, any data that doesn't change every second
TTL: 5 minutes for semi-dynamic data, 1 hour for static data
```

**5b. Session Store**
```
User logs in â†’ create session in Redis with TTL
Every request â†’ check Redis for valid session
User logs out â†’ delete session from Redis instantly

Better than JWT alone because: you can invalidate sessions immediately
```

**5c. Rate Limiting**
```
Every request â†’ increment Redis counter for this IP + endpoint
                If counter > limit â†’ reject request
                Counter auto-expires after 1 minute

This is why rate limiting is fast â€” no DB query needed
```

**5d. Job Queue (BullMQ)**
```
User action â†’ add job to Redis queue (instant)
              return success to user immediately
Background worker â†’ process job from queue (emails, notifications, etc.)

Never make users wait for emails to send or files to process
```

**Build with Pi:**
```
"Set up Redis for my app with:
- API caching middleware (cache GET requests for 5 minutes)
- Rate limiting (using Redis counters)
- BullMQ job queue for: email sending, push notifications, file processing
- Cache invalidation when data changes
- Redis connection with retry logic"
```

**6. Background Jobs â€” BullMQ**

**What:** A job queue that processes tasks asynchronously (in the background).

**Why:** Some operations take too long to do while the user is waiting:
- Sending emails: 200-500ms
- Processing images: 1-5 seconds
- Generating reports: 5-30 seconds
- Sending push notifications to 10K users: minutes

With BullMQ, you add these to a queue and return success immediately. Workers process them in the background.

**Job types:**
```
Immediate jobs:   user signup email, payment confirmation
Scheduled jobs:   weekly digest, daily report, monthly invoice
Retry jobs:       failed webhook deliveries (retry 3 times with backoff)
Batch jobs:       send notification to 1M users (process in chunks of 1000)
```

**Build with Pi:**
```
"Set up BullMQ with Redis for background jobs:
- Email queue: send transactional emails via Resend API
- Notification queue: push notifications via FCM
- Webhook queue: deliver webhooks with 3 retries and exponential backoff
- Report queue: generate PDF reports without blocking the API
Add a Bull Dashboard at /admin/jobs for monitoring"
```

**7. File Storage â€” S3 (or Cloudflare R2)**

**What:** Object storage for files â€” images, videos, documents, exports.

**Why not store files on the server:**
- Server disk fills up
- Files lost when server restarts
- Can't serve files fast globally
- Can't scale horizontally

**Cloudflare R2 vs AWS S3:**
- R2: no egress fees (you don't pay to download your own files) â€” much cheaper at scale
- R2: works with S3 SDK (same code)
- Use R2 for new projects

**Build with Pi:**
```
"Set up Cloudflare R2 file storage:
- Upload endpoint with file type validation (images only: jpg, png, webp)
- File size limit: 10MB per upload
- Auto-generate unique filename (UUID + extension)
- Return CDN URL after upload
- Delete file when user deletes their account
- Image optimization: auto-convert to WebP, resize to max 1920px"
```

**8. Authentication â€” JWT + Refresh Tokens**

**What:** Proves who the user is on every request.

**The right pattern at scale:**
```
Login â†’ Server creates:
         access_token (JWT, expires in 15 minutes)
         refresh_token (random string, stored in DB, expires in 7 days)
         
Every request â†’ send access_token in Authorization header
                Server verifies JWT (no DB query needed â€” fast!)
                
Token expires â†’ send refresh_token to /auth/refresh
                Server checks refresh_token in DB
                Issues new access_token
                
Logout â†’ delete refresh_token from DB
         access_token expires naturally after 15 minutes
         
Security: refresh tokens rotate on every use (old one deleted, new one issued)
```

**Never use:**
- Sessions stored in server memory (breaks horizontal scaling)
- Tokens that never expire (security risk)
- Storing tokens in localStorage if XSS is a risk (use httpOnly cookies)

**9. Monitoring Stack**

**At 1M users, you need to know about problems before users tell you.**

**Sentry â€” Error Tracking**
- Every unhandled error captured automatically
- Stack trace, user context, frequency, affected users count
- Alert when new error type appears
- Alert when error rate spikes

**Setup:**
```
"Integrate Sentry into the Next.js frontend and Fastify backend:
- Capture all unhandled errors
- Add user context (user ID, email) to each error
- Filter out: 404s, known bot traffic
- Alert: Slack #incidents when new error type appears
- Alert: Slack #incidents when error rate > 10 errors/minute"
```

**Datadog / Better Stack â€” Performance Monitoring**
- Response time per endpoint
- Database query times
- Redis hit rate
- Server CPU and memory
- Alert when response time > 500ms

**10. CI/CD â€” GitHub Actions**

**What:** Automated pipeline that runs tests, checks, and deploys on every push.

**Pipeline:**
```
Push to branch â†’ Run tests â†’ Run lint â†’ Security scan â†’ Deploy to preview

Push to main â†’ Run tests â†’ Run lint â†’ Security scan 
             â†’ Deploy to staging â†’ Smoke test
             â†’ Deploy to production â†’ Smoke test â†’ Notify Slack
```

**Build with Pi:**
```
"Create a GitHub Actions CI/CD pipeline:
- On every PR: run tests, lint, type check, security audit
- On merge to main: deploy to Railway (backend) and Vercel (frontend)
- Run database migrations automatically before deploy
- Run smoke tests after deploy
- Rollback automatically if smoke tests fail
- Notify Slack #deployments on success or failure"
```

**SCALING MILESTONES**

**0 â†’ 1,000 users**
- Single server, single database
- No Redis needed yet
- Vercel free tier + Railway hobby plan
- Cost: ~$10/month

**1,000 â†’ 10,000 users**
- Add Redis for caching and sessions
- Add background job queue
- Monitor slow queries, add indexes
- Cost: ~$50/month

**10,000 â†’ 100,000 users**
- Add PostgreSQL read replica
- Add CDN for all static assets
- Scale Railway to multiple instances
- Add rate limiting everywhere
- Cost: ~$200/month

**100,000 â†’ 1,000,000 users**
- Database connection pooling (PgBouncer)
- Horizontal scaling (multiple API servers)
- Partition large database tables
- Regional deployments for lower latency
- Cost: ~$1,000-5,000/month

**THE 1M USER CHECKLIST**

Before launch, verify:
- [ ] Load tested with 10x expected peak traffic
- [ ] Database queries all under 100ms at load
- [ ] Redis cache hit rate above 80%
- [ ] No single points of failure
- [ ] Monitoring and alerting configured
- [ ] Incident response plan documented
- [ ] Database backup tested and verified
- [ ] CDN serving all static assets
- [ ] Rate limiting on all public endpoints
- [ ] Security audit passed

*This architecture is battle-tested. Companies like Notion, Linear, and Railway started with this exact pattern.*
*Build it right the first time.*
