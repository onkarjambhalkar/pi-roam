# My Pi Setup Journey
**Author:** Onkar Jambhalkar  
**Date:** January 1, 2027  
**Goal:** Go from zero to pro with Pi AI coding agent in one day

---

## What is Pi?

Pi is an open-source AI coding agent built by Earendil Works. You talk to it in plain English, and it reads your files, writes code, runs commands, and connects to external services — all from your terminal. Think of it as a senior developer sitting next to you 24/7.

---

## The Journey — Step by Step

```
INSTALL → LOGIN → FIRST APP → GITHUB → AGENTS.md → PACKAGES → MCP → SKILLS → PRO
```

---

## Phase 1: Installation

**What I did:**
Downloaded Pi using a PowerShell command on Windows 11.

```powershell
irm https://pi.dev/install.ps1 | iex
```

**Problem I hit:**
Pi was not recognized in the VS Code terminal even after install.

**Why it happened:**
The terminal was opened before Pi was installed, so it had the old PATH without Pi's folder.

**Fix:**
```powershell
$env:Path += ";$HOME\.pi\agent\bin"
pi --version
```

**Permanent fix:** Close VS Code completely and reopen it.

**Result:** Pi v1.12.0 running ✅

---

## Phase 2: Login and Model Selection

**Flow:**
```
pi → /login → Select provider → /model → Select model
```

**Providers I tried:**
- Google Gemini (free tier) — worked but got 503 errors under high demand
- Switched to Claude Opus — much more stable and powerful

**Model selection tip:**
Always check `/model` list and pick the most capable stable model available.

**Result:** Claude Opus connected ✅

---

## Phase 3: First App — To-Do App

**What I asked Pi:**
```
Make a simple to-do app in one index.html file
```

**What Pi built in under 2 minutes:**
- Add and delete tasks
- Check off tasks with strike-through
- Filter by All / Active / Completed
- Clear completed tasks
- Auto-save to localStorage
- Dark UI — zero external dependencies

**Result:** `index.html` working in browser ✅

---

## Phase 4: GitHub Push

**Flow:**
```
Create GitHub repo → git init → git add → commit → push
```

**Commands used:**
```powershell
git init
git add .
git commit -m "feat: to-do app and Pi setup guide"
git branch -M main
git remote add origin https://github.com/onkarjambhalkar/pi-roam.git
git push -u origin main
```

**Live repo:** https://github.com/onkarjambhalkar/pi-roam

**Result:** Code live on GitHub ✅

---

## Phase 5: AGENTS.md — Master Rules

**What is AGENTS.md?**
A file that Pi reads automatically in every project. It sets the rules for how Pi should think, code, and behave — like giving a new developer a company handbook on day one.

**What my AGENTS.md covers:**

```
AGENTS.md
├── Identity — think like a senior developer
├── Project Map — read before touching anything
├── Before Every Task — plan first, code second
├── Code Rules — clean, commented, single-purpose
├── Git Rules — branches, commits, no secrets
├── Security Rules — env vars, sanitize inputs
├── Testing Rules — write tests, run before commit
├── Workflow — feature / bugfix / refactor flows
├── Never Do — rm -rf, hardcoded secrets, skip tests
├── Always Do — env vars, error handling, mobile-first
├── Architecture — separate concerns, service layer
├── Dependencies — minimal, no vulnerabilities
├── Code Review Checklist — 7-point PR checklist
├── Stack Defaults — React, Node, Postgres, Vercel
├── Multi-Agent Rules — parallel agents, worktrees
└── Documentation — README, API docs, .env.example
```

**Result:** Pi now codes like a company developer ✅

---

## Phase 6: Pi Packages

**What are packages?**
Extensions that give Pi new superpowers. Install once, they work forever.

**What I installed:**

| Package | What it does |
|---|---|
| `cc-safety-net` | Blocks dangerous commands like `rm -rf` accidentally |
| `pi-web-access` | Pi can search the web, fetch URLs, clone GitHub repos |
| `pi-subagents` | Spawn multiple agents working in parallel on one task |

