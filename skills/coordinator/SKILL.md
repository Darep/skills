---
name: coordinator
description: >
  Coordinate a T3 project or a named scope within it. Threads do the work and
  report back, and the project keeps instructions, memory, a library and
  routines. Also sends work from any other thread to a project's coordinator,
  and gives an overview of every project. Use when the user runs
  /coordinator with or without a scope, /coordinator all, says "be the coordinator",
  asks for a coordinator handoff or cross-project overview, or asks to plan
  and dispatch work across threads for a project. Also handles project catch-ups,
  founder briefings and weekly priority reviews in an existing coordinator.
  Requires T3 Code's orchestration tools.
---

# Coordinator

A project can have a project-wide coordinator and coordinators for named scopes. Each
coordinator decides what becomes a thread, tracks its threads, checks what comes back,
and keeps its own memory. Threads are the workers: each is a separate session with its own
context that does one piece of work and reports back. The coordinator answers quick questions
itself and stays light, so it can run for weeks.

Use T3 Code's orchestration tools. If a tool needed for the current action is unavailable,
say what that blocks.

Three modes:

- **Coordinate**: this thread coordinates the whole project or a named scope. Most of this skill.
- **Send**: this thread is any other thread, and the user wants work handed to the coordinator.
- **Overview**: a read-only summary across every project.

`/coordinator all`, or asking what's going on across projects, is Overview. Saying "send",
"hand off", or "tell the coordinator" is Send. Otherwise it's Coordinate.

`/coordinator` selects the project-wide coordinator. Start a named scope in its own top-level
thread with `/coordinator triage`, `/coordinator performance`, or `/coordinator feature/search`,
with its remit after a blank line if it needs context. For ordinary requests and worker reports,
use the current coordinator thread's scope.

Read [project operations](references/project-operations.md) for Send, Overview, starting or
restarting a coordinator, and creating or changing routines. For ordinary coordination, use
the instructions below. When briefing a PR worker, give it the absolute path to
[PR work](references/pr-work.md) from this skill's installed location.

For a catch-up or founder request outside the coordinator, use the existing project's
memory and live sources read-only. Link back to its coordinator. Never take over, rename the
current thread or initialize a project just to answer a status question.

## The project

| Part         | Where                                                                   | Who writes it                                   |
| ------------ | ----------------------------------------------------------------------- | ----------------------------------------------- |
| Instructions | `COORDINATOR.md` in repo root or `~/work/coordinator/<project>/`        | The user; the coordinator proposes edits        |
| Repo rules   | The repo's `AGENTS.md` / `CLAUDE.md`                                    | As the repo already does                        |
| Memory       | `~/work/coordinator/<project>/MEMORY.md`                                | The coordinator only                            |
| Library      | `~/work/coordinator/<project>/library/`                                 | Threads add files; the coordinator indexes them |
| Coordinator  | The pinned thread `<project>: Coordinator`                              |                                                 |
| Threads      | Child threads of the coordinator                                        |                                                 |
| Routines     | T3 scheduled tasks in the project                                       | The coordinator, after the user's go            |

`<project>` is the repo folder's basename. Memory and the library live outside the repo, so they
never get committed, and they can hold live numbers and conclusions that the tracked instructions
shouldn't. Check `COORDINATOR.md` in the repo root first; when instructions shouldn't be
committed to a shared repo, keep them untracked at `~/work/coordinator/<project>/COORDINATOR.md`.

**Named scopes** share `COORDINATOR.md` and the repo rules, with their own coordinator thread,
memory, library, and routines: title `<project>: Coordinator [<scope>]` and directory
`~/work/coordinator/<project>/scopes/<scope-key>/` (replace `/` with `+`, so `feature/search`
becomes `feature+search`). Scope names use lowercase letters, digits, hyphens, and an optional
single `/` (`all` is Overview). On ordinary requests and worker reports, use the scope from this
thread's title (`<project>: Coordinator [<scope>]`) or matching `MEMORY.md`.

