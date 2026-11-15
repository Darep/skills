# Skills

These are the LLM skills that I use.

## My Skills

- [annotate-plan](skills/annotate-plan/SKILL.md) - Render plans as an annotatable local HTML page with paste-back prompts.
- [audit-tests](skills/audit-tests/SKILL.md) - Audit a PR's tests for mock-testing, over-mocking, weak assertions, and untested behavior.
- [conductor](skills/conductor/SKILL.md) - Drive a formed plan to approved MRs: implement, verify, review, commit, CI and review threads, stopping only at the user's gates. Uses `interrogate`, `ponytail-review` and `opening-a-pr`.
- [coordinator](skills/coordinator/SKILL.md) - Run a T3 project: a coordinator thread, worker threads, memory, library, and routines. PR threads review their work with `interrogate` before opening the PR.
- [council](skills/council/SKILL.md) - Three delegates on different models review the work and score it each round until satisfied.
- [deep-interrogate](skills/deep-interrogate/SKILL.md) - Adversarial multi-model review of a whole codebase, split into areas and cross-cutting concerns. Requires `interrogate`.
- [falsify](skills/falsify/SKILL.md) - Reality-check review or LLM findings against real code, callers, and operational probability, moving improbable or unreachable ones to Dismissed.
- [macos-reminders](skills/macos-reminders/SKILL.md) - Create reminders in the macOS Reminders app at a given date and time.
- [nitpickle](skills/nitpickle/SKILL.md) - Spawn a subagent for a thorough final quality review.
- [project-plan](skills/project-plan/SKILL.md) - Run a multi-session project from a checked plan and append-only log in `docs/plans/<slug>/`. A lighter take on aakso's [workbook-skill](https://git.services.upcloud.com/aakso/workbook-skill).
- [run-ai-clis](skills/run-ai-clis/SKILL.md) - Teach agent to call Codex, OpenCode, and Claude Code so the LLM doesn't resort to guessing or wasting time figuring it out.
- [workday](skills/workday/SKILL.md) - Track tasks as markdown files in `~/work/workday`: start, update and finish tasks, standups, and syncing.

## Community Skills

### [Anthropic Skills](https://github.com/anthropics/skills/tree/e4bb5d960d87126ff3b3a8af1a104b7db67560ba) by Anthropic (Apache-2.0)

- [frontend-design](skills/frontend-design/SKILL.md) - Create distinctive frontend designs with intentional typography, color, layout, and copy.

### [Inside Macintosh](https://github.com/tomdale/inside-mac/tree/a49cd126fe7a640fd8a085fdc1b28cc4aac6339a) by Tom Dale (MIT)

- [inside-mac](skills/inside-mac/SKILL.md) - Plan, write, review, and render developer documentation in the Inside Macintosh style, including a print-quality PDF book.

### [Ponytail](https://github.com/DietrichGebert/ponytail) by Dietrich Gebert (MIT)

- [ponytail](skills/ponytail/SKILL.md) - Lazy senior dev mode: the smallest complete change and a reply you understand in one read.
- [ponytail-audit](skills/ponytail-audit/SKILL.md) - Whole-repo quality audit: bugs, security, load, missing tests, speed, and what to cut.
- [ponytail-debt](skills/ponytail-debt/SKILL.md) - Ledger of `shortcut:` comments and deliberate shortcuts.
- [ponytail-gain](skills/ponytail-gain/SKILL.md) - Scoreboard of Ponytail's measured impact from its benchmarks.
- [ponytail-help](skills/ponytail-help/SKILL.md) - Quick reference for Ponytail commands, modes, and related skills.
- [ponytail-review](skills/ponytail-review/SKILL.md) - Diff quality review: bugs, security, load, missing tests, speed, and what to cut.

### [pstack](https://github.com/cursor/plugins/tree/09d06eb4b97a1020ab31e84030e38baf1099c7dc/pstack) by Lauren Tan

