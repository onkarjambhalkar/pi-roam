Stack Architecture - 1 Million User Scale
Author: Onkar Jambhalkar
Date: January 1, 2027


The Goal

Build a product that can grow from 0 to 1 million users without rewriting the architecture.
Most startups rewrite at 10,000 users because they chose the wrong foundation.
This doc gives you the right foundation from day 1.


THE FULL STACK OVERVIEW

User accesses the app from browser or mobile.
Request goes to Cloudflare which handles CDN, DDoS protection, and SSL.
Cloudflare routes to two destinations.
Static pages and assets go directly from Cloudflare edge servers worldwide.
API requests go to the Backend running on Railway.
Backend connects to PostgreSQL as the main database.
Backend connects to Redis for caching and job queues.
Backend connects to S3 for file storage.
Background Jobs run through BullMQ using Redis.


EACH LAYER EXPLAINED


1. Cloudflare - The Shield

What: Sits between the internet and your servers. Handles 100 million+ requests per day for companies worldwide.

Why: Without this, your server handles every request. With Cloudflare, 80 percent of requests are served from the nearest edge location, instant responses, and your server never sees them.

What it does at 1 million users:
Serves static files from 150+ global locations, so users get fast load times regardless of location.
Blocks DDoS attacks automatically before they reach your server.
Manages SSL certificates automatically.
Rate limits suspicious traffic before it reaches your server.

Setup with Pi:
"Set up Cloudflare for my domain. Configure DNS pointing to Vercel for frontend and Railway for backend. Set SSL to Full strict mode. Add rate limiting of 100 requests per minute per IP on auth routes. Cache static assets for 1 year and never cache API routes."

Cost at 1 million users: Free plan handles most of this. Pro plan at 20 dollars per month for advanced rules.


2. Frontend - Next.js on Vercel

What: The website users see. Next.js is React with server-side rendering built in.

Why Next.js:
Pages load fast because HTML is pre-rendered on the server.
SEO works because search engines see real content, not a blank page waiting for JavaScript.
Image optimization is automatic with WebP conversion, lazy loading, and responsive sizes.
Edge functions for ultra-fast global responses.

Why Vercel:
Zero config deployment. Connect GitHub and it auto-deploys on every push.
Global CDN built in.
Preview deployments for every PR so team can review before merging.
Free tier handles 100,000 visitors per month.

How different page types work at scale:
Landing page and blog: statically generated at build time, instant load.
User dashboard: server-side rendered, fresh data on every request.
User profile: client-side rendered, personalized per user.
Heavy reports: incremental static regeneration, best of both worlds.

Build with Pi:
"Create a Next.js 15 project with TypeScript and Tailwind. Set up app router, middleware for authentication, image optimization, environment variable validation with zod, and Vercel deployment config."


3. Backend - Node.js plus Fastify on Railway

What: The server that handles business logic, authentication, and database operations.

Why Fastify over Express:
Fastify is 2 times faster than Express, handling 2 times more requests per second.
Built-in TypeScript support.
Built-in validation and serialization.
Cleaner plugin system.

Why Railway:
Simpler than AWS with a Heroku-like experience but modern.
Auto-deploys from GitHub.
Scales horizontally with one click.
PostgreSQL and Redis included.
Costs 5 to 20 dollars per month for small apps and scales to enterprise.

API folder structure:
routes folder contains auth.ts for login and signup and refresh, users.ts for user operations, and one file per feature.
middleware folder contains auth.ts for JWT verification, rate-limit.ts, and validate.ts.
services folder contains business logic files, one per feature.
db folder contains schema.ts and migrations folder.
jobs folder contains background job handlers.

Build with Pi:
"Create a Fastify API with TypeScript. Set up JWT authentication with 15 minute access tokens and 7 day refresh tokens, rate limiting of 100 requests per minute generally and 5 per minute for auth routes, request validation with Zod, database connection with Prisma and PostgreSQL, Redis connection for caching, error handling middleware, health check at /health, and logging with Pino."


