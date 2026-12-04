---
name: interrogate
description: "Use for \"interrogate\", \"adversarial review\", \"challenge this\", \"stress test this code\", \"find blind spots\", or \"tear this apart\". Adversaries try to break a change or design, and only findings proven by a run survive."
disable-model-invocation: true
---

# Interrogate

Adversaries try to break a change or a design. A finding survives only when a run proves it. Report the findings. Do not apply fixes.

## Frame

The scope is what the user names. Otherwise it is the branch diff from its merge base with the base branch, through the working tree. Restate in your own words what the user's goals are and what problem they want to solve, from the user's message, the commits, and the PR description. Ask the user when the intent is unclear.

## Fan out

Pick the panel in this order: models the user names, one adversary each; otherwise the table in `local.md` in the same directory as this file, when that file exists; otherwise the table below. A missing `local.md` is normal. Extend or shrink the Adversary A/B labels to match the panel. See `local.md.example` for the file's shape.

| Adversary | Default model | Effort |
|-----------|---------------|--------|
| Adversary A | Claude Opus 5.5 | xhigh |
| Adversary B | GPT 6.1 Sol | high |

Give each adversary its own isolated copy of the repo in a new temporary directory (`mktemp -d`): a detached git worktree off `HEAD` when in a git repo, otherwise a copy of the target directory. Apply the scope's uncommitted changes (including deletions and renames) and copy untracked files into each worktree. If running tests requires gitignored dependencies or config (such as `node_modules` or `.env`), make them reachable in the worktree without mutating the main working tree.

Launch all adversaries concurrently. Each adversary must run on its own model, because the signal comes from model diversity. Spawn an adversary with the host's general-purpose subagent tool when that tool can select its model, scoped to its worktree with write and command-execution access. Otherwise run it in its worktree through the matching local CLI with the commands and model IDs from the `run-ai-clis` skill: `claude -p --permission-mode auto` (in `<worktree>`) for Claude models, `codex exec --sandbox workspace-write --cd <worktree>` (add `--skip-git-repo-check` outside a git repo) for GPT models, and `opencode run --auto` (in `<worktree>`, default build agent) for other families. Pick each adversary's effort for the job, starting from the panel: raise it one step for the hardest or subtlest changes and lower it for routine ones. Change only the effort, never the model family.

If the host or CLI rejects a model, use the closest available model of the same family and say so. If no model of that family is available, use a family no other adversary uses and say so. If only one model is available, run with that model and say so. Do not block on an unavailable model. If an adversary produces no output, proceed with the rest and note the dropout.

Give each adversary its worktree path, the scope, the intent, and this brief:

> Break this change. Prove each finding with a run against the real code, such as a failing test, a repro script, or command output that shows the wrong behavior. For a design or plan, run a prototype or probe the current tree. Keep repros in your own worktree and do not mutate anything outside it. Report each finding with a title, the exact command, the output it printed, and the output the intent requires. Leave out anything you did not run. That covers style, naming, structure, and risks that need a future change to matter. No findings is a valid result.

## Verify

Before removing the temporary worktrees, verify each finding by checking that the adversary did not alter the code under review and rerunning its exact command in that adversary's worktree. Keep a finding when the output shows the failure and the failure breaks the intent. Drop the rest. Merge findings that share a root cause.

Adversaries find different failures, so the verdict keeps every verified finding across all adversaries, not one adversary's list. Force-remove the temporary worktrees and scratch directories once verification finishes.

## Output

- **Intent**: the restatement.
- **Findings**: for each verified finding, the command, its output, how it breaks the intent, and the adversaries that found it. Say "no verified findings" when none survive.
- **Dropped**: for each adversary, the count of dropped findings and why.
