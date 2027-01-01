**Pi Complete Arsenal â€” Full Reference Guide**
**Author:** Onkar Jambhalkar | **Date:** January 1, 2027  
**Purpose:** Every tool, package, and skill explained with real examples

**How to Read This Doc**

Each section answers 4 questions:
- **What** â€” what does it actually do
- **Why** â€” why would you use this
- **When** â€” real situations where this helps
- **How** â€” exact commands to use it

**PART 1: MCP SERVERS (65 Tools)**

MCP = Model Context Protocol. These connect Pi to external services. Pi can now use these tools automatically during any task.

**ðŸ“ Filesystem MCP (18 tools)**

**What:** Gives Pi direct access to read, write, search, and manage files in your project folder.

**Why:** Without this, Pi can only edit files by writing code in the terminal. With this, Pi works like a file manager â€” it can look inside any file, search across the whole project, and make changes directly.

**When to use:**
- "Find all files where I used the old API"
- "Search the whole project for any hardcoded passwords"
- "Rename this function everywhere it appears"
- "Show me the full project structure"

**Key tools it gives Pi:**
```
read_file          â†’ reads any file
write_file         â†’ creates or overwrites a file
edit_file          â†’ edits part of a file
search_files       â†’ search content across all files
directory_tree     â†’ see full project structure
delete_file        â†’ delete a file (cc-safety-net will guard this)
copy_file          â†’ duplicate a file
move_file          â†’ rename or move a file
```

**Real example:**
```
"Search the entire project for any place I'm calling the old getUserData() 
function and replace it with the new fetchUser() function"
```

**ðŸ™ GitHub MCP (47 tools)**

**What:** Connects Pi directly to your GitHub account. Pi can read and manage your repos, issues, pull requests, branches, and code reviews.

**Why:** You don't have to copy-paste code from GitHub into Pi. Pi can look at your actual repos, read issues, check PR status, and even create PRs for you.

**When to use:**
- "Look at issue #23 in my repo and fix the bug described there"
- "Create a PR for the feature I just built"
- "Check if there are any open PRs waiting for my review"
- "List all issues tagged as 'bug' in my project"
- "Clone my other repo and analyze its architecture"

**Key tools it gives Pi (selected):**
```
list_repos              â†’ see all your repos
get_issue               â†’ read a specific issue
create_issue            â†’ make a new issue
list_pull_requests      â†’ see open PRs
create_pull_request     â†’ open a PR
get_file_contents       â†’ read a file from any repo
push_files              â†’ push files to a repo
create_branch           â†’ make a new branch
search_code             â†’ search code across GitHub
```

**Real example:**
```
"Go to my pi-roam repo, read the open issues, pick the most important bug, 
fix it, and create a pull request"
```

**PART 2: PACKAGES (18 installed)**

**1. cc-safety-net ðŸ›¡ï¸**

**What:** A safety guard that blocks Pi from accidentally running dangerous commands or reading your secret files.

**Why:** Pi is very powerful and runs commands without asking every time. One wrong command like `git reset --hard` or accidentally reading your SSH keys could cause real damage. This package acts as a guardrail.

**When it activates:**
- When Pi tries to delete important directories
- When Pi tries to force push to git
- When Pi tries to read `.env`, SSH keys, or AWS credentials
- When Pi runs any command that can't be undone

**How to use:** It works automatically in the background. You don't need to do anything. Just keep it installed.

**Diagnostic check:**
```
npx -y cc-safety-net@latest doctor
```

**2. pi-web-access ðŸŒ**

**What:** Gives Pi the ability to search the web, open URLs, clone GitHub repos, read PDFs, and even process YouTube videos.

**Why:** Pi normally only knows what's in your project files and what you tell it. With this, Pi can look up the latest documentation, research a library before recommending it, or read a GitHub repo it has never seen before.

**When to use:**
- "Search for the best React state management library in 2027 and compare options"
- "Fetch the documentation for this API I'm using"
- "Clone this open-source repo and explain how it works"
- "Read this PDF and summarize the key points"

**How to use:** Just ask Pi to search or fetch. It happens automatically.
```
"Search the web for the latest Next.js 15 breaking changes"
"Fetch https://api.example.com/docs and explain the authentication"
```

