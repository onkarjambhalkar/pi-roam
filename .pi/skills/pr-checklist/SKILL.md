---
name: pr-checklist
description: Run a complete 20-point PR readiness checklist before opening a pull request. Checks code quality, tests, security, and git hygiene.
---

Run this checklist on the current code changes. Check every item. Flag failures with exact file and line number.

**CODE QUALITY:**
1. Does it solve exactly what the ticket asked? Nothing more, nothing less.
2. Are all functions under 30 lines?
3. Are variable names meaningful — no single letters, no abbreviations?
4. Is there any duplicated logic that should be a shared function?
5. Are there any commented-out code blocks left behind?
6. Are there any console.log or debug statements?

**TESTING:**
7. Is there a test for every new function?
8. Are all existing tests still passing?
9. Are edge cases tested — empty input, null, large data, wrong types?
10. Is test coverage above 80% for new code?

**SECURITY:**
11. Are all environment variables in .env.example (not hardcoded)?
12. Is all user input validated and sanitized before use?
13. Are there any SQL queries with raw user input (injection risk)?
14. Is sensitive data excluded from logs and error messages?

**GIT:**
15. Is git diff clean and minimal — only what's needed for this feature?
16. Is the commit message in correct format: `feat:`, `fix:`, `chore:` etc?
17. Is this on a feature branch (not directly on main)?

**UI (if applicable):**
18. Are loading states handled?
19. Are error states handled?
20. Is the layout mobile-responsive?

Score each item as PASS / FAIL / N/A.
Give overall PASS or FAIL.
List all failures with priority: CRITICAL (block PR) / HIGH (fix soon) / LOW (nice to have).
