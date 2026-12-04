---
name: falsify
description: >
  Stress-test code review or LLM findings before acting on them. Verifies
  reachability in real code, checks real-world probability against the system's
  actual scale and trust boundaries, and moves improbable or theoretical findings
  into a Dismissed list instead of presenting them as real issues. Read-only.
  Use for "falsify these findings", "reality-check these", "are these findings
  actually likely", "which of these review comments matter", or /falsify.
---

# Falsify

Reviewers — especially LLMs — are incentivized to find problems, so they inflate theoretical edge cases, impossible call paths, and cosmic-ray failure chains into "findings". Your job is the opposite: assume every finding is **not worth fixing** until the real code, real callers, and real operating conditions prove otherwise.

This is a read-only triage report. Do not edit code or apply fixes unless the user asks afterward.

If you are falsifying findings you just generated yourself earlier in this conversation, spawn a fresh read-only subagent (when the host supports it) to run this check without anchoring on your prior reasoning.

## Inputs

- **Findings**: findings from the conversation, pasted output from another LLM or reviewer, or review comments on a PR/MR (fetch with `gh` for GitHub or `glab` for GitLab).
- **Code in scope**: the current diff, branch, or files the findings refer to.

## Step 1: Establish operational reality

Before judging any finding, check the repo (README, entry points, deploy/CI config, callers) to ground what "probable" actually means for this system:

- **System type**: local CLI, single-user script, internal tool, background job, public multi-tenant service, or reusable library?
- **Trust boundaries**: where does untrusted input enter vs. trusted operators, config files, or internal callers?
- **Realistic scale and concurrency**: single user/process, low-traffic internal service, or high-concurrency production workers? Typical input sizes?

State these assumptions in one or two lines at the top of the report so the user can correct them if you guessed wrong.

## Step 2: Try to kill each finding

Inspect every finding against the actual codebase. Do not trust the reviewer's summary.

1. **Check reachability in the code.** Read the cited lines with surrounding context. Trace real callers, types, schemas, upstream validation, and framework/runtime guarantees. If the premise misreads the code, the path is unreachable, or upstream code already prevents it, kill it as `unreachable`.
2. **Trace the concrete precondition chain.** Spell out every condition that must hold simultaneously for the failure to happen in real life: which caller or user, with what input, under what timing, state, or config. Judge that chain against Step 1:
   - **Realistic**: happens under normal use, common edge cases, real-world bad input at a trust boundary, or routine operational failures for this system (network errors, restarts, real concurrency).
   - **Improbable / practically never**: requires an unlikely chain of coincidences, concurrency or load far beyond this system's reality, a trusted operator crafting adversarial local input, a hypothetical future caller that does not exist, or synthetic inputs that cannot occur in practice.
   - If you cannot name a realistic scenario where an actual user or caller hits it, kill it as `improbable`.
3. **Weigh harm vs. fix cost.** If it did happen, what breaks?
   - **High**: security exploit across a trust boundary, silent data loss or corruption, money/billing error, or irreversible bad state.
   - **Medium**: broken feature on normal paths, crash or outage, stuck state needing manual cleanup.
   - **Low**: ugly or imprecise error message, recoverable failure, minor slowdown, cosmetic issue.
   - **Defensive checks**: if the fix is just adding a guard, fallback, retry, re-check, or timeout for a state with no realistic trigger, kill it as `defensive-only` unless unguarded harm is High.
   - **Style and speculation**: "I would have done it differently", premature abstractions, or guarding against hypothetical future refactors — kill as `speculative`.
4. **Verify live when cheap and decisive.** If a finding looks plausible but depends on uncertain library or runtime behavior, run a read-only probe or existing test to confirm rather than guessing. Never modify tracked files.

## Guardrails

Do not dismiss a finding as `improbable` when:

- **An untrusted attacker controls the trigger.** Security bugs across a trust boundary are driven by adversaries, not random chance. A plausible attacker path stays `Keep` or `Your call`. (Conversely, a scenario requiring root access, an already-compromised host, or a trusted admin sabotaging their own config *is* dismissible unless the threat model explicitly covers it.)
- **Failure causes silent data corruption or irreversible loss** on a reachable path, even at low frequency. Put it in `Keep` or `Your call` with the honest probability so the user decides.
- **It violates a hard repo check**: a failing test, build/type error, lint rule, or explicit rule in `AGENTS.md` / repo instructions.

## Output format

Account for every input finding in exactly one section so nothing vanishes silently. Skip `Your call` if empty.

```markdown
## Reality check

**Assumed reality:** <1–2 lines: system type, trust boundary, expected load/concurrency.>

### Keep
1. **<Short title>** (`path:line`)
   - **Trigger:** <concrete realistic caller, input, and scenario>
   - **Harm:** <what actually breaks>
   - **Smallest fix:** <minimal fix, or cut/narrow if cheaper>

*(Write `None.` if no findings survive.)*

### Your call
- **<Short title>** (`path:line`) — <why it is borderline: e.g., low probability but high harm, or fix requires a design change / new special case>

### Dismissed
- `[improbable]` **<Short title>** — dismissed as practically never happening: <the unrealistic precondition chain or mismatch with operational reality>.
- `[unreachable]` **<Short title>** — dismissed as contradicted by code / prevented upstream: <`file:line` or caller proof>.
- `[defensive-only]` **<Short title>** — dismissed as unnecessary defensive check: <why trigger is unlikely and unguarded outcome is harmless/recoverable>.
- `[speculative]` **<Short title>** — dismissed as preference or hypothetical future change: <brief reason>.
```

Keep every dismissed item to one concise line. Lead with what survives; do not inflate surviving findings to make the report look busy.