**3. pi-subagents ðŸ¤–ðŸ¤–**

**What:** Lets Pi spawn multiple smaller agents that work on different parts of a task at the same time, in parallel.

**Why:** Big tasks take a long time when one agent does everything sequentially. With subagents, one agent can write the frontend while another writes the backend, and a third reviews the code â€” all at the same time.

**When to use:**
- Building a full-stack feature (frontend + backend + tests in parallel)
- Code review from multiple angles (security + performance + style simultaneously)
- Researching multiple options at once
- Any task with independent parts that don't depend on each other

**How to use:**
```
"Use subagents to build this feature â€” one agent for the React component, 
one for the API endpoint, and one to write the tests"
```

**4. billion-context ðŸ§ **

**What:** Compresses your conversation history so Pi can work on very long tasks without forgetting earlier context. Claims 5x fewer tokens used.

**Why:** Pi has a context limit â€” after long conversations, it starts forgetting what happened at the beginning. This package compresses the history intelligently so you can work for hours without losing context.

**When to use:**
- Long refactoring sessions
- Building a whole feature from scratch in one session
- Debugging a complex problem that requires a lot of back and forth
- Any session that goes over 30-40 messages

**How to use:** It works automatically in the background. No command needed.

**5. pi-lens ðŸ”**

**What:** Runs LSP (Language Server Protocol) diagnostics and linters in real-time as Pi edits your code. Pi sees errors and warnings as it writes.

**Why:** Normally Pi writes code, and you have to run the linter yourself to find errors. With pi-lens, Pi sees the same errors your editor shows â€” TypeScript errors, ESLint warnings, type mismatches â€” while it's still writing.

**When to use:**
- TypeScript projects where type errors matter
- Projects with strict ESLint rules
- When you want Pi to fix its own mistakes before showing you

**How to use:** Works automatically when Pi edits files. Language servers start on their own.

**6. context-mode ðŸ“¦**

**What:** Runs code in a sandboxed environment and uses smart search (FTS5) to keep large logs and command outputs out of Pi's context window.

**Why:** When Pi runs commands that produce huge outputs (like test results, build logs, or database dumps), the whole output goes into Pi's memory and fills it up fast. This package filters what actually matters.

**When to use:**
- Running test suites with hundreds of tests
- Working with large build outputs
- Database queries that return many rows
- Any command that produces walls of text

**How to use:**
```
/skill:ctx-stats    â†’ see how much context is being used
```

**7. openwiki ðŸ“–**

**What:** Automatically generates and maintains living documentation for your entire codebase. Uses a DeepAgents documentation agent.

**Why:** Most codebases have outdated or missing documentation. openwiki reads your code and writes docs that stay current as the code changes.

**When to use:**
- Onboarding a new developer to your project
- Before a code review or audit
- When you've inherited a messy codebase with no docs
- When you want to understand a large codebase quickly

**How to use:**
```
"Generate an OpenWiki for this project"
```

**8. modern-web-guidance ðŸŒ**

**What:** Automatically keeps Pi up to date on the latest web development best practices â€” HTML, CSS, JavaScript, performance, accessibility, and security standards.

**Why:** Web standards change fast. Pi's training has a cutoff date. This package adds current guidance so Pi doesn't recommend outdated patterns.

**When to use:**
- Building any web project
- Whenever Pi suggests something and you're not sure if it's current
- Performance optimization tasks
- Accessibility reviews

**How to use:** Works automatically. Just build web projects normally.

**9. composio-x-pi ðŸ”—**

**What:** Connects Pi to 2,000+ external apps and services â€” Slack, GitHub, Notion, Gmail, Linear, Jira, Trello, Google Sheets, and more.

**Why:** Pi can now take actions across your entire tool stack. Read a Jira ticket and push the fix. Send a Slack message when a build succeeds. Update a Notion page with test results.

**When to use:**
- "Read Linear ticket ENG-142 and fix the bug"
- "When this feature is done, create a Jira ticket for the next step"
- "Send a Slack message to the team when the PR is ready"
- "Update the Google Sheet with today's test results"

