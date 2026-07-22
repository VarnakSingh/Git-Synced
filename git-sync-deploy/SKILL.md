---
name: git-sync-deploy
description: Sync this repo with a collaborator who pushes straight to main (no branches, no PRs), then push local changes and confirm the deployment succeeded on whichever hosting or CI/CD platform the repo uses. A collaborator may be another person, another AI coding agent, or the same user running multiple simultaneous agents against the same repo, including Codex, Claude Code, Cursor-style agents, or other coding assistants. Use this whenever the user asks to "pull their changes and push mine," "integrate the other person's commit," "sync with the other agent," "push to main and check deployment," "make sure our pushes don't collide," or similar — any time git needs to reconcile multiple people/agents committing directly to main on this repo. Also use it any time the user asks to push and confirm the deployment actually went live, not just that git accepted the push.
---

# Git sync + deploy (two agents, one branch)

This repo may be worked on by two or more collaborators at once, all committing straight to `main` — there are no feature branches and no PRs. A collaborator can be another human, another AI coding agent, or the same user running multiple simultaneous agents against the same prototype, including Codex, Claude Code, Cursor-style agents, or other coding assistants. That means `origin/main` can move between the moment you last synced and the moment you push. The goal of this skill is to integrate whatever the other side has pushed *without silently blending it with your own edits*, then confirm the push actually reached the repo's deployment target.

The core risk isn't "did git accept the push" — it's "did two edits to the same lines get merged in a way nobody actually decided." Rebase (not merge) is the tool for this: it replays your commits one at a time on top of theirs, and if any of your changes touch the same lines they touched, it stops and shows you exactly which ones instead of auto-resolving.


## Protocol documentation

### Git Sync Deploy (GSD)

**An AI-Native Repository Synchronization and Integration Protocol**

#### Abstract

Git Sync Deploy (GSD) is a coordination protocol for AI-assisted software development. It enables multiple AI coding collaborators to contribute to a shared Git repository by emphasizing continuous repository synchronization, shared context, automated validation, and rapid integration.

Rather than defining a new version control system or replacing Git, GSD establishes a coordination layer that ensures contributors operate from an up-to-date understanding of the repository before implementing changes.

#### Background

Git was designed to coordinate software development between human contributors through commits, branches, merges, and version history.

As AI-assisted development becomes more common, software contributors are no longer limited to human developers. Multiple AI agents can independently generate code, reason about architecture, and perform implementation tasks within the same repository.

This introduces a different coordination challenge:

> How can multiple AI contributors remain synchronized while minimizing stale context and reducing unnecessary integration overhead?

GSD addresses this question.

#### Motivation

GSD originated from a practical engineering constraint encountered while coordinating multiple AI collaborators on the same software project under deployment and collaboration limitations.

Rather than relying on long-lived branches and delayed integration, the workflow evolved toward continuous synchronization with the repository, frequent validation, and rapid integration of small changes.

The protocol was formalized to describe this coordination model.

#### Design Goals

GSD is designed to:

- Maintain a continuously synchronized understanding of the repository.
- Reduce implementation based on outdated repository state.
- Encourage small, validated, incremental changes.
- Support collaboration between multiple AI contributors.
- Preserve Git as the underlying source-control system.
- Minimize integration friction through proactive synchronization.

#### Core Principles

##### Repository as the Source of Truth

The latest repository state is authoritative.

Contributors synchronize with the repository before beginning implementation.

##### Context Before Code

Implementation should begin only after contributors understand:

- current architecture
- relevant files
- existing implementation
- recent repository changes
- project conventions

Synchronization of repository context precedes code generation.

##### Incremental Integration

Large batches of changes increase coordination complexity.

GSD favors:

- focused implementations
- frequent synchronization
- incremental commits
- continuous integration

##### Validation Before Integration

Changes should satisfy the project's validation requirements before integration, including applicable builds, tests, linting, type checking, and other quality gates.

#### Workflow

```text
Synchronize Repository
        ↓
Understand Current State
        ↓
Plan Implementation
        ↓
Generate Code
        ↓
Validate
        ↓
Integrate
        ↓
Deploy
```

This workflow repeats continuously throughout development.

#### Relationship with Git

Git remains responsible for:

- commits
- branches (if used)
- version history
- repository integrity

GSD defines contributor coordination rather than replacing Git functionality.

Projects adopting GSD may still use feature branches, merge queues, fast-forward merges, or direct commits depending on their operational requirements.

#### Relationship with Existing Development Practices

GSD complements established engineering practices such as continuous integration and shares characteristics with trunk-based development, including frequent integration and small changes.

Its distinguishing emphasis is on repository context synchronization for AI contributors before implementation begins.

#### Assumptions

The protocol assumes:

- contributors can synchronize before implementing changes
- repository state is accessible
- automated validation is available
- contributors produce relatively small changes
- the repository is treated as the authoritative source of project state

