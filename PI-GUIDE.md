**Pi guide**

Saved from the Claude chat "Pi setup on Windows", 2026-12-31.

**Where things stand**

- Pi 1.12.0 is installed in `C:\Users\onkar\.pi\agent\bin`.
- Node and Git are installed.
- `pi` opens in PowerShell. It did not open in the other terminal.
- When last checked, no AI model was logged in. Next step: `/login`.

**1. Start Pi**

```powershell
cd $HOME\Desktop\pi-practice
git init
pi
```

`git init` is needed only once.

Pi does not ask before each command or file edit. Practise in this folder, not in `anirey-pulse`.

**2. If `pi` is not recognized**

Quick fix for the current PowerShell window:

```powershell
$env:Path += ";$HOME\.pi\agent\bin"
pi --version
```

Permanent fix: close all terminals and all VS Code windows, then open them again from the Start menu. If that fails, restart the laptop.

Or run Pi by its full path:

| Shell | Command |
|---|---|
| powershell | `& "$HOME\.pi\agent\bin\pi.cmd"` |
| cmd | `"%USERPROFILE%\.pi\agent\bin\pi.cmd"` |
| bash | `~/.pi/agent/bin/pi` |

If you see "running scripts is disabled on this system", use `pi.cmd` instead of `pi`.

**3. Log in**

1. Type `/login` inside Pi.
2. Choose a subscription (such as ChatGPT or GitHub Copilot) or an API key (such as Anthropic, OpenAI, Gemini or OpenRouter).
3. Type `/model` and pick a model.

Never paste an API key into a chat message.

**4. First task**

Type these one at a time:

1. `Make a simple to-do app in one index.html file`
2. `Add a delete button and save tasks in the browser`
3. `Explain the code to me in simple words`

Open `index.html` in the browser to see the result.

**5. Controls**

| Use | What it does |
|---|---|
| `@` | Add a file to your message |
| `Esc` | Stop Pi |
| `Shift+Tab` | Change thinking level |
| `!git diff` | Run a command and show Pi the output |
| `/new` | Start a fresh chat |
| `/resume` | Open an old chat |
| `/compact` | Shorten a long chat |
| `pi -c` (in PowerShell) | Continue the last chat |

**6. Work like a pro**

1. Add an `AGENTS.md` file with your rules to each project. Pi reads it automatically.
2. Ask for a plan first: "Make a plan, don't edit yet."
3. Give small tasks. Check `git diff` and commit after each good result.
4. Install only skills and extensions you trust. They can run code on the laptop.

**Pi Roam (later)**

Pi Roam is a separate app where people and agents work together in the browser. It is an early alpha with no sandbox, so agents get full access to the machine. The Windows build is experimental, and no official Windows install command was found. Learn Pi first.

**Links**

- Quickstart: https://docs.earendil.com/pi/latest/quickstart
- Usage: https://docs.earendil.com/pi/latest/usage
- Windows: https://docs.earendil.com/pi/latest/windows
- Subscriptions: https://docs.earendil.com/pi/latest/subscriptions
- Security: https://docs.earendil.com/pi/latest/security
- Pi Roam: https://pi.dev/roam
