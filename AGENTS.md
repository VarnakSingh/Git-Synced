# Agent Instructions

Follow the Git Sync Deploy protocol in `INSTRUCTIONS.md` when the user asks to sync, integrate another collaborator's changes, push local work to `main`, or confirm deployment.

Treat "collaborator" broadly: another human, another AI coding agent, or the same user running multiple simultaneous agents such as Codex, Claude Code, Cursor-style agents, or other coding assistants.

Important rules:

- Check `git status --short` before syncing or rebasing.
- Fetch and compare local `main` with `origin/main` before pushing.
- Use `git pull --rebase origin main` instead of a plain merge when remote changes need integration.
- Stop on rebase conflicts and ask the user how to resolve them.
- Run the repo's relevant validation before pushing.
- After pushing, confirm the deployment through the repo's actual hosting or CI/CD signal.
