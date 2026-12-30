---
name: interrogate
description: "Use for \"interrogate\", \"adversarial review\", \"multi-model review\", \"challenge this\", \"stress test this code\", \"find blind spots\", or \"tear this apart\". Multiple LLM reviewers challenge changes from independent angles."
---

# Interrogate

Spawn one read-only reviewer per configured model to adversarially review code changes. The signal comes from model diversity, not assigned personas. Return one synthesized verdict. Do NOT auto-apply changes.

## Step 1, Scope

Identify what to review from context:

- If the user points at specific files or a diff, use that.
- If on a feature branch, run `git diff main...HEAD` (or the appropriate base branch) plus any uncommitted changes in scope.
- If the user's message references recent work, gather the relevant files.

Give reviewers the diff or file paths, plus surrounding context if the code is not in a repo they can read.

## Step 2, Intent

Before spawning reviewers, state the intent in one clear paragraph from the user's message, commit messages, the PR description if one exists, and the code. If you're unsure about the intent, ask the user before proceeding.

## Step 3, Spawn Reviewers

Launch all reviewers concurrently. Pick the panel in this order: models the user names, one reviewer each; otherwise the table in `local.md` in the same directory as this file, when that file exists; otherwise the table below. A missing `local.md` is normal. Extend or shrink the Reviewer A/B labels to match the panel. See `local.md.example` for the file's shape.

| Subagent | Default model | Effort |
|----------|---------------|--------|
| Reviewer A | Gemini 4 Neon | xhigh |
| Reviewer B | GPT 6.3 Astra | high |

Each reviewer must run on its own model, because the signal comes from model diversity. Spawn a reviewer with the host's subagent tool when that tool can select its model. Otherwise run it through the matching local CLI with the commands and model IDs from the `run-ai-clis` skill: `claude` for Claude models, `codex exec` for GPT models, and `opencode run` for other families. Keep every reviewer read-only.

Pick each reviewer's effort for the job, starting from the panel: raise it one step for the hardest or subtlest changes and lower it for routine ones. Change only the effort, never the model family, so the panel stays diverse.

If the host or CLI rejects a model, use the closest available model of the same family and say so. If no model of that family is available, use a family no other reviewer uses and say so. If only one model is available, do the review with that model and say so. Do not block the review on an unavailable model.

Send every reviewer the same brief:

> You are an adversarial code reviewer. Challenge how this change achieves the stated intent. Do not question the intent itself, do not praise the code, and do not edit files.
>
> **Intent:** [the intent paragraph from Step 2]
>
> **Scope:** [the diff, file paths, or context from Step 1]
>
> Read surrounding callers, callees, and types—do not judge the diff in isolation. Focus on real bugs, broken callers or invariants, security flaws, and genuine structural problems. Skip speculative edge cases and "I would have done it differently." Small concrete polish is fine as a `nit`, but keep it brief and sparse. "No findings" is a valid result.
>
> For each finding, return:
> - **Severity**: `critical` (bug, data loss, security, broken intent) | `warning` (real maintainability or correctness risk) | `nit` (small concrete polish)
> - **Location**: `file:line` or symbol
> - **Finding & evidence**: concrete execution path, caller, or code proving the issue
> - **Suggestion** (optional): concrete alternative

## Step 4, Synthesize and Verify

Parse every reviewer's findings and merge duplicates, noting which models raised each one. Findings two or more models raised independently are the highest signal; note disagreements as context.

You are the lead reviewer, a pragmatic senior engineer, not a neutral aggregator. Before keeping any finding, verify it against the real code: open the cited lines, trace callers and types, and run a quick read-only check or existing test when cheap and decisive.

Keep a finding only when it is verified and worth acting on or explicitly deciding on:

- **`critical`**: Verified issue affecting correctness, security, or maintainability given the intent—something that would block a real PR.
- **`warning`**: Verified, legitimate tradeoff worth the user's decision, with the tradeoff stated in one line.
- **`nit`**: Concrete, clearly helpful small polish worth keeping in a brief `Nits` list (not a blocker).

Drop everything else—wrong, unreachable, contrived, premature, speculative, or pure style preference—and record the count and brief reasons per reviewer.

## Output Format

### Intent
> [The stated intent paragraph from Step 2]

### Findings
[Each: `[critical|warning]`, location, evidence, why it matters (or the tradeoff), and which models raised it. Note model disagreements where relevant. Write `No verified findings.` when none survive.]

### Nits
[Brief one-line list of worthwhile small polish, with location and model(s). Omit this section if empty.]

### Dropped
- Reviewer [label] ([model name]): [N] dropped — [brief reasons] (one bullet per reviewer)
