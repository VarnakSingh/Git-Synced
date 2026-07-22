# Git Sync Deploy Skill

This repository contains the `git-sync-deploy` Codex skill.

The skill helps coordinate direct-to-`main` work when multiple collaborators are pushing to the same repo. A collaborator can be another person, another AI agent, or the same user running two Codex agents at the same time.

It is provider-neutral: after pushing, it confirms deployment through whatever signal the repo uses, such as GitHub commit statuses/check runs, Vercel, Netlify, GitHub Actions, another hosting provider's CLI/API, or the production URL.

## Contents

- `git-sync-deploy/SKILL.md` - readable skill source.
- `git-sync-deploy-provider-neutral.skill` - installable skill bundle.

## Install

Download `git-sync-deploy-provider-neutral.skill` and install it in Codex.
