# Git Sync Deploy

Use this protocol when multiple collaborators are committing directly to the same `main` branch and the user asks to sync, integrate another collaborator's push, push local work, or confirm deployment.

A collaborator can be another human, another AI coding agent, or the same user running multiple simultaneous agents against the same repo, including Codex, Claude Code, Cursor-style agents, or other coding assistants.

## Protocol

1. Check local status first:
   ```bash
   git status --short
   ```
   If there are uncommitted changes, ask the user whether to commit or stash them before rebasing.

2. Fetch and compare:
   ```bash
   git fetch origin
   git log --oneline -1
   git log --oneline origin/main -1
   ```
   If the hashes match, skip to validation. If `origin/main` moved, continue.

3. Rebase onto the remote branch:
   ```bash
   git pull --rebase origin main
   ```
   Use rebase instead of a plain merge so line-level conflicts become explicit.

4. If rebase reports conflicts, stop and show the user the conflicting files and lines. Do not auto-resolve. Continue only after the user decides how to resolve each conflict.

5. Validate before pushing. Use the repo's normal test, lint, typecheck, build, or narrow syntax-check command.

6. Push:
   ```bash
   git push origin main
   ```
   If rejected as non-fast-forward or "fetch first," repeat from fetch and rebase.

7. Confirm deployment with whatever signal the repo uses: GitHub commit statuses/check runs, Vercel, Netlify, GitHub Actions, another provider's CLI/API, or the production URL itself.

## Principle

The goal is to make collisions loud instead of quiet. Rebase replays local commits on top of the remote branch and stops when both sides touched the same lines, preventing silent blending of two collaborators' intent.
