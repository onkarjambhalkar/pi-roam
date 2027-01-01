**Custom Agents Guide â€” Build Your Own AI Workforce**
**Author:** Onkar Jambhalkar | **Date:** January 1, 2027

**What is a Custom Agent?**

A custom agent is a Pi workflow or extension you build yourself for your specific business needs.
Unlike packages (built by others), custom agents know YOUR codebase, YOUR team rules, and YOUR business logic.

Think of it as hiring a specialist employee who only does one thing â€” but perfectly, every time.

**THE 4 AGENTS TO BUILD**

**Agent 1: Issue Triage Agent ðŸŽ¯**

**What it does:**
Reads new GitHub issues every hour. Categorizes them automatically. Assigns priority. Creates branches for critical bugs. Posts summary to Slack. Your team wakes up knowing exactly what needs to be done.

**Why you need it:**
At scale, issues pile up fast. Manually reading and triaging 50 issues a day wastes senior developer time. This agent does it in seconds.

**How it works:**
```
GitHub Issues â†’ Read â†’ Categorize â†’ Prioritize â†’ Create Branch â†’ Slack Notification
```

**Build it in Pi â€” paste this prompt:**
```
Build a Pi extension called "issue-triage" that:

1. Connects to GitHub MCP to read all open issues from my repo
2. Categorizes each issue as: bug / feature / security / performance / documentation
3. Assigns priority 1-5 based on these keywords:
   - P1 (Critical): "crash", "down", "security", "data loss", "payment", "urgent"
   - P2 (High): "error", "broken", "fail", "cannot", "wrong"
   - P3 (Medium): "slow", "improve", "add", "change", "update"
   - P4 (Low): "typo", "style", "minor", "suggestion"
   - P5 (Nice to have): "idea", "maybe", "consider", "would be nice"
4. For P1 issues: automatically create a branch named fix/issue-{number}-{short-title}
5. Generate a triage report with: issue number, title, category, priority, assignee suggestion
6. Post the report to Slack #engineering channel via composio-x-pi

Schedule it to run every hour using pi-schedule-prompt.
Output the report in a clean table format.
```

**Use it manually:**
```
/skill:issue-triage
```

**Files it creates:**
```
.pi/extensions/issue-triage.ts    â† the agent logic
.pi/skills/issue-triage/SKILL.md  â† manual trigger
```

**Agent 2: Code Quality Agent ðŸ”**

**What it does:**
Runs automatically on every pull request. Checks code quality, security, and performance. Posts findings as PR comments. Sets PR status to failed if critical issues are found. Your team gets feedback in minutes, not days.

**Why you need it:**
Code reviews take hours. Junior developers miss security issues. Senior developers are bottlenecked. This agent catches 80% of issues before human review even starts.

**How it works:**
```
PR Opened â†’ GitHub Webhook â†’ Pi Agent â†’ Run 3 Skills â†’ Post Comments â†’ Set Status
```

**Build it in Pi â€” paste this prompt:**
```
Build a Pi extension called "code-quality-agent" that hooks into GitHub PRs:

1. Triggers when a new PR is opened or updated (via GitHub MCP)
2. Runs these checks on the changed files:
   a. Security check: hardcoded secrets, SQL injection, XSS, missing auth
   b. Performance check: N+1 queries, missing indexes, large payloads
   c. Code quality: functions over 30 lines, missing error handling, console.logs
   d. Test coverage: are there tests for new functions?
3. Posts findings as inline PR comments at the exact line numbers
4. Adds a summary comment with: total issues found, breakdown by severity, overall score /100
5. Sets PR check status to:
   - PASS: no critical/high issues
   - FAIL: any critical issue found (blocks merge)
   - WARNING: only medium/low issues

Use filesystem MCP to read the changed files.
Use GitHub MCP to post comments and set status.
```

**Result in GitHub:**
- Every PR automatically gets inline comments
- Critical security issues block the PR from merging
- Developers fix issues before human review

**Agent 3: Incident Response Agent ðŸš¨**

**What it does:**
When Sentry detects an error in production, this agent immediately: reads the error, finds the related code, creates an incident branch, and for known error patterns attempts an automatic fix. Your response time goes from hours to minutes.

**Why you need it:**
At 1M users, production errors happen. Every minute of downtime = lost users + lost money. Automated first response buys time while humans wake up.

**How it works:**
```
Sentry Alert â†’ Webhook â†’ Pi Agent â†’ Find Code â†’ Create Branch â†’ Attempt Fix â†’ Notify Team
```

**Build it in Pi â€” paste this prompt:**
```
Build a Pi extension called "incident-response" that:

1. Receives Sentry error webhooks (via composio-x-pi Sentry integration)
2. Reads the error: message, stack trace, affected file, line number, frequency
3. Uses filesystem MCP to find and read the related source file
4. Creates an incident branch: incident/sentry-{error-id}-{date}
5. Classifies the error type and attempts automatic fix for known patterns:
   - "Cannot read property of undefined" â†’ add null check
   - "Unauthorized" â†’ check auth middleware is applied to route
   - "Connection refused" â†’ add retry logic with backoff
   - "Query timeout" â†’ add query timeout and index suggestion
   - Unknown errors â†’ create detailed incident report for human
6. If auto-fix applied: create PR with fix, add Sentry error link in description
7. Always posts to Slack #incidents: error summary, affected users count, branch created, auto-fix status
8. Creates GitHub issue tagged "incident" with full details

The agent should NEVER deploy automatically â€” only create the branch and PR.
Human approval required for all production deploys.
```