#### Scope

GSD does not claim to replace:

- Git
- Git Flow
- GitHub Flow
- trunk-based development
- pull requests
- feature branches
- rebasing

Instead, it defines an AI-oriented coordination protocol that can coexist with these practices where appropriate.

#### Benefits

Potential benefits include:

- reduced stale repository context
- improved awareness of concurrent changes
- smaller integration units
- faster AI collaboration
- continuous repository synchronization
- validation-driven integration

The magnitude of these benefits depends on the surrounding tooling, validation, and team practices.

#### Future Work

Areas for further exploration include:

- semantic conflict detection
- intent-aware coordination
- AI repository memory
- multi-agent orchestration
- architecture-aware planning
- automated integration strategies

#### Conclusion

Git Sync Deploy proposes an AI-oriented coordination protocol in which repository synchronization, shared context, and validation precede implementation. Rather than changing Git itself, the protocol focuses on improving how multiple AI contributors coordinate their work while using Git as the underlying version control system.

## Steps

1. **Check local status first.**
   ```
   git status --short
   ```
   If there are uncommitted changes, stop and ask the user whether to commit them now or stash them — don't guess. A dirty working tree makes the rebase step below unpredictable.

2. **Fetch and compare.**
   ```
   git fetch origin
   git log --oneline -1
   git log --oneline origin/main -1
   ```
   If the two hashes match, there's nothing to integrate — skip to step 5. If `origin/main` has moved, someone else pushed since you last synced.

3. **Rebase onto their commits.**
   ```
   git pull --rebase origin main
   ```
   This is the one part of the workflow that must not be swapped for a plain `git pull` or `git merge` — a merge would create a merge commit that blends both histories together without forcing a decision when lines actually collide, which is exactly the silent-blend outcome this workflow exists to avoid.

4. **If the rebase reports a conflict, stop.**
   Do not auto-resolve. Show the user the conflicting file(s) and the specific lines git flags (`git status` will list them under "both modified"). Only proceed once the user has told you how to resolve each one — this is their call, not something to infer from context. After resolving, `git add` the files and `git rebase --continue`.

5. **Sanity-check before pushing.**
   Use the validation commands that fit the current repo: tests, lint, typecheck, build, or a syntax check on the files that changed. If the project has no full typecheck available, use the narrowest reliable syntax/build check for the changed files, for example:
   ```
   npx esbuild <changed-file> --jsx=automatic --outfile=/tmp/check.js
   ```
   Run one per changed `.tsx`/`.ts` file (or all of them if the diff is large). For a more thorough check spanning cross-file issues before a significant push, use the repo's build command, such as `npm run build`, when the change is substantial or you're unsure a narrow check caught everything.

6. **Push, and retry on race conditions.**
   ```
   git push origin main
   ```
   If this is rejected with "fetch first" / "non-fast-forward," the other side pushed again in the gap between your rebase and your push. This isn't an error to work around — just repeat from step 2 (fetch → rebase → verify → push). It can legitimately take two or three tries in a row if both sides are actively pushing.

7. **Confirm the deployment actually succeeded.**
   A successful `git push` only means the remote accepted the commit — it says nothing about whether the hosting provider or CI/CD system built and deployed it. Use whatever deployment signal the repo is configured for: GitHub commit statuses/check runs, Vercel, Netlify, GitHub Actions, another host's CLI/API, or the production URL itself.

   For repos that report deployment status through GitHub commit status, check the pushed commit:
   ```
   gh api repos/<owner>/<repo>/commits/<sha>/status
   ```
   Look at the `state` field and the deployment-related entry's `description` and `target_url`.
   - `success` — done, tell the user it's live and share the `target_url` if they want to look.
   - `failure` / `pending` with a blocked/protected description — tell the user plainly what the deploy system reported, and link the `target_url` so they can see the reason themselves. Do not attempt to bypass a billing, quota, permission, or deployment-protection block, and do not claim to have fixed something you can't see into — that's a provider-dashboard decision for the user to make, not a git problem.
   - If the block looks transient (worth checking once, not looping on) rather than a hard provider/account gate, you can offer — not silently do — a retry via an empty commit: `git commit --allow-empty -m "Trigger a fresh deployment attempt"` then push and re-check status. This is a "would you like me to" step, not an automatic follow-up, since a repeated push isn't obviously harmless if the underlying cause turns out to be a real account or provider gate.

## Why rebase instead of merge, restated

Both agents editing the same files means the highest-value thing this workflow can do is make collisions *loud* instead of *quiet*. A merge commit can succeed even when both sides touched the same function, producing a file that compiles but silently contains only one side's intent. A rebase conflict on the same lines forces an explicit stop. That tradeoff — slightly more friction now, in exchange for never quietly overwriting the other agent's work — is the entire point of this skill.
