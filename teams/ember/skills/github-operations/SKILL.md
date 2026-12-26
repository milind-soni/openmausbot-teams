---
name: github-operations
description: "Use when operating GitHub repositories end-to-end: authentication, cloning/forking, branches, commits, pull requests, reviews, issues, CI, releases, and API fallbacks."
---


# GitHub Operations

## Overview

Use this umbrella for GitHub work across the full repository lifecycle. Prefer `gh` when authenticated, fall back to git + HTTPS/SSH credentials or REST calls when needed. Always verify remote state after external side effects.

## When to Use

- Setting up GitHub authentication or diagnosing private-repo access.
- Cloning, creating, forking, renaming, or configuring repositories/remotes.
- Branching, committing, opening/updating PRs, checking CI, or merging.
- Reviewing PR diffs and posting comments/reviews.
- Creating, triaging, labeling, assigning, or searching issues.
- Using GitHub REST/API fallbacks when `gh` is unavailable.

## Authentication Decision Flow

1. Check whether `gh auth status` works.
2. Check git remotes and whether HTTPS or SSH is in use.
3. For HTTPS, use a personal access token as the password; never ask for a GitHub account password.
4. For SSH, verify keys and host auth with `ssh -T git@github.com`.
5. For private repo failures, diagnose token scopes, SSO authorization, remote URL, and SSH identity selection.

Detailed retained notes live in `references/github-auth-private-repo-ssh-diagnostics.md` and `scripts/github-auth-gh-env.sh` when present.

## Repository Management

- Extract owner/repo from the remote before running repo-specific `gh` commands.
- Prefer shallow clone only for read-only inspection; use full history for release/tag/history work.
- After creating/forking repositories, verify URL, default branch, visibility, and remotes.
- For releases, verify tag existence and uploaded assets.
- When a user asks whether an unknown GitHub repo is safe to install/run, do a no-execution safety audit before any install or setup script. See `references/untrusted-repo-install-safety-audit.md`.
- When a user asks to absorb/install Hermes skills from a GitHub repo, inspect the repo first, prefer native taps/direct `SKILL.md` installs, and if scanner false positives block safe markdown-only skills, manually ingest only skill package files while skipping repo-level hooks/plugins/commands. See `references/github-hosted-hermes-skill-pack-ingestion.md`.

## PR Workflow

1. Sync base branch.
2. Create a descriptive branch.
3. Stage only intended files.
4. Commit with a concise conventional-style message when appropriate.
5. Push and open a PR with a body that explains change, tests, and risks.
6. Monitor CI and address failures.
7. Merge only when requested/authorized.

PR body and CI troubleshooting references may be stored under `references/` and `templates/`.

## Code Review Workflow

1. Get the relevant diff (`gh pr diff`, local staged diff, or compare against base).
2. Review for correctness, regressions, security, test coverage, and accidental artifacts.
3. Prefer concise findings with file/line references and severity.
4. If posting to GitHub, verify comments/review were created by reading the PR afterward.

## Issues Workflow

- Search before creating duplicates.
- Use structured bug/feature templates when details are missing.
- Preserve user wording for externally visible issue text.
- Verify labels, assignees, milestone, and issue URL after creation/update.

## API Fallbacks

Use REST calls when `gh` is absent or missing a feature. Keep tokens out of logs, quote JSON safely, and verify HTTP status plus returned IDs/URLs.

## Verification Checklist

- [ ] Auth method confirmed (`gh`, HTTPS token, SSH, or REST token).
- [ ] Owner/repo/base branch identified.
- [ ] Side effect scope clear before executing.
- [ ] Result verified via `gh`, git remote state, or API response.
- [ ] Final answer includes URLs/IDs for created or changed GitHub objects.
