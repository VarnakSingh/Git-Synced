# Git Sync Deploy Skill

This repository contains the `git-sync-deploy` agent skill/instruction pack.

The skill helps coordinate direct-to-`main` work when multiple collaborators are pushing to the same repo. A collaborator can be another person, another AI coding agent, or the same user running two or more agents at the same time, including Codex, Claude Code, Cursor-style agents, or other coding assistants.

It is provider-neutral: after pushing, it confirms deployment through whatever signal the repo uses, such as GitHub commit statuses/check runs, Vercel, Netlify, GitHub Actions, another hosting provider's CLI/API, or the production URL.

## Contents

- `git-sync-deploy/SKILL.md` - readable skill source.
- `git-sync-deploy-provider-neutral.skill` - installable skill bundle for clients that support `.skill` archives.

## Install

Download `git-sync-deploy-provider-neutral.skill` for clients that support `.skill` archives, or copy the instructions from `git-sync-deploy/SKILL.md` into another agent's custom instruction or skill system.
