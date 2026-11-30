---
name: opening-a-pr
description: Open a focused PR from verified work, with ordered commits and a briefing-style title and body. Use when preparing or opening a pull request.
---

### Opening a PR

Use when opening a PR.

Work from a git worktree off trunk, and keep unrelated work out of it. Rebase into small, landable commits. Run `deslop` over the diff before commit.

Title: `type(scope): subject`, naming a real symbol when one carries the change. Body: a one-minute briefing under 40 lines with these `##` headings in order, dropping empty ones: `## Why`, `## What changed`, `## Scope`, `## Tradeoffs` (only rejected alternatives a reviewer would otherwise ask about), `## Blast Radius`, `## Verification`.

Use `gh` for GitHub and `glab` for GitLab, including self-hosted instances. GitLab calls a PR a merge request (`glab mr ...`). If the matching CLI is missing or cannot resolve the repository, stop and say so. Do not require Graphite (`gt`).

Stack follow-ups by base branch. The root PR targets trunk. Each child branch rebases onto its parent's exact tip and its PR targets the parent branch. As a parent merges, retarget its child to trunk (`gh pr edit <pr> --base <trunk>` or `glab mr update <mr> --target-branch <trunk>`), move the child's patch onto the merge result, and push with `--force-with-lease`. Without a built-in PR tool, create a child with `gh pr create --base <parent-branch>` or `glab mr create --target-branch <parent-branch>`, and retarget one with `gh pr edit <pr> --base <parent-branch>` or `glab mr update <mr> --target-branch <parent-branch>`.

Open PRs ready, through the run's PR tool with `draft: false`. Without one, use `gh pr create` without `--draft` on GitHub, or `glab mr create` without `--draft` on GitLab. A babysit watches CI and review comments and pushes fixes until the PR is ready to merge. Opening a PR does not start a babysit.
