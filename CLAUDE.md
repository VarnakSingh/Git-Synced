# Claude Code Instructions

Use the Git Sync Deploy protocol in `INSTRUCTIONS.md` whenever the user asks to sync with another collaborator, integrate someone else's direct-to-`main` commit, push local work, or confirm deployment.

This workflow is intentionally not Codex-specific. A collaborator may be another human, another AI coding agent, or the same user running multiple simultaneous agents, including Claude Code, Codex, Cursor-style agents, or other coding assistants.

Core behavior:

- Check `git status --short` first.
- Fetch and compare local `main` with `origin/main`.
- Rebase with `git pull --rebase origin main` when the remote moved.
- Never auto-resolve rebase conflicts; show the user the conflicting files and wait for direction.
- Validate with the repo's normal tests, lint, typecheck, build, or narrow syntax check.
- Push to `main`.
- Confirm deployment using the repo's actual deployment signal, not just a successful git push.