**How to use:**
```
/composio-init    â†’ first time setup (needs API key from composio.dev)
```
Then just describe what you want Pi to do across apps.

**10. pi-sleep-agent ðŸ’¤**

**What:** Gives Pi a memory system â€” it learns from each session and remembers important decisions, preferences, and patterns across sessions.

**Why:** Every time you start Pi, it has no memory of previous sessions. pi-sleep-agent runs a "sleep and dream cycle" where Pi reviews what happened and saves important memories. You approve each memory before it's saved.

**When to use:**
- Long-running projects where consistency matters
- When you want Pi to remember your coding preferences
- When the same types of bugs keep coming up
- To build up a project knowledge base over time

**How to use:** Works automatically at the end of sessions. You review and approve memories.

**11. pi-extensible-workflows ðŸ”„**

**What:** Lets you build deterministic multi-agent workflows â€” scripted pipelines where agents hand off work to each other in a defined order.

**Why:** pi-subagents is flexible but unpredictable. pi-extensible-workflows lets you design exact pipelines: "agent 1 always does research, hands off to agent 2 for coding, which hands off to agent 3 for review." Every time.

**When to use:**
- Repeatable team workflows (PR review pipeline, deployment checklist)
- CI/CD-like automation
- When you need the same multi-step process to run the same way every time
- Company processes that must follow a specific order

**How to use:**
```
"Create a workflow: agent 1 reads the requirements, agent 2 writes the code, 
agent 3 reviews it, agent 4 writes tests"
```

**12. @juicesharp/rpiv-ask-user-question â“**

**What:** Instead of Pi guessing what you want, it asks you structured multiple-choice questions at key decision points.

**Why:** Pi sometimes makes assumptions and goes in the wrong direction. This package makes Pi stop and ask before making important decisions.

**When to use:**
- Complex tasks with multiple valid approaches
- When Pi's assumptions have been wrong before
- Architecture decisions where your preference matters
- Ambiguous requirements

**How to use:** Works automatically when Pi encounters a decision point.

**13. pi-deltabox ðŸ“¦**

**What:** Creates sandboxed agent sessions where Pi's changes are tracked as a diff. You can review, commit, or abort all changes at once.

**Why:** Pi can make many file changes during a task. Without tracking, it's hard to review everything. pi-deltabox groups all changes into one reviewable diff â€” like a mini git staging area.

**When to use:**
- Risky refactoring where you might want to undo everything
- Exploring a solution without committing to it
- When you want to review all Pi's changes before they take effect
- Large-scale find-and-replace operations

**How to use:**
```
"Use deltabox for this refactoring â€” I want to review all changes before committing"
```

**14. pi-schedule-prompt â°**

**What:** Schedules Pi to run prompts automatically on a timer â€” like a cron job for Pi tasks.

**Why:** Some tasks should run regularly without you having to remember: check for security vulnerabilities every week, generate a daily summary, run tests every morning.

**When to use:**
- Daily standup summaries
- Weekly code quality reports
- Automated dependency update checks
- Regular database backups or health checks
- Morning project status reports

**How to use:**
```
"Schedule a daily task: every morning at 9am, check for any new GitHub issues 
and create a priority list"
```

**15. pi-background-tasks ðŸƒ**

**What:** Runs long shell tasks in the background while Pi continues with other work. Also supports read-only delegated agents.

**Why:** Some operations take a long time â€” building Docker images, running full test suites, database migrations. Instead of Pi waiting, it starts the task in the background and continues with other work.

**When to use:**
- Long-running builds
- Running full test suites while Pi writes more code
- Database migrations
- Any operation that takes more than 30 seconds

**How to use:**
```
"Start the test suite in the background and while it runs, 
work on the next feature"
```

**16. pi-claude-bridge ðŸŒ‰**

