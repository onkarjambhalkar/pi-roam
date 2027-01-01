My Pi Setup Journey
Author: Onkar Jambhalkar
Date: January 1, 2027
Goal: Go from zero to pro with Pi AI coding agent in one day


What is Pi?

Pi is an open-source AI coding agent built by Earendil Works. You talk to it in plain English and it reads your files, writes code, runs commands, and connects to external services, all from your terminal. Think of it as a senior developer sitting next to you 24 hours a day.


The Journey Overview

Install, then login, then build the first app, then push to GitHub, then set up AGENTS.md, then install packages, then connect MCP tools, then build custom skills, then reach pro level.


Phase 1: Installation

What I did:
Downloaded Pi using a PowerShell command on Windows 11.

    irm https://pi.dev/install.ps1 | iex

Problem I hit:
Pi was not recognized in the VS Code terminal even after install.

Why it happened:
The terminal was opened before Pi was installed, so it had the old PATH without Pi's folder.

Fix:
    $env:Path += ";$HOME\.pi\agent\bin"
    pi --version

Permanent fix: Close VS Code completely and reopen it.

Result: Pi v1.12.0 running successfully.


Phase 2: Login and Model Selection

Flow: Open pi, then type /login, select provider, then type /model, select model.

Providers I tried:
Google Gemini free tier worked but gave 503 errors under high demand.
Switched to Claude Opus which is much more stable and powerful.

Model selection tip:
Always check /model list and pick the most capable stable model available.

Result: Claude Opus connected successfully.


Phase 3: First App - To-Do App

What I asked Pi:
Make a simple to-do app in one index.html file

What Pi built in under 2 minutes:
Add and delete tasks.
Check off tasks with strike-through styling.
Filter by All, Active, and Completed.
Clear completed tasks button.
Auto-save to localStorage so data persists.
Dark UI with zero external dependencies.

Result: index.html working in the browser.


Phase 4: GitHub Push

Flow: Create GitHub repo, git init, git add, commit, push.

Commands used:
    git init
    git add .
    git commit -m "feat: to-do app and Pi setup guide"
    git branch -M main
    git remote add origin https://github.com/onkarjambhalkar/pi-roam.git
    git push -u origin main

Live repo: https://github.com/onkarjambhalkar/pi-roam

Result: Code live on GitHub.


Phase 5: AGENTS.md - Master Rules

What is AGENTS.md?
A file that Pi reads automatically in every project. It sets the rules for how Pi should think, code, and behave, like giving a new developer a company handbook on day one.

What my AGENTS.md covers:
Identity: think like a senior developer.
Project Map: read before touching anything.
Before Every Task: plan first, code second.
Code Rules: clean, commented, single-purpose functions.
Git Rules: branches, commits, no secrets.
Security Rules: env vars, sanitize inputs.
Testing Rules: write tests, run before commit.
Workflow: feature, bugfix, and refactor flows.
Never Do list: rm -rf, hardcoded secrets, skip tests.
Always Do list: env vars, error handling, mobile-first.
Architecture: separate concerns, service layer pattern.
Dependencies: minimal, no vulnerabilities.
Code Review Checklist: 7-point PR checklist.
Stack Defaults: React, Node, Postgres, Vercel.
Multi-Agent Rules: parallel agents, git worktrees.
Documentation: README, API docs, .env.example.

Result: Pi now codes like a company developer.


Phase 6: Pi Packages

What are packages?
Extensions that give Pi new superpowers. Install once and they work forever.

What I installed:

cc-safety-net: Blocks dangerous commands like rm -rf from running accidentally.
Install: pi install npm:cc-safety-net

pi-web-access: Pi can search the web, fetch URLs, and clone GitHub repos.
Install: pi install npm:pi-web-access

pi-subagents: Spawn multiple agents working in parallel on one task.
Install: pi install npm:pi-subagents

billion-context: Compresses conversation history so long sessions work better.
Install: pi install npm:billion-context

pi-lens: LSP diagnostics run in real-time as Pi writes code.
Install: pi install npm:pi-lens

context-mode: Keeps large logs out of Pi's memory for cleaner sessions.
Install: pi install npm:context-mode