**Install command:**
```
pi install npm:package-name
```

**Result:** Pi is now safe, web-connected, and multi-agent capable ✅

---

## Phase 7: MCP Connections

**What is MCP?**
Model Context Protocol — a standard way to connect Pi to external tools and services. Each connection gives Pi new tools it can use during tasks.

**Flow:**
```
pi mcp add → configure → pi mcp list → verify connected
```

### Filesystem MCP
```powershell
pi mcp add filesystem -- npx -y @modelcontextprotocol/server-filesystem .
```
**Gives Pi:** 18 tools to read, write, search, and manage files in the project folder.

### GitHub MCP
```powershell
pi mcp add github --url https://api.githubcopilot.com/mcp/ --header "Authorization: Bearer YOUR_PAT"
```
**Gives Pi:** 47 tools to manage repos, issues, PRs, branches, and code reviews on GitHub.

**Total tools connected: 65** 🔥

**Verify:**
```powershell
pi mcp list
```

**Result:** Pi connected to filesystem + GitHub ✅

---

## Phase 8: Custom Skills

**What are skills?**
Reusable prompt templates stored as `.md` files. Load one and Pi follows its specialized instructions for that task type.

**Skill I created:** `code-review.md`
- Reviews code for bugs, security issues, performance problems
- Gives a score out of 10
- Provides specific fixes

**Use it:**
```
/skill:code-review
```

**Location:** `.pi/skills/code-review.md`

**Result:** Pi can now do structured code reviews on demand ✅

---

## Full Architecture — What Pi Can Do Now

```
┌─────────────────────────────────────────────────────┐
│                    PI AGENT                         │
│                  Claude Opus                        │
├─────────────────────────────────────────────────────┤
│  RULES         │  PACKAGES      │  SKILLS           │
│  AGENTS.md     │  cc-safety-net │  code-review      │
│  (company      │  pi-web-access │  (custom)         │
│   standards)   │  pi-subagents  │                   │
├─────────────────────────────────────────────────────┤
│  MCP CONNECTIONS (65 tools)                         │
│  📁 Filesystem (18) │ 🐙 GitHub (47)               │
├─────────────────────────────────────────────────────┤
│  CAPABILITIES                                       │
│  ✅ Read/Write files    ✅ Web search               │
│  ✅ Git operations      ✅ GitHub PRs/Issues        │
│  ✅ Multi-agent tasks   ✅ Code review              │
│  ✅ Safe commands       ✅ Session resume           │
└─────────────────────────────────────────────────────┘
```

---

## What's Next

| Step | Task |
|---|---|
| 9 | Build a real full-stack project using all tools |
| 10 | Multi-agent workflow — 2 agents working together |
| 11 | Pi Roam — multiplayer agent platform (alpha) |
| 12 | CI/CD — GitHub Actions with Pi |

---

## Key Commands Cheatsheet

```bash
# Start Pi
pi

# Continue last session  
pi -c

# Inside Pi
/login          → connect a model provider
/model          → switch model
/new            → fresh chat
/resume         → open old session
/compact        → shorten long chat
/skill:name     → load a skill
/mcp            → view MCP servers
Escape          → stop Pi
!git diff       → run command + show Pi

# Outside Pi (PowerShell)
pi mcp list           → show connected servers
pi mcp add ...        → add new server
pi install npm:pkg    → install package
pi --version          → check version
```

---

## Lessons Learned

1. Always start Pi in a separate practice folder — not in a real project
2. AGENTS.md is the most powerful feature — set it up first in every project
3. Free model tiers hit rate limits fast — have a backup provider ready
4. MCP connections multiply what Pi can do — connect everything you use daily
5. Skills save time on repeated tasks — build your library over time
6. Git diff before every commit — Pi moves fast, always review what changed