**What:** Uses Claude Code (Anthropic's AI) as a model provider inside Pi, via the Agent SDK.

**Why:** Sometimes Claude handles certain tasks better than other models. This bridge lets Pi use Claude for specific sub-tasks while using a different model for the main session.

**When to use:**
- When you want Claude's reasoning for complex architecture decisions
- Using Claude's code analysis while main session uses another model
- Comparing outputs from different models

**How to use:** Configure which tasks route to Claude via the bridge settings.

**17. @tintinweb/pi-subagents ðŸ¤–**

**What:** Alternative subagents implementation with parallel execution, a live widget to see agents working, and mid-run steering.

**Why:** The official pi-subagents is great, but this version adds a visual widget so you can watch agents work in real time, and lets you redirect agents while they're running.

**When to use:**
- When you want to monitor parallel agents visually
- Complex multi-agent tasks where you might need to course-correct
- Teaching or demonstrating multi-agent workflows

**How to use:** Works like pi-subagents. The visual widget appears automatically.

**18. pi-context-view ðŸ”­**

**What:** Shows you exactly what's in Pi's context â€” how much space is used, what's hidden, what the base prompt looks like, what extensions are injected.

**Why:** Pi's context is like working memory. When it gets full, Pi starts forgetting. This package lets you see exactly what Pi is "thinking about" and what's taking up space.

**When to use:**
- Long sessions where Pi seems confused or forgetful
- Debugging unexpected Pi behavior
- Optimizing context usage for better performance
- Understanding what your AGENTS.md actually looks like to Pi

**How to use:**
```
/context-view    â†’ see full context breakdown
```

**PART 3: CUSTOM SKILL**

**code-review Skill ðŸ“‹**

**What:** A specialized review mode that checks code for bugs, security issues, and performance problems with a score out of 10.

**When to use:** Before every PR. Before deploying. After Pi writes a large feature.

**How to use:**
```
/skill:code-review
Then paste or reference the code to review
```

**PART 4: WHAT PROS DO WITH ALL THIS**

**Real Workflow Example 1: Building a Feature**

```
1. Pi reads the GitHub issue (GitHub MCP)
2. Pi searches existing code for related files (Filesystem MCP)  
3. Pi asks key questions (@juicesharp/rpiv-ask-user-question)
4. Pi creates a feature branch (GitHub MCP)
5. Agent 1 writes frontend, Agent 2 writes backend (pi-subagents)
6. pi-lens catches type errors as code is written
7. Agent 3 runs code-review skill
8. Pi creates the PR (GitHub MCP)
9. pi-deltabox shows all changes for final review
```

**Real Workflow Example 2: Legacy Codebase Rescue**

```
1. openwiki generates documentation for the whole codebase
2. Pi searches for all outdated patterns (Filesystem MCP)
3. pi-extensible-workflows creates a refactoring pipeline
4. pi-background-tasks runs tests in background during refactoring
5. cc-safety-net prevents accidental deletions
6. billion-context keeps the whole session in memory
7. pi-context-view monitors context health
```

**Real Workflow Example 3: Daily Developer Routine**

```
Morning (automatic via pi-schedule-prompt):
- Check GitHub for new issues
- Run test suite
- Generate priority list

During work:
- Pi writes code with pi-lens error detection
- context-mode keeps context clean
- pi-sleep-agent saves important decisions

End of day:
- pi-sleep-agent reviews and saves memories
- Pi creates PR and notifies team via composio-x-pi (Slack)
```

**PART 5: QUICK REFERENCE**

**When Something Goes Wrong**

| Problem | Tool to use |
|---|---|
| Pi forgot something from earlier | billion-context + /compact |
| Pi made too many changes | pi-deltabox to review/abort |
| Pi ran a dangerous command | cc-safety-net (already protecting) |
| Pi is slow / context full | pi-context-view to diagnose |
| Pi made wrong assumptions | @juicesharp/rpiv-ask-user-question |
| Need to run long task | pi-background-tasks |

**Power Commands**

```bash
pi list                    â†’ see all 18 packages
pi mcp list                â†’ see 65 connected tools
/context-view              â†’ see what Pi is thinking
/skill:code-review         â†’ run structured code review
/compact                   â†’ compress long sessions
/fork                      â†’ try alternative without losing main path
/tree                      â†’ branch inside a session
/export                    â†’ save session as HTML or JSONL
pi -c                      â†’ continue last session
pi -e npm:package-name     â†’ try a package without installing
```

*This doc covers everything installed as of January 1, 2027.*  
*Update it as you add new packages and discover new workflows.*
