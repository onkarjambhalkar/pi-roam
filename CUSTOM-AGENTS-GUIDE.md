Custom Agents Guide - Build Your Own AI Workforce
Author: Onkar Jambhalkar
Date: January 1, 2027


What is a Custom Agent?

A custom agent is a Pi workflow or extension you build yourself for your specific business needs.
Unlike packages built by others, custom agents know your codebase, your team rules, and your business logic.
Think of it as hiring a specialist employee who only does one thing but does it perfectly every time.


THE 4 AGENTS TO BUILD


Agent 1: Issue Triage Agent

What it does:
Reads new GitHub issues every hour. Categorizes them automatically. Assigns priority. Creates branches for critical bugs. Posts a summary to Slack. Your team wakes up knowing exactly what needs to be done.

Why you need it:
At scale, issues pile up fast. Manually reading and triaging 50 issues a day wastes senior developer time. This agent does it in seconds.

How it works:
GitHub Issues come in, agent reads them, categorizes each one, assigns priority, creates branch for P1 issues, then posts to Slack.

Build it in Pi - paste this prompt:
"Build a Pi extension called issue-triage that connects to GitHub MCP to read all open issues from my repo, categorizes each issue as bug, feature, security, performance, or documentation, assigns priority 1 to 5 based on keywords where P1 is for crash, down, security, data loss, payment, urgent and P5 is for idea, maybe, consider, would be nice, automatically creates a branch named fix/issue-number-short-title for P1 issues, generates a triage report, and posts the report to Slack via composio-x-pi. Schedule it to run every hour using pi-schedule-prompt."

Use it manually:
    /skill:issue-triage


Agent 2: Code Quality Agent

What it does:
Runs automatically on every pull request. Checks code quality, security, and performance. Posts findings as PR comments. Sets PR status to failed if critical issues are found. Your team gets feedback in minutes, not days.

Why you need it:
Code reviews take hours. Junior developers miss security issues. Senior developers are bottlenecked. This agent catches 80 percent of issues before human review even starts.

How it works:
PR is opened, GitHub webhook triggers the agent, agent runs three skill checks, posts inline comments, then sets PR status to pass or fail.

Build it in Pi - paste this prompt:
"Build a Pi extension called code-quality-agent that triggers when a new PR is opened or updated via GitHub MCP, runs a security check for hardcoded secrets and SQL injection, runs a performance check for N+1 queries and missing indexes, runs a code quality check for functions over 30 lines and missing error handling, posts findings as inline PR comments at exact line numbers, adds a summary comment with total issues and overall score out of 100, and sets PR check status to PASS when no critical issues, FAIL when any critical issue found which blocks merge, or WARNING for only medium and low issues."

Result in GitHub:
Every PR automatically gets inline comments.
Critical security issues block the PR from merging.
Developers fix issues before human review even starts.


Agent 3: Incident Response Agent

What it does:
When Sentry detects an error in production, this agent immediately reads the error, finds the related code, creates an incident branch, and for known error patterns attempts an automatic fix. Your response time goes from hours to minutes.

Why you need it:
At 1 million users, production errors happen. Every minute of downtime means lost users and lost money. Automated first response buys time while humans wake up.

How it works:
Sentry alert fires, webhook triggers agent, agent reads error details, finds related code, creates incident branch, attempts fix for known patterns, notifies team on Slack.

Build it in Pi - paste this prompt:
"Build a Pi extension called incident-response that receives Sentry error webhooks via composio-x-pi, reads the error message and stack trace, uses filesystem MCP to find and read the related source file, creates an incident branch named incident/sentry-errorid-date, classifies the error type and attempts automatic fix for known patterns like null pointer errors getting a null check added, creates a PR with the fix if auto-fix was applied, and always posts to Slack #incidents with the error summary, affected users count, branch created, and auto-fix status. The agent must never deploy automatically. Human approval is required for all production deploys."

Example Slack message from this agent:
    INCIDENT 1234
    Error: Cannot read property id of undefined
    File: src/api/users.js line 142
    Affected users: approximately 2400 in last 15 minutes
    Branch: incident/sentry-1234-2027-01-01
    Auto-fix: Null check added, PR 89 ready for review


Agent 4: Daily Standup Agent

