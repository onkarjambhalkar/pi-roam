---
name: deployment-checklist
description: Complete pre-deployment verification checklist for production releases. Covers code, environment, infrastructure, and post-deploy monitoring.
---

Run through every item before any production deployment. Do not skip items. If uncertain, check before proceeding.

**CODE READINESS:**
- [ ] All tests passing in CI pipeline
- [ ] No failing lint errors or type errors
- [ ] Security audit skill run — no CRITICAL issues
- [ ] Performance check skill run — no HIGH issues
- [ ] PR reviewed and approved by at least one other developer
- [ ] No debug code, console.logs, or TODO comments without ticket numbers
- [ ] git diff is clean — no unintended files included
- [ ] CHANGELOG or PR description explains what changed and why

**ENVIRONMENT:**
- [ ] All new environment variables added to production environment
- [ ] All new environment variables added to .env.example
- [ ] Database migrations written, tested locally, and ready to run
- [ ] Rollback plan documented — how to undo this deploy if it fails
- [ ] Feature flags configured if this is a gradual rollout

**INFRASTRUCTURE:**
- [ ] Load test run — can production handle expected traffic spike?
- [ ] Monitoring dashboards set up for new features
- [ ] Alerting configured — will the team know if something breaks?
- [ ] Error tracking (Sentry) connected and tested
- [ ] Logs flowing to logging service (not just console)
- [ ] Health check endpoint returning 200 after deploy
- [ ] SSL certificate valid and not expiring within 30 days
- [ ] CDN cache invalidated if static assets changed
- [ ] Database backup taken before running migrations

**POST-DEPLOY VERIFICATION (first 15 minutes):**
- [ ] Smoke test: manually test the core user flow on production
- [ ] Check Sentry — error rate should not spike
- [ ] Check monitoring — response times should be normal
- [ ] Check logs — no unexpected errors or warnings
- [ ] Notify team in Slack with: what deployed, any known issues, who to contact

**IF SOMETHING BREAKS:**
1. Don't panic — execute the rollback plan
2. Notify the team immediately
3. Do NOT try to fix forward under pressure — rollback first, fix later
4. Document what happened for the post-mortem

Output PASS / FAIL for each section. Block deployment if any item in CODE READINESS or INFRASTRUCTURE is FAIL.