**Slack message example:**
```
ðŸš¨ INCIDENT #1234
Error: Cannot read property 'id' of undefined
File: src/api/users.js:142
Affected users: ~2,400 (last 15 min)
Branch: incident/sentry-1234-2027-01-01
Auto-fix: âœ… Null check added â€” PR #89 ready for review
```

**Agent 4: Daily Standup Agent ðŸ“Š**

**What it does:**
Every morning at 9am, reads all activity from the last 24 hours â€” commits, PRs, issues, Slack messages â€” and writes a structured standup summary per developer. Posts to #standup. No one has to write standup manually.

**Why you need it:**
Standups waste 15 minutes per developer per day. At a 5-person team that's 75 minutes daily = 6+ hours per week of time that could be coding.

**How it works:**
```
9am Trigger â†’ Read GitHub (commits, PRs, issues) â†’ Read Slack â†’ Generate Summary â†’ Post to #standup
```

**Build it in Pi â€” paste this prompt:**
```
Build a scheduled Pi task called "daily-standup" that runs at 9am every weekday:

1. For each developer on the team, read from last 24 hours:
   - GitHub: commits pushed (with messages), PRs opened/reviewed/merged, issues closed
   - Linear/Jira (via composio): tickets moved to Done or In Review
   
2. Generate a standup entry per developer in this format:
   **[Name] â€” [Date]**
   âœ… Done: [list of completed work]
   ðŸ”„ In Progress: [current PRs, open issues assigned]
   ðŸš§ Blockers: [any PR waiting review >24h, failing CI, unresolved comments]

3. Add a team summary:
   - Total commits: X
   - PRs merged: X  
   - PRs waiting review: X (with names)
   - Open P1 issues: X

4. Post the full standup to Slack #standup channel
5. Pin the message so it's easy to find

Schedule with pi-schedule-prompt: "0 9 * * 1-5" (9am, Monday-Friday)
```

**HOW TO BUILD AGENTS â€” Step by Step**

**Method 1: Ask Pi to Build It (Easiest)**

1. Open Pi in your project folder
2. Paste the build prompt from above
3. Pi writes the extension file
4. Pi tests it
5. Pi installs it

```
"Build the issue-triage agent as described. 
Use GitHub MCP for issues and composio-x-pi for Slack.
Test it on my pi-roam repo."
```

**Method 2: Build the Extension File Yourself**

Extension file structure:
```typescript
// .pi/extensions/my-agent.ts
import type { Extension } from "@earendil-works/pi-coding-agent";

export default function(): Extension {
  return {
    name: "my-agent",
    
    // Runs before every Pi turn
    async before_turn(ctx) {
      // Add context, read data, prepare tools
    },
    
    // Runs after every Pi turn  
    async after_turn(ctx) {
      // Save results, send notifications, update state
    },
    
    // Add custom tools Pi can use
    tools: [{
      name: "my_custom_tool",
      description: "What this tool does",
      parameters: { /* JSON Schema */ },
      async execute(params, ctx) {
        // Tool logic here
        return result;
      }
    }]
  };
}
```

Load and test without installing:
```
pi -e .pi/extensions/my-agent.ts
```

Install permanently:
```
pi install .pi/extensions/my-agent.ts
```

**Method 3: pi-extensible-workflows (For Pipelines)**

For multi-step deterministic workflows where order matters:
```
"Using pi-extensible-workflows, create a pipeline:
Step 1 (Research Agent): read the requirements and existing code
Step 2 (Build Agent): write the implementation
Step 3 (Review Agent): run security-audit and performance-check skills
Step 4 (PR Agent): create the pull request with full description"
```

**AGENT COMMUNICATION PATTERNS**

**Pattern 1: Sequential (one after another)**
```
Agent 1 â†’ Agent 2 â†’ Agent 3
Research â†’ Build â†’ Review
```
Use when: each step needs the previous step's output

**Pattern 2: Parallel (at the same time)**
```
Agent 1 â”€â”
Agent 2 â”€â”¼â†’ Merge Results
Agent 3 â”€â”˜
```
Use when: agents work on independent parts (frontend + backend + tests)

**Pattern 3: Fan-out then Fan-in**
```
         â”Œâ†’ Security Agent â”€â”
Trigger â”€â”¼â†’ Performance Agent â”¼â†’ Report Agent â†’ PR Comment
         â””â†’ Quality Agent â”€â”€â”˜
```
Use for: comprehensive code review from multiple angles simultaneously

**Pattern 4: Event-Driven**
```
Sentry Alert â†’ Incident Agent â†’ [Fix Agent OR Notify Agent]
GitHub PR â†’ Quality Agent â†’ [Pass OR Block]
9am Timer â†’ Standup Agent â†’ Slack
```
Use for: automated responses to external events

**AGENT SAFETY RULES**

1. **Never auto-deploy** â€” agents can create PRs, never merge or deploy
2. **Always log** â€” every agent action logged to a file for audit
3. **Fail safe** â€” if agent fails, it notifies humans, never silently fails
4. **Read before write** â€” agents read and analyze before making any changes
5. **One task per agent** â€” agents that do too many things are hard to debug
6. **Human checkpoint** â€” any action affecting production needs human approval

**QUICK REFERENCE**

| Agent | Trigger | Output | Build Time |
|---|---|---|---|
| Issue Triage | Every hour / manual | Slack summary + branches | 2-3 hours |
| Code Quality | Every PR | Inline PR comments | 3-4 hours |
| Incident Response | Sentry webhook | Branch + PR + Slack alert | 4-5 hours |
| Daily Standup | 9am weekdays | Slack standup post | 1-2 hours |

Build them in this order. Each one is simpler with the previous one's learnings.
