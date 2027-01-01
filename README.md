**pi-roam**

A hands-on workspace built while learning **Pi** â€” the open-source AI coding agent by [Earendil Works](https://pi.dev).

**What's inside**

**To-Do App (`index.html`)**
A fully functional to-do app built in a single HTML file using Pi in under 2 minutes.

**Features:**
- Add and delete tasks
- Check off tasks with strike-through styling
- Filter by All / Active / Completed
- Clear completed tasks in one click
- Auto-saves to localStorage (persists on refresh)
- Modern dark UI â€” no external dependencies

**Pi Setup (Windows)**
Got Pi running on Windows 11 with:
- Node.js v24
- Git for Windows
- Pi v1.12.0 installed via PowerShell
- Gemini 3.7 Flash as the AI model (free tier)

**Getting started with Pi**

```powershell
# Install Pi
irm https://pi.dev/install.ps1 | iex

# Start Pi in any project folder
cd your-project
pi
```

Then inside Pi:
```
/login      â†’ connect Google / GitHub Copilot / OpenAI
/model      â†’ pick Gemini 2.5 Flash or similar
```

**Next: Pi Roam**

[Pi Roam](https://pi.dev/roam) is a multiplayer agent platform â€” run a Pi server on your own machine and collaborate with others in real time from a browser or phone.

> Windows support is experimental (alpha). Learn Pi first, then explore Roam.

**Stack**

- Pure HTML / CSS / JS (no framework)
- Pi AI coding agent
- Gemini Flash (free tier)

**Author**

[onkarjambhalkar](https://github.com/onkarjambhalkar)