- [interrogate](skills/interrogate/SKILL.md) - Adversarial multi-model review of a diff or PR, synthesized into one verdict.
- [opening-a-pr](skills/opening-a-pr/SKILL.md) - Open focused, ready PRs with ordered commits, stacks, and a briefing-style title and body.
- [blast-radius](skills/blast-radius/SKILL.md) - Trace effects beyond a diff and verify its key safety assumption.
- [create-verification-skill](skills/create-verification-skill/SKILL.md) - Create a repo-specific skill for repeatable app verification.
- [maintain-verification-skill](skills/maintain-verification-skill/SKILL.md) - Keep a verification skill and its feature map accurate as the app changes.
- [how](skills/how/SKILL.md) - Explain how a subsystem works.
- [sharpen](skills/sharpen/SKILL.md) - Deepen a task's approach and rewrite the prompt.
- [in-your-own-words](skills/in-your-own-words/SKILL.md) - Restate the user's goals and the problem they want to solve.
- [unslop](skills/unslop/SKILL.md) - Edit prose to remove AI writing tells.
- [no-comments](skills/no-comments/SKILL.md) - Remove unnecessary code comments and fix the code that needed them.

Adapted for Codex, Claude Code, and OpenCode. `opening-a-pr` comes from the `poteto-mode` playbook of the same name.

`sharpen` is imported verbatim from [pstack at bf0c7cd](https://github.com/cursor/plugins/tree/bf0c7cd80abdbf7fe47b634978a7d1b4071f71a7/pstack). `in-your-own-words` is imported verbatim from [pstack at 101b274](https://github.com/cursor/plugins/tree/101b274dd991f694e1f7024be2157e5f3adf07de/pstack). They need no host-specific adaptations and retain upstream's explicit-invocation setting.

`no-comments` is adapted from [pstack at 4d5593e](https://github.com/cursor/plugins/tree/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack). It keeps explicit invocation and preserves directives that affect builds, execution, or code generation.

Deviation from upstream: `interrogate` and `unslop` do not set `disable-model-invocation`, because Claude Code blocks one skill from running a skill with that flag. `unslop` triggers only on request instead of always.

### [Cursor Team Kit](https://github.com/cursor/plugins/tree/ecc249f1e306fc64ddf83c7bed16cacf7c2239db/cursor-team-kit) by Cursor (MIT)

- [deslop](skills/deslop/SKILL.md) - Remove AI-generated slop from the branch diff.

### [Skills for Real Engineers](https://github.com/mattpocock/skills) by Matt Pocock (MIT)

- [codebase-design](skills/codebase-design/SKILL.md) - Shared vocabulary and principles for designing deep modules and clean seams.
- [grilling](skills/grilling/SKILL.md) - Reusable interview workflow used by the grilling skills.
- [domain-modeling](skills/domain-modeling/SKILL.md) - Build and sharpen a project's shared domain language and design decisions.
- [grill-me](skills/grill-me/SKILL.md) - Relentlessly interview the user to sharpen a plan or design.
- [grill-with-docs](skills/grill-with-docs/SKILL.md) - Sharpen a plan or design while creating ADRs and a glossary.
- [improve-codebase-architecture](skills/improve-codebase-architecture/SKILL.md) - Scan a codebase for deepening opportunities, render a visual HTML report, and grill through a chosen candidate.

### Other

- [bro](skills/bro/SKILL.md) - Re-explain the previous assistant message, or pasted text, in plain language. ([luchasarie/bro-skill](https://github.com/luchasarie/bro-skill), MIT)
- [i-have-adhd](skills/i-have-adhd/SKILL.md) - Shape responses for ADHD-friendly reading with clear actions, numbered steps, and fewer tangents. ([ayghri/i-have-adhd](https://github.com/ayghri/i-have-adhd), MIT)
- [plan-miikka](skills/plan-miikka/SKILL.md) - Agree the shape of a change before editing, then execute it in reviewed phases. ([miikkajs/plan-mode](https://github.com/miikkajs/plan-mode/tree/9d10fc22149640e7eb13bb3336230000f6c769e2) by Miikka Salomaa, MIT)