What it does:
Every morning at 9am, reads all activity from the last 24 hours including commits, PRs, issues, and Slack messages, then writes a structured standup summary per developer and posts it to #standup. No one has to write standup manually.

Why you need it:
Standups waste 15 minutes per developer per day. At a 5-person team that is 75 minutes daily, over 6 hours per week of time that could be spent coding instead.

How it works:
9am timer fires, agent reads GitHub activity for each developer, reads Linear or Jira tickets, generates standup per developer, adds team summary, posts to Slack #standup.

Build it in Pi - paste this prompt:
"Build a scheduled Pi task called daily-standup that runs at 9am every weekday. For each developer read commits pushed, PRs opened and reviewed and merged, and issues closed from the last 24 hours. Generate a standup entry per developer showing Done, In Progress, and Blockers. Add a team summary showing total commits, PRs merged, PRs waiting review, and open P1 issues. Post the full standup to Slack #standup channel and pin the message. Schedule using pi-schedule-prompt with cron 0 9 every Monday through Friday."


HOW TO BUILD AGENTS - Step by Step

Method 1: Ask Pi to Build It (Easiest)

1. Open Pi in your project folder.
2. Paste the build prompt from above.
3. Pi writes the extension file.
4. Pi tests it.
5. Pi installs it.

Just paste:
"Build the issue-triage agent as described. Use GitHub MCP for issues and composio-x-pi for Slack. Test it on my pi-roam repo."


Method 2: Build the Extension File Yourself

Extension file structure:
    // .pi/extensions/my-agent.ts
    import type { Extension } from "@earendil-works/pi-coding-agent";

    export default function(): Extension {
      return {
        name: "my-agent",

        async before_turn(ctx) {
          // Runs before every Pi turn
          // Add context, read data, prepare tools
        },

        async after_turn(ctx) {
          // Runs after every Pi turn
          // Save results, send notifications, update state
        },

        tools: [{
          name: "my_custom_tool",
          description: "What this tool does",
          parameters: {},
          async execute(params, ctx) {
            // Tool logic here
            return result;
          }
        }]
      };
    }

Load and test without installing:
    pi -e .pi/extensions/my-agent.ts

Install permanently:
    pi install .pi/extensions/my-agent.ts


Method 3: pi-extensible-workflows for Pipelines

For multi-step deterministic workflows where order matters:
"Using pi-extensible-workflows, create a pipeline where Step 1 Research Agent reads the requirements and existing code, Step 2 Build Agent writes the implementation, Step 3 Review Agent runs security-audit and performance-check skills, Step 4 PR Agent creates the pull request with full description."


AGENT COMMUNICATION PATTERNS

Sequential pattern - one after another:
Research Agent passes results to Build Agent which passes to Review Agent.
Use when each step needs the previous step's output.

Parallel pattern - at the same time:
Multiple agents work independently and results are merged at the end.
Use when agents work on independent parts like frontend, backend, and tests.

Fan-out then Fan-in pattern:
One trigger starts multiple specialized agents, their results merge into one report.
Use for comprehensive code review from multiple angles simultaneously.

Event-Driven pattern:
External events trigger agents automatically.
Sentry alert triggers incident agent.
GitHub PR triggers quality agent.
9am timer triggers standup agent.
Use for automated responses to external events.


AGENT SAFETY RULES

Never auto-deploy. Agents can create PRs but never merge or deploy to production.
Always log. Every agent action logged to a file for audit purposes.
Fail safe. If agent fails it notifies humans, never fails silently.
Read before write. Agents read and analyze before making any changes.
One task per agent. Agents that do too many things are hard to debug and fix.
Human checkpoint. Any action affecting production needs human approval.


QUICK REFERENCE

Issue Triage Agent: triggered every hour or manually, output is Slack summary plus branches, build time 2 to 3 hours.
Code Quality Agent: triggered on every PR, output is inline PR comments, build time 3 to 4 hours.
Incident Response Agent: triggered by Sentry webhook, output is branch plus PR plus Slack alert, build time 4 to 5 hours.
Daily Standup Agent: triggered at 9am weekdays, output is Slack standup post, build time 1 to 2 hours.

Build them in this order. Each one is simpler with the previous one's learnings.
