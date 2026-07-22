# Git Sync Deploy Skill

This repository contains the `git-sync-deploy` agent instruction pack.

The skill helps coordinate direct-to-`main` work when multiple collaborators are pushing to the same repo. A collaborator can be another person, another AI coding agent, or the same user running two or more agents at the same time, including Codex, Claude Code, Cursor-style agents, or other coding assistants.

It is provider-neutral: after pushing, it confirms deployment through whatever signal the repo uses, such as GitHub commit statuses/check runs, Vercel, Netlify, GitHub Actions, another hosting provider's CLI/API, or the production URL.

## Contents

- `INSTRUCTIONS.md` - portable, agent-neutral protocol.
- `AGENTS.md` - general coding-agent entry point.
- `CLAUDE.md` - Claude Code entry point.
- `git-sync-deploy/SKILL.md` - Codex-compatible skill source.
- `git-sync-deploy-provider-neutral.skill` - installable bundle for clients that support `.skill` archives.
- `git-sync-deploy-agent-neutral.zip` - generic archive for non-`.skill` clients.

## Install

Use the file that matches your agent:

- Claude Code: use `CLAUDE.md`.
- General coding agents: use `AGENTS.md` or `INSTRUCTIONS.md`.
- Codex or `.skill`-compatible clients: use `git-sync-deploy-provider-neutral.skill` or `git-sync-deploy/SKILL.md`.
- Other clients: download `git-sync-deploy-agent-neutral.zip` and use the Markdown file that matches your agent.
