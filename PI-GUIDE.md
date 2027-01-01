Pi Guide

Saved from the Claude chat "Pi setup on Windows" on December 31, 2026.


Where Things Stand

Pi 1.12.0 is installed in C:\Users\onkar\.pi\agent\bin
Node and Git are installed.
Pi opens in PowerShell.
Claude Opus is connected as the AI model.
17 packages are installed.
65 MCP tools are connected via Filesystem and GitHub.
5 custom skills are ready to use.


1. Start Pi

    cd $HOME\Desktop\pi-practice
    pi

Pi does not ask before each command or file edit. Practise in this folder, not in anirey-pulse.


2. If Pi is not recognized

Quick fix for the current PowerShell window:

    $env:Path += ";$HOME\.pi\agent\bin"
    pi --version

Permanent fix: Close all terminals and all VS Code windows, then reopen them. If that fails, restart the laptop.

Shell-specific commands if the above does not work:
PowerShell: & "$HOME\.pi\agent\bin\pi.cmd"
Command Prompt: "%USERPROFILE%\.pi\agent\bin\pi.cmd"
Bash: ~/.pi/agent/bin/pi

If you see "running scripts is disabled on this system", use pi.cmd instead of pi.


3. Log in

Inside Pi type /login and choose your provider.
Options: Google, GitHub Copilot, OpenAI, or an API key.
Then type /model and pick a model.
Claude Opus is the recommended model for best results.

Never paste an API key into a chat message.


4. First task

Type these one at a time inside Pi:

Make a simple to-do app in one index.html file
Add a delete button and save tasks in the browser
Explain the code to me in simple words

Open index.html in the browser to see the result.


5. Controls

@ to add a file to your message.
Esc to stop Pi.
Shift+Tab to change thinking level.
!git diff to run a command and show Pi the output.
/new to start a fresh chat.
/resume to open an old chat.
/compact to shorten a long chat.
pi -c in PowerShell to continue the last chat.


6. Custom Skills (ready to use)

/skill:pr-checklist before opening any pull request.
/skill:architecture-review before starting any new feature.
/skill:security-audit before deploying to production.
/skill:performance-check when app feels slow or before launch.
/skill:deployment-checklist before every production deploy.


7. Work like a pro

Add an AGENTS.md file with your rules to each project. Pi reads it automatically.
Ask for a plan first: Make a plan, do not edit yet.
Give small tasks. Check git diff and commit after each good result.
Install only skills and extensions you trust. They can run code on the laptop.


Pi Roam (later)

Pi Roam is a separate app where people and agents work together in the browser. It is an early alpha with no sandbox, so agents get full access to the machine. The Windows build is experimental. Learn Pi first.


Links

Quickstart: https://docs.earendil.com/pi/latest/quickstart
Usage: https://docs.earendil.com/pi/latest/usage
Windows: https://docs.earendil.com/pi/latest/windows
Subscriptions: https://docs.earendil.com/pi/latest/subscriptions
Security: https://docs.earendil.com/pi/latest/security
Pi Roam: https://pi.dev/roam