openwiki: Automatically generates documentation for your codebase.
Install: pi install npm:openwiki

modern-web-guidance: Keeps Pi updated on latest web best practices.
Install: pi install npm:modern-web-guidance

composio-x-pi: Connects Pi to 2000+ apps like Slack, GitHub, Notion, Gmail.
Install: pi install npm:composio-x-pi

pi-sleep-agent: Gives Pi memory that persists between sessions.
Install: pi install npm:pi-sleep-agent

pi-extensible-workflows: Build deterministic multi-agent pipelines.
Install: pi install npm:pi-extensible-workflows

pi-background-tasks: Run long tasks in background while Pi works on other things.
Install: pi install npm:pi-background-tasks

pi-claude-bridge: Use Claude as a model provider inside Pi sessions.
Install: pi install npm:pi-claude-bridge

pi-context-view: Shows exactly what is in Pi's memory and context window.
Install: pi install npm:pi-context-view

plannotator: Shows Pi's plan in browser before it starts coding, you can comment.
Install: pi install npm:@plannotator/pi-extension

Result: 17 packages installed, Pi is now a complete professional development environment.


Phase 7: MCP Connections

What is MCP?
Model Context Protocol. A standard way to connect Pi to external tools and services.

Filesystem MCP - 18 tools:
    pi mcp add filesystem -- npx -y @modelcontextprotocol/server-filesystem .

Gives Pi the ability to read, write, search, and manage files in the project folder.

GitHub MCP - 47 tools:
    pi mcp add github --url https://api.githubcopilot.com/mcp/ --header "Authorization: Bearer YOUR_TOKEN"

Gives Pi the ability to manage repos, issues, pull requests, and branches on GitHub.

Total tools connected: 65

Result: Pi connected to filesystem and GitHub with 65 tools available.


Phase 8: Custom Skills

What are skills?
Reusable instruction files stored as Markdown. Load one and Pi follows specialized instructions for that task.

Skills I created:

pr-checklist: 20-point PR check before opening any pull request.
Use: /skill:pr-checklist

architecture-review: Review proposed architecture for scale, security, and reliability.
Use: /skill:architecture-review

security-audit: Full security scan before any production deployment.
Use: /skill:security-audit

performance-check: Find bottlenecks that would fail at 1 million users.
Use: /skill:performance-check

deployment-checklist: Complete pre-deployment verification for production releases.
Use: /skill:deployment-checklist

Result: Pi can now do structured professional reviews on demand.


What Pi Can Do Now

Pi has the following capabilities installed:
Read and write project files through filesystem MCP (18 tools).
Manage GitHub repos, issues, and PRs through GitHub MCP (47 tools).
Search the web and fetch URLs through pi-web-access.
Run parallel tasks through pi-subagents.
Maintain memory between sessions through pi-sleep-agent.
Block dangerous commands through cc-safety-net.
Review code for bugs, security, and performance through custom skills.
Connect to 2000+ external apps through composio-x-pi.
Run long background tasks through pi-background-tasks.
Show its plan before acting through plannotator.


What Is Next

Step 9: Build a real full-stack project using all tools.
Step 10: Multi-agent workflow with 2 agents working together.
Step 11: Pi Roam multiplayer agent platform.
Step 12: CI/CD with GitHub Actions.


Key Commands Cheatsheet

Starting Pi:
    pi
    pi -c   (continue last session)

Inside Pi:
    /login         connect a model provider
    /model         switch model
    /new           fresh chat
    /resume        open old session
    /compact       shorten long chat
    /skill:name    load a skill
    /mcp           view MCP servers

Outside Pi (PowerShell):
    pi mcp list           show connected servers
    pi mcp add ...        add new server
    pi install npm:pkg    install package
    pi --version          check version


Lessons Learned

Always start Pi in a separate practice folder, not in a real project.
AGENTS.md is the most powerful feature, set it up first in every project.
Free model tiers hit rate limits fast, always have a backup provider ready.
MCP connections multiply what Pi can do, connect everything you use daily.
Skills save time on repeated tasks, build your own library over time.
Run git diff before every commit because Pi moves fast and you need to review.
