**My Pi Setup Journey**
**Author:** Onkar Jambhalkar  
**Date:** January 1, 2027  
**Goal:** Go from zero to pro with Pi AI coding agent in one day

**What is Pi?**

Pi is an open-source AI coding agent built by Earendil Works. You talk to it in plain English, and it reads your files, writes code, runs commands, and connects to external services â€” all from your terminal. Think of it as a senior developer sitting next to you 24/7.

**The Journey â€” Step by Step**

```
INSTALL â†’ LOGIN â†’ FIRST APP â†’ GITHUB â†’ AGENTS.md â†’ PACKAGES â†’ MCP â†’ SKILLS â†’ PRO
```

**Phase 1: Installation**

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

**Result:** Pi v1.12.0 running âœ…

**Phase 2: Login and Model Selection**

**Flow:**
```
pi â†’ /login â†’ Select provider â†’ /model â†’ Select model
```

**Providers I tried:**
- Google Gemini (free tier) â€” worked but got 503 errors under high demand
- Switched to Claude Opus â€” much more stable and powerful

**Model selection tip:**
Always check `/model` list and pick the most capable stable model available.

**Result:** Claude Opus connected âœ…

**Phase 3: First App â€” To-Do App**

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
- Dark UI â€” zero external dependencies

**Result:** `index.html` working in browser âœ…

**Phase 4: GitHub Push**

**Flow:**
```
Create GitHub repo â†’ git init â†’ git add â†’ commit â†’ push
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

**Result:** Code live on GitHub âœ…

**Phase 5: AGENTS.md â€” Master Rules**

**What is AGENTS.md?**
A file that Pi reads automatically in every project. It sets the rules for how Pi should think, code, and behave â€” like giving a new developer a company handbook on day one.

**What my AGENTS.md covers:**

```
AGENTS.md
â”œâ”€â”€ Identity â€” think like a senior developer
â”œâ”€â”€ Project Map â€” read before touching anything
â”œâ”€â”€ Before Every Task â€” plan first, code second
â”œâ”€â”€ Code Rules â€” clean, commented, single-purpose
â”œâ”€â”€ Git Rules â€” branches, commits, no secrets
â”œâ”€â”€ Security Rules â€” env vars, sanitize inputs
â”œâ”€â”€ Testing Rules â€” write tests, run before commit
â”œâ”€â”€ Workflow â€” feature / bugfix / refactor flows
â”œâ”€â”€ Never Do â€” rm -rf, hardcoded secrets, skip tests
â”œâ”€â”€ Always Do â€” env vars, error handling, mobile-first
â”œâ”€â”€ Architecture â€” separate concerns, service layer
â”œâ”€â”€ Dependencies â€” minimal, no vulnerabilities
â”œâ”€â”€ Code Review Checklist â€” 7-point PR checklist
â”œâ”€â”€ Stack Defaults â€” React, Node, Postgres, Vercel
â”œâ”€â”€ Multi-Agent Rules â€” parallel agents, worktrees
â””â”€â”€ Documentation â€” README, API docs, .env.example
```

**Result:** Pi now codes like a company developer âœ…

**Phase 6: Pi Packages**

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

**Result:** Pi is now safe, web-connected, and multi-agent capable âœ…

**Phase 7: MCP Connections**

**What is MCP?**
Model Context Protocol â€” a standard way to connect Pi to external tools and services. Each connection gives Pi new tools it can use during tasks.

**Flow:**
```
pi mcp add â†’ configure â†’ pi mcp list â†’ verify connected
```

**Filesystem MCP**
```powershell
pi mcp add filesystem -- npx -y @modelcontextprotocol/server-filesystem .
```
**Gives Pi:** 18 tools to read, write, search, and manage files in the project folder.

**GitHub MCP**
```powershell
pi mcp add github --url https://api.githubcopilot.com/mcp/ --header "Authorization: Bearer YOUR_PAT"
```
**Gives Pi:** 47 tools to manage repos, issues, PRs, branches, and code reviews on GitHub.

**Total tools connected: 65** ðŸ”¥

**Verify:**
```powershell
pi mcp list
```

**Result:** Pi connected to filesystem + GitHub âœ…

**Phase 8: Custom Skills**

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

**Result:** Pi can now do structured code reviews on demand âœ…

**Full Architecture â€” What Pi Can Do Now**

```
â”Œâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”
â”‚                    PI AGENT                         â”‚
â”‚                  Claude Opus                        â”‚
â”œâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”¤
â”‚  RULES         â”‚  PACKAGES      â”‚  SKILLS           â”‚
â”‚  AGENTS.md     â”‚  cc-safety-net â”‚  code-review      â”‚
â”‚  (company      â”‚  pi-web-access â”‚  (custom)         â”‚
â”‚   standards)   â”‚  pi-subagents  â”‚                   â”‚
â”œâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”¤
â”‚  MCP CONNECTIONS (65 tools)                         â”‚
â”‚  ðŸ“ Filesystem (18) â”‚ ðŸ™ GitHub (47)               â”‚
â”œâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”¤
â”‚  CAPABILITIES                                       â”‚
â”‚  âœ… Read/Write files    âœ… Web search               â”‚
â”‚  âœ… Git operations      âœ… GitHub PRs/Issues        â”‚
â”‚  âœ… Multi-agent tasks   âœ… Code review              â”‚
â”‚  âœ… Safe commands       âœ… Session resume           â”‚
â””â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”˜
```

**What's Next**

| Step | Task |
|---|---|
| 9 | Build a real full-stack project using all tools |
| 10 | Multi-agent workflow â€” 2 agents working together |
| 11 | Pi Roam â€” multiplayer agent platform (alpha) |
| 12 | CI/CD â€” GitHub Actions with Pi |

**Key Commands Cheatsheet**

```bash
# Start Pi
pi

# Continue last session  
pi -c

# Inside Pi
/login          â†’ connect a model provider
/model          â†’ switch model
/new            â†’ fresh chat
/resume         â†’ open old session
/compact        â†’ shorten long chat
/skill:name     â†’ load a skill
/mcp            â†’ view MCP servers
Escape          â†’ stop Pi
!git diff       â†’ run command + show Pi

# Outside Pi (PowerShell)
pi mcp list           â†’ show connected servers
pi mcp add ...        â†’ add new server
pi install npm:pkg    â†’ install package
pi --version          â†’ check version
```

**Lessons Learned**

1. Always start Pi in a separate practice folder â€” not in a real project
2. AGENTS.md is the most powerful feature â€” set it up first in every project
3. Free model tiers hit rate limits fast â€” have a backup provider ready
4. MCP connections multiply what Pi can do â€” connect everything you use daily
5. Skills save time on repeated tasks â€” build your library over time
6. Git diff before every commit â€” Pi moves fast, always review what changed