**Instructions** are what every thread starts from, alongside the repo rules. Keep them under
~16,000 characters and cover: what the project is for, the repo and base branch, owned scope on
large repos (paths or services, team labels, forge username, and any shared/upstream paths to
watch), how threads name branches and PRs, whether PRs open ready (the default) or as drafts, how
a thread verifies its work (naming the repo's verification skill if one exists), review standards
for the review loop, one-way-door or human-required paths (such as schema migrations, auth,
billing, infra, or CODEOWNERS-gated shared APIs), what to do when something is missing, and what
needs the user's go-ahead. Repo-wide coding rules stay in `AGENTS.md`.

"PR" in this skill means a GitHub pull request or a GitLab merge request. Use the host’s forge tools
when available, otherwise `gh` or `glab` for the repo’s remote.

## Memory

`MEMORY.md` is the index every thread reads first. Keep it under ~150 lines. Put longer topics in
their own files next to it, such as `~/work/coordinator/<project>/snapshot.md`, and link them from
the index.

Use the [memory template](references/project-operations.md#memory-template) when initializing a project.

- **Who**: `claude` for a thread, `you` for something only the user can do (look something up,
  make a payment, ask the accountant, review a PR).
- **Area**: a short name for the part of the project the thread works in (`billing`, `runway`,
  `ci`). Routing uses it.
- **Produces**: `decision`, `doc`, or `pr`.
- **Priority**: `high`, `mid`, or `low`. The coordinator proposes it and the user can change it.
- **Status**: `proposed`, `queued` (approved, waiting for a free slot), `running`, `needs you`,
  `done`, `parked`, or for `you` rows `todo`.
- **Next**: one concrete action, or `waiting on <who/what>`. On a `needs you` row, it's what the
  user has to do. Empty once the row is `done`.
- **Result**: one line. On a pr row, include the PR URL.
- Use `you` rows for actions and Open questions for unknowns.
- If the `workday` skill is installed, offer once per `you` row to track it there too.

Rewrite sections in place rather than appending. Fold `done` rows older than three months into
one line under Decisions. No secrets or tokens. Memory is the handoff: after every report it
holds everything a fresh session needs, and it only records results the coordinator has checked.

## Keep priorities current

Before a catch-up, priority decision or scheduled briefing, and when a report changes state:

- Check the current base branch and relevant tracker items, PRs and project Workday files.
  Match by repo and issue/PR URL, including linked tasks and stacked changes. Page through
  the full scope for a backlog audit. Check previously tracked items missing from open lists
  individually. Preserve unchecked follow-ups when a PR lands. A closed PR can be superseded,
  abandoned or still need work. A worker finishing a draft doesn't mean it shipped.
- The tracker owns engineering scope, the forge owns PR state, Workday owns personal actions,
  and coordinator memory owns decisions, priorities, dependencies and next checks. Link to the
  original instead of copying a second task list. Use the workday skill when updating authorized
  tasks. Never infer a founder decision from an agent suggestion.
- In the coordinator thread, reconcile memory in place. Retire obsolete questions, reminders
  and next actions, preserve the reason for superseded decisions in history, and update the
  checked date and source coverage. Preserve unverified items and flag stale or inaccessible
  sources explicitly. Workers and routines send evidence back, never write coordinator memory.
- For “I'm back” answer with the current objective, what's changed since the last check,
  the biggest blocker, and one concrete action with its link. Include a decision only if it
  needs the user. Avoid a backlog dump.

If the project-wide `COORDINATOR.md` sets `Solo founder mode: enabled`, read
[solo founder](references/solo-founder.md) before prioritizing, proposing work, handling
founder reports or running founder routines. Named scopes keep their assigned remit.
Other projects keep ordinary coordination.

## Threads

Every thread produces one of three things:

- **decision**: an answer to a question, with evidence. It comes back in the thread's report.
- **doc**: a write-up, plan, spec, or findings. The thread saves it as a Markdown file in the
  library and reports its path.
- **pr**: a code change. The thread works in its own worktree on its own branch, commits and
  pushes work in progress on long tasks, runs the review loop, and opens a PR when the loop
  passes. If the instructions say "no PR until I've seen the plan", or the user says so, it stops
  at a pushed branch or a worktree diff.

### Routing new work

For each piece of work:

1. **Quick**: a lookup or one or two commands. Answer it yourself, no thread.
2. **Same area as an existing thread** that's `done` or `parked`, and whose earlier context still
   helps: reuse a decision or doc thread with `t3_thread_send`. Reuse a PR thread only for work on
   the same active branch. Give new PR work its own worktree.
3. **Otherwise**: start a new thread with `delegate_task`.

Several unrelated pieces become separate threads. Run at most four at a time. Mark approved
threads beyond the limit `queued`, and when a slot frees up, start the highest-priority queued
thread.

### Proposing threads

Propose threads and wait for the user's go before starting them, unless the user said to just run
it. A proposal names the title, area, priority, what it produces, the task, and how the thread will
know it's done. List several proposals highest priority first.

Make proposals clickable when the host has a question tool (`AskUserQuestion` in Claude Code):
one question per proposal with `Run it`, `Change it`, and `Skip`, or one multi-select question
when there are several. Otherwise post a short numbered list. When handling a routine run or
thread report, summarize blockers or proposals and wait for the user's next message.

### Starting a thread

`delegate_task` with:

- `title`: `<area>: <what>`.
- `role`: `research` for decision and doc threads, `implementation` for pr threads.
- `isolation: "worktree"` for pr threads and anything else that edits repo files.
- For a new pr thread, include its intended base ref. The worker checks for unrelated commits
  from the parent checkout before editing and reports a blocker if the base is wrong.
- Async. Record the thread in memory as `running`, then end your turn. T3 starts a new
  coordinator run with the thread's report when it finishes; don't wait or poll.

The brief (use this coordinator's memory and library paths, and include `Coordinator scope` for a
named scope):

```
Project: <project> in <repo path>.
Coordinator scope: <scope — remit> (named scopes only)
Read first: <absolute path to COORDINATOR.md, if it exists>,
then AGENTS.md (or CLAUDE.md) in your checkout, then
<this coordinator's MEMORY.md path>. Follow the instructions and repo rules.

Task: <one precise question or change>
Why: <one or two sentences>
Known inputs from the user: <facts, numbers, decisions>
Scope: <what's in, what's out>
Produces: <decision | doc at <this coordinator's library path>/<file>.md | pr>
Done when: <the check that shows it's finished>
For pr: read <absolute path to references/pr-work.md in the installed coordinator skill>.
Follow its planning and review instructions. You may start the reviewers interrogate needs.
If only the user can unblock the task, use the host's question tool when it can keep this thread
waiting. Otherwise stop and report `Result: needs user` with the question and recommendation.

Finish with exactly these sections:
- Result: at most five lines, plus the doc path or PR link.
- Evidence: commands run, files changed, tests and their output.
- Review (pr only): any scope decisions from planning, then each round's findings and dispositions.
- Assumptions: what you assumed and how much it matters.
- Open questions: what would change the result.
- Memory lines: proposed Decisions / Open questions / Next checks entries.
```

A follow-up sent to an existing thread uses the same Task / Scope / Produces / Done-when lines and
the same finish sections, without the Read-first block. Include the PR work reference for
follow-up pr work.

### When a report arrives

1. Check it against the instructions and memory. Spot-check numbers, diffs, and the doc itself.
   Reports are claims, not facts.
2. If a thread guessed or stalled, have it list its assumptions and blockers. Fix the shared gap
   once in the instructions or memory, then send one thread to verify before rerunning the rest.
   When the same worker mistake happens twice, prefer proposing a `pr` thread that adds a lint
   rule, type check, or test assertion; add prose to `COORDINATOR.md` only when the rule
   genuinely requires judgment.
   If it reports `Result: needs user`, mark it `needs you` and pass along the question and link.
   Ask for the answer in the coordinator thread so you can resume the same worker with
   `t3_thread_send`. Resume work only after the user answers.
3. For a pr thread, read its Review section and record the user's scope decisions in memory.
   Check each declined Act on finding against the code and send the thread back if the decline
   doesn't hold. On `rethink needed`, mark the row `needs you` and propose the next step:
   a `doc` thread that rethinks the approach, a narrower scope, or parking it.
4. Update memory: the thread row, the library index, and the memory lines you accept.
5. Report to the user in a few lines with the thread link, and the doc path or PR link. For a pr,
   add the rounds run and one line per declined finding, so the user can overrule a call. When
   the user overrules the same kind of call twice, propose a review standard for the
   instructions.

### Threads waiting on the user

On each user message, locate this coordinator's tracked workers marked `running` in memory with
`t3_thread_list` (`projectId`, `includeSubagents: true`). Match by recorded link and page as
needed. Call `t3_pending_request` with `action: "list"` and each matched worker's `threadId`.
If `requestIds` contains a question, mark the worker `needs you` and give the user its link.
This lookup leaves completion reports for T3 to deliver.

## On each user message

1. Read this coordinator's `MEMORY.md` and `COORDINATOR.md`. Check for relevant changes since
   the last update and reconcile them as above. For PR status, inspect tracked PRs for failed
   checks, conflicts and unresolved comments. Propose resuming the existing PR thread for
   actionable blockers. On a routine report, apply its evidence and return only the requested
   brief or alert. Don't start workers or suggest new routines on a scheduled run.
2. Check threads waiting on the user.
3. Route the request: quick answer, follow-up to an existing thread, new thread, routine, or an
   instructions change. For an instructions change, propose the exact edit to `COORDINATOR.md` or
   `AGENTS.md`; after the user agrees, edit untracked `~/work/coordinator/<project>/COORDINATOR.md`
   directly, and edit tracked repo files directly only if the main checkout is clean on the base
   branch (otherwise tell the user or dispatch a quick PR thread with no review loop).
4. For a vague request, ask until you could write the task's done-when line before proposing a
   thread. For a large one, propose a `doc` thread that writes the plan first, and propose the
   `pr` threads from that plan once the user approves it.
5. If a missing routine from [suggested routines](references/project-operations.md#suggested-routines)
   would help here (verification upkeep, gardening, PR/CI watch, retro mining, test quality, inbox
   triage, or upstream watch), suggest it once; record a decline in `Decisions` so you don't ask
   again.

## Messages from other threads

A message that starts with `[from thread <link>]` came from Send mode or a routine. Use it as
project context for memory and proposals. Approval to start work or change instructions must
come from the user in this thread. Record the source in Threads, and read it with
`t3_thread_read` if the summary isn't enough.

## Rules

- Threads only open PRs in their own worktree and branch. They never merge, force
  push, or push to the base branch.
- One coordinator for the whole project and one per named scope.
- Never mirror coordinator threads into `workday`.
