---
name: run-ai-clis
description: >
  Use when the user asks an agent to call local AI coding CLIs from the
  terminal, including `codex`, `opencode`, or Claude Code's `claude` CLI.
  Contains exact local command templates, model IDs, effort flags, and
  cross-tool execution rules so the agent can run the requested CLI directly
  instead of rediscovering syntax.
---

# Run AI CLIs

Use these mappings directly. Do not spend time rediscovering flags unless the
user asks for a different model or the command fails.

Prefer `claude` if available, over opencode, for Claude models such as Opus.
If the `claude` CLI is unavailable, OpenCode Zen or GitHub Copilot can run Opus;
OpenCode Go has no Opus model. Never switch between Zen and Go silently.
Prefer `codex exec` when calling Codex from another agent such as Claude Code.

If user mentions "ultracode" it means `xhigh` effort and asking Opus to use
dynamic workflows.

## Shorthand Map

- Codex CLI
  - interactive -> `codex`
  - non-interactive -> `codex exec`
  - non-interactive review -> `codex review` or `codex exec review`
  - set repo root -> `--cd <dir>`
  - allow edits -> `--sandbox workspace-write`
  - run outside a git repo -> `--skip-git-repo-check`
  - machine-readable stream -> `--json`
  - save final answer -> `--output-last-message <file>`
  - `gpt 6.1 sol` -> `-m gpt-6.1-sol`
  - reasoning effort -> `-c model_reasoning_effort='"<level>"'`; valid levels
    are model-specific
  - `codex review` has no `-m`; use `-c model='"<model>"'`
- OpenCode 2.0
  - Zen provider prefix -> `opencode/`
  - Go provider prefix -> `opencode-go/`
  - GitHub Copilot provider prefix -> `github-copilot/`
  - `opus 5.5` on Copilot -> `github-copilot/claude-opus-5.5`
  - `kimi k3` on Zen -> `opencode/kimi-k3`
  - `kimi k3` on Go -> `opencode-go/kimi-k3`
  - `kimi k3.1 pro` on Go -> `opencode-go/kimi-k3.1-pro` (not on Zen)
  - `opus 5.5` on Zen -> `opencode/claude-opus-5-5`
  - `fable 5.1` on Zen -> `opencode/claude-fable-5-1`
  - `gpt 6.1 sol` on Zen -> `opencode/gpt-6.1-sol`
  - `glm 5.3 fast` or `glm 5.3 flash` on Go -> `opencode-go/glm-5.3-flash`
  - `grok 4.7` on Go -> `opencode-go/grok-4.7`
  - `grok 4.7` on Zen -> `opencode/grok-4.7`
  - OpenCode Go has no Opus model
  - reasoning effort -> `-m 'provider/model#level'`; valid levels are model-specific
  - auto-approve permissions -> `--auto`
  - show reasoning blocks -> `--thinking`
- Claude Code CLI
  - `opus 5.5` -> `claude-opus-5-5`
  - `fable 5.1` -> `claude-fable-5-1`; use only when the user names Fable,
    because it costs about 2.5x Opus 5.5
  - plain `opus` can stay `opus` if the user did not pin a version
  - if user mentions `ultracode`, preserve the literal word
    `ultracode` in the prompt when practical; Claude uses it as a
    dynamic-workflow trigger keyword

## Command Templates

### Codex CLI

Non-interactive:

```bash
codex exec "<prompt>"
```

Pinned model and effort:

```bash
codex exec -m gpt-6.1-sol -c model_reasoning_effort='"xhigh"' "<prompt>"
```

Without `-m` and `-c`, Codex uses the model and effort set in
`~/.codex/config.toml`.

Non-interactive from a specific repo:

```bash
codex exec --cd <repo-dir> "<prompt>"
```

Allow Codex to edit files in the workspace:

```bash
codex exec --sandbox workspace-write --cd <repo-dir> "<prompt>"
```

Pass command output or logs as context:

```bash
<command> 2>&1 | codex exec "analyze this output and recommend the smallest fix"
```

Machine-readable event stream:

```bash
codex exec --json "<prompt>"
```

Write the final message to a file:

```bash
codex exec --output-last-message codex-result.md "<prompt>"
```

Review uncommitted changes:

```bash
codex review --uncommitted
```

Review against a base branch:

```bash
codex review --base main
```

Review with a pinned model and effort:

```bash
codex review -c model='"gpt-6.1-sol"' -c model_reasoning_effort='"xhigh"' --base main
```

Custom review instructions:

```bash
codex review "<review instructions>"
```

Review target flags (`--uncommitted`, `--base`, and `--commit`) cannot be
combined with custom review instructions. When both are needed, use
`codex exec` and name the target in the prompt:

```bash
codex exec "Review changes against main. <review instructions>"
```

Interactive:

```bash
codex
```

### OpenCode 2.0

Always use OpenCode 2.0 syntax for OpenCode commands.

#### Per-machine provider

Each machine may set its OpenCode provider in the `OPENCODE_PROVIDER`
environment variable (in a local shell dotfile, not in this repo). Read it
before choosing a model:

```bash
echo "$OPENCODE_PROVIDER"
```

- If the user names a provider or model, use it. That choice overrides the
  variable.
- If `OPENCODE_PROVIDER` is set, choose only models with that prefix, from
  the candidates below.