4. Database - PostgreSQL

What: The main data store. Stores everything permanently.

Why PostgreSQL over MongoDB:
ACID transactions keep money and critical data safe.
Complex queries with JOINs are much more powerful than MongoDB.
Better performance for relational data which most apps have.
Read replicas for scaling read traffic.
Industry standard for serious applications.

Rules for every table:
Always add id as UUID primary key.
Always add created_at timestamp.
Always add updated_at timestamp.
Always add deleted_at timestamp for soft delete, never hard delete user data.

Always add indexes on:
All foreign keys.
Columns used in WHERE clauses.
Columns used in ORDER BY.
Columns used in JOIN conditions.

Connection pooling is critical at scale:
Without pooling, each request opens a new database connection.
PostgreSQL supports about 100 maximum connections.
At 1000 concurrent users without pooling, the server crashes.
With PgBouncer, 1000 concurrent users use only 20 database connections.
PgBouncer manages the queue and prevents crashes.

Build with Pi:
"Design a PostgreSQL schema for my app with proper indexes on all foreign keys and query columns, soft delete on all tables, UUID primary keys, audit timestamps, Prisma schema file, initial migration, and seed data for development. Run /skill:architecture-review on the schema before building."


5. Redis - The Speed Layer

What: An in-memory database. Extremely fast because it stores data in RAM, not on disk.

Why: Database queries take 5 to 50 milliseconds. Redis responses take 0.1 to 1 millisecond. For frequently accessed data, Redis is 50 to 500 times faster.

4 things Redis does in your app:

API Caching:
Request arrives, check Redis first.
If found in Redis, return cached response in 0.1 milliseconds.
If not found, query database in 20 milliseconds, store result in Redis, return response.
Use for user profiles, product lists, any data that does not change every second.
Set TTL of 5 minutes for semi-dynamic data and 1 hour for static data.

Session Store:
User logs in, create session in Redis with expiry time.
Every request checks Redis for valid session.
User logs out, delete session from Redis instantly.
Better than JWT alone because you can invalidate sessions immediately.

Rate Limiting:
Every request increments a Redis counter for that IP and endpoint.
If counter exceeds limit, reject the request.
Counter auto-expires after 1 minute.
No database query needed, so rate limiting is fast.

Job Queue with BullMQ:
User action adds job to Redis queue instantly.
Return success to user immediately.
Background worker processes job from queue.
Emails, notifications, and file processing happen without making users wait.

Build with Pi:
"Set up Redis for my app with API caching middleware that caches GET requests for 5 minutes, rate limiting using Redis counters, BullMQ job queue for email sending and push notifications and file processing, cache invalidation when data changes, and Redis connection with retry logic."


6. Background Jobs - BullMQ

What: A job queue that processes tasks asynchronously in the background.

Why: Some operations take too long to do while the user is waiting.
Sending emails takes 200 to 500 milliseconds.
Processing images takes 1 to 5 seconds.
Generating reports takes 5 to 30 seconds.
Sending push notifications to 10,000 users takes minutes.

With BullMQ, add these to a queue and return success immediately. Workers process them in the background.

Job types:
Immediate jobs: user signup email, payment confirmation.
Scheduled jobs: weekly digest, daily report, monthly invoice.
Retry jobs: failed webhook deliveries with 3 retries and backoff.
Batch jobs: send notification to 1 million users in chunks of 1000.

Build with Pi:
"Set up BullMQ with Redis for background jobs. Email queue sends transactional emails via Resend API. Notification queue sends push notifications via FCM. Webhook queue delivers webhooks with 3 retries and exponential backoff. Report queue generates PDF reports without blocking the API. Add Bull Dashboard at /admin/jobs for monitoring."


7. File Storage - Cloudflare R2

What: Object storage for files including images, videos, documents, and exports.

Why not store files on the server:
Server disk fills up over time.
Files are lost when server restarts or scales.
Cannot serve files fast globally from one location.
Cannot scale horizontally with files on one server.

