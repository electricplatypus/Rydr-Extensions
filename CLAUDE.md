# CLAUDE.md

## Brain (session memory) — read first, every session
This repo's working memory lives in `Brain`. At the start of every session, before any other step:
1. Read `Brain/brain-rules.md`, then `Brain/index.md` and the newest file in `Brain/sessions/`.
2. Check Brain claims against the actual code; the user's latest message wins over Brain.
3. Update Brain as work happens (current task, plans, decisions, walkthroughs) and at the end of the session.

Rules:
- Only true, verified facts: what the user said or what a file, command or test actually showed. Unknown = "unknown". Plans are labeled as plans.
- Never put secrets, keys, tokens or sensitive personal, financial, health or client data in this repo. Sensitive notes go only in `Brain/private/`, which is gitignored and stays local.
- Before committing Brain, scan staged Brain files for secrets/PII; if anything is found, do not commit and tell the user.
- Keep this repo's existing Brain layout. Improve it over time through `Brain/brain-rules.md` (log every change with date and reason).
- Also use the user's Claude memory and past chats to fill gaps; Brain is the source of truth for task and code state.