- If it is empty or unset, omit `-m` so OpenCode uses this machine's default
  model from its configuration (`opencode.json` or `opencode.jsonc`). If a
  specific model is required, use `opencode models` (no provider argument) to find the
  provider that has it, and ask the user if several do.
- If effort is requested without a chosen model, resolve the active/default
  provider and model from the session or configuration first, then pass that
  same model with `#<level>`.

Candidates per provider. Treat them as peers, not as a fixed default. Pick the
one that best fits the task and its expected speed and depth:

- `opencode` (Zen): `opencode/kimi-k3`, `opencode/gemini-3.8-flash`,
  `opencode/claude-opus-5-5`, `opencode/grok-4.7`, `opencode/gpt-6.1-sol`
- `opencode-go` (Go): `opencode-go/glm-5.3-flash`, `opencode-go/kimi-k3`,
  `opencode-go/kimi-k3.1-pro`, `opencode-go/grok-4.7`
- `github-copilot`: `github-copilot/claude-opus-5.5`,
  `github-copilot/gpt-6.1-sol`, `github-copilot/kimi-k3`,
  `github-copilot/gemini-3.8-flash`

Copilot model IDs use dots (`claude-opus-5.5`); Zen uses dashes
(`claude-opus-5-5`).

Non-interactive with the chosen model:

```bash
opencode run -m '<chosen-model>' "<prompt>"
```

Auto-approve permissions non-interactively (for example inside an isolated worktree):

```bash
opencode run --auto -m '<chosen-model>' "<prompt>"
```

Non-interactive with a selected provider and model:

```bash
opencode run -m opencode-go/kimi-k3 "<prompt>"
opencode run -m opencode/kimi-k3 "<prompt>"
```

Interactive with the chosen model:

```bash
opencode mini -m '<chosen-model>'
```

If the user explicitly asks for OpenCode reasoning effort, append `#<level>`
to the model selector:

```bash
opencode run -m 'opencode-go/grok-4.7#xhigh' "<prompt>"
```

Use `#variant`, not the OpenCode 1.x `--variant` flag. Grok 4.7 on Go
supports `low`, `medium`, `high`, and `xhigh`; other models have their own
variant names.

If the user explicitly asks to see reasoning blocks, add to `opencode run`:

```bash
--thinking
```

OpenCode model selectors are `provider/model#variant` (variant optional).
`opencode/...` uses Zen, `opencode-go/...` uses Go, and
`github-copilot/...` uses Copilot. Resolve the
provider as described in "Per-machine provider" above; never guess which
subscription is current.
If a requested model fails or appears stale, discover live IDs and variants
with:

```bash
opencode models
opencode api model.list
```

`models` lists available provider/model IDs. `api model.list` returns JSON
with model metadata in `data`; find the chosen `providerID` and `id`, then
inspect its `variants` array for supported IDs and settings. OpenCode 2.0's
`models` command takes no provider argument or `--verbose` flag.

Do not rediscover models on every run; use this only after a model-related
failure, when the user requests a model not mapped above, or when requested
effort requires checking a model's supported variants.

### Claude Code CLI

Non-interactive:

```bash
claude -p --model claude-opus-5-5 --effort xhigh "<prompt>"
```

Allow Claude to edit files and run commands non-interactively (for example inside an isolated worktree):

```bash
claude -p --permission-mode auto --model claude-opus-5-5 --effort xhigh "<prompt>"
```

JSON output:

```bash
claude -p --output-format json --model claude-opus-5-5 --effort xhigh "<prompt>"
```

Interactive:

```bash
claude --model claude-opus-5-5 --effort xhigh
```

## Execution Rules

- If the user names multiple CLIs, run them as separate commands and label outputs
  clearly.
- Prefer non-interactive commands (`codex exec`, `opencode run`, `claude -p`)
  unless the user explicitly wants an interactive session.
- Treat OpenCode Zen, Go, and GitHub Copilot as separate providers. Use the
  provider the user names; otherwise use `$OPENCODE_PROVIDER`; otherwise omit
  `-m` and keep OpenCode's active default, unless selecting a required model
  or reasoning variant.
- Do not fall back between providers (`opencode/`, `opencode-go/`,
  `github-copilot/`) without the user's approval because that changes which
  subscription pays.
- If the `claude` CLI is unavailable, use `opencode/claude-*` only when Zen is
  selected, or `github-copilot/claude-*` only when Copilot is selected. Go
  currently has no Opus model; check the catalog for other Claude models.
- When calling Codex from Claude Code, use `codex exec`; do not launch the
  interactive TUI unless the user explicitly asks for it.
- Keep the user prompt materially the same across tools unless the user
  asked for different roles.
- When the user or a skill names a Codex model or effort, pass it with `-m` or
  `-c`. If Codex rejects the model, report it and stop instead of running the
  config default.
- For Codex edits, add `--sandbox workspace-write`; otherwise leave Codex in
  its default read-only mode for analysis and review.
- Use `codex review` for review-only tasks when the user asks Codex to review
  repository changes.
- Select an OpenCode reasoning variant only when the user asks for a
  reasoning effort level; use a supported variant ID in the model selector.
- If the user explicitly asks for Claude `max` effort, use `--effort max`
  instead of `xhigh`.
- Do not use Codex `--dangerously-bypass-approvals-and-sandbox` unless the user
  explicitly requests it and the run is inside an externally controlled sandbox.