Cloudflare R2 vs AWS S3:
R2 has no egress fees, you do not pay to download your own files, much cheaper at scale.
R2 works with the S3 SDK so the code is the same.
Use R2 for new projects.

Build with Pi:
"Set up Cloudflare R2 file storage with an upload endpoint that validates file types allowing only jpg, png, and webp images, a 10MB file size limit, auto-generated unique filenames using UUID plus extension, returning CDN URL after upload, deleting files when user deletes their account, and auto-converting to WebP with maximum 1920px width."


8. Authentication - JWT plus Refresh Tokens

The right pattern at scale:

User logs in.
Server creates an access token, which is a JWT that expires in 15 minutes.
Server creates a refresh token, which is a random string stored in database that expires in 7 days.

Every request:
Client sends access token in Authorization header.
Server verifies JWT signature without a database query, which is fast.

When access token expires:
Client sends refresh token to /auth/refresh endpoint.
Server checks refresh token in database.
Server issues new access token.

Logout:
Server deletes refresh token from database.
Access token expires naturally after 15 minutes.

Security detail:
Refresh tokens rotate on every use.
Old token is deleted and new token is issued.

Never use:
Sessions stored in server memory because this breaks horizontal scaling.
Tokens that never expire because this is a security risk.
Storing tokens in localStorage if XSS is a concern, use httpOnly cookies instead.


9. Error Tracking - Sentry

At 1 million users you need to know about problems before users tell you.

What Sentry does:
Captures every unhandled error automatically.
Shows stack trace, user context, error frequency, and affected users count.
Alerts when a new error type appears.
Alerts when error rate spikes.

Setup with Pi:
"Integrate Sentry into the Next.js frontend and Fastify backend. Capture all unhandled errors, add user context with user ID and email to each error, filter out 404 errors and known bot traffic, and alert to Slack #incidents when a new error type appears or error rate exceeds 10 per minute."


10. CI/CD - GitHub Actions

What: Automated pipeline that runs tests, checks, and deploys on every push.

Pipeline for feature branches:
Push to branch triggers tests, lint check, type check, and security audit.

Pipeline for main branch:
Tests pass, then lint passes, then security audit passes, then deploy to staging, then smoke test on staging, then deploy to production, then smoke test on production, then notify team on Slack.

Build with Pi:
"Create a GitHub Actions CI/CD pipeline. On every PR run tests and lint and type check and security audit. On merge to main deploy to Railway backend and Vercel frontend, run database migrations before deploy, run smoke tests after deploy, rollback automatically if smoke tests fail, and notify Slack #deployments on success or failure."


SCALING MILESTONES

0 to 1,000 users:
Single server, single database, no Redis needed yet.
Vercel free tier plus Railway hobby plan.
Cost is about 10 dollars per month.

1,000 to 10,000 users:
Add Redis for caching and sessions.
Add background job queue.
Monitor slow queries and add indexes where needed.
Cost is about 50 dollars per month.

10,000 to 100,000 users:
Add PostgreSQL read replica.
Add CDN for all static assets.
Scale Railway to multiple instances.
Add rate limiting everywhere.
Cost is about 200 dollars per month.

100,000 to 1,000,000 users:
Database connection pooling with PgBouncer.
Horizontal scaling with multiple API servers.
Partition large database tables.
Regional deployments for lower latency.
Cost is about 1,000 to 5,000 dollars per month.


THE 1 MILLION USER CHECKLIST

Before launch, verify all of these:

Load tested with 10 times expected peak traffic.
Database queries all under 100 milliseconds at load.
Redis cache hit rate above 80 percent.
No single points of failure in the architecture.
Monitoring and alerting configured and tested.
Incident response plan documented.
Database backup tested and verified to restore correctly.
CDN serving all static assets.
Rate limiting on all public endpoints.
Security audit passed with no critical issues.

This architecture is battle-tested. Companies like Notion, Linear, and Railway started with this exact pattern. Build it right the first time.
