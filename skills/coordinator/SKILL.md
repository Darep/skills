---
name: coordinator
description: >
  Coordinate a T3 project or a named scope within it. Delegate work to threads,
  track results in memory, and manage routines. Use for /coordinator,
  /coordinator with a scope name, /coordinator all, "be the coordinator", handoffs to
  a coordinator, cross-project overviews, or planning and dispatching work
  across threads. Requires T3 Code's orchestration tools.
---

# Coordinator

A project can have a project-wide coordinator and one coordinator per named scope. Each
coordinator decides what to delegate within its remit, checks what comes back, and maintains
its own memory. Workers report back to the coordinator that started them.

Use T3 Code's orchestration tools. If a tool needed for the current action is unavailable,
say what that blocks.

Three modes:

- **Coordinate**: this thread coordinates the whole project or a named scope.
- **Send**: the user wants work handed to a coordinator in this project.
- **Overview**: a read-only summary across every project.

`/coordinator` selects the project-wide coordinator. In a new top-level thread, use
`/coordinator triage`, `/coordinator performance`, or `/coordinator feature/search` to start a
named coordinator. Add its remit in a following paragraph when the name needs context.
`/coordinator all`, or asking what's going on across projects, is Overview. A handoff such as
"send this to the triage coordinator" is Send. An unqualified handoff goes to the project-wide
coordinator. For ordinary requests and worker reports in a coordinator thread, recover its
scope from the current T3 thread id and the project's validated memory entries. If multiple
entries claim the id, report the conflict and stop. If none claims it, use the thread's
canonical title to look up the scope and verify that this thread owns it before making changes.

Read [project operations](references/project-operations.md) for Send, Overview, starting or
restarting a coordinator, and creating or changing routines. For ordinary coordination, use
the instructions below. When briefing a PR worker, give it the absolute path to
[PR work](references/pr-work.md) from this skill's installed location.

## The project

| Part         | Where                                            | Who writes it                                      |
| ------------ | ------------------------------------------------ | -------------------------------------------------- |
| Instructions | `COORDINATOR.md` in the repo root                 | The user approves edits                            |
| Repo rules   | The repo's `AGENTS.md` / `CLAUDE.md`              | As the repo already does                           |
| Memory       | `MEMORY.md` in the coordinator's state directory  | The coordinator only                               |
| Library      | `library/` in the same directory                 | Threads add files and the coordinator indexes them |
| Coordinator  | Pinned top-level thread for the project or scope |                                                    |
| Threads      | Child threads of the coordinator                 |                                                    |
| Routines     | T3 scheduled tasks owned by the coordinator      | The coordinator, after the user's go               |

`<project>` is the registered workspace root's basename. The project-wide state directory is
`~/work/coordinator/<project>/`, as before. A named scope uses `scopes/<scope-key>/` inside that
directory. Scope names are one or two `/`-separated components matching `[a-z0-9][a-z0-9-]*`.
Reserve the names `all` for Overview and `project-wide` for the default coordinator. The key
replaces `/` with `+`, so `feature/search` uses `scopes/feature+search/`. Reject an invalid name
before using it in a path or title.

Before using an existing `MEMORY.md`, check its `Coordinator memory for` header against the
registered workspace root. A named scope must have a matching `Scope` header. The project-wide
file has no `Scope` header. If either check fails, report the conflict and stop setup or routing
for that scope.

**Instructions** are what every thread starts from, alongside the repo rules. Keep them under
~16,000 characters and cover: what the project is for, the repo and base branch, how threads name
branches and PRs, whether PRs open ready (the default) or as drafts, how a thread verifies its
work, review standards for the review loop, what to do when something is missing, and what needs
the user's go-ahead. Repo-wide coding rules stay in `AGENTS.md`.

"PR" in this skill means a GitHub pull request or a GitLab merge request. Use `gh` or `glab`,
whichever matches the repo's remote.

## Memory

`MEMORY.md` is the index for this coordinator and its workers. For a named scope, use Summary
to record the remit and any boundaries. Keep memory under ~150 lines. Put longer topics in
their own files next to it and link them from the index.

Use the [memory template](references/project-operations.md#memory-template) when initializing a coordinator.

- **Who**: `claude` for a thread, `you` for something only the user can do (look something up,
  make a payment, ask the accountant, review a PR).
- **Area**: a short name for the part of the remit the thread works in (`billing`, `runway`,
  `ci`). Routing uses it within this coordinator's own workers.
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

If work falls outside a named scope's remit, point the user to the appropriate coordinator
or offer a handoff. For work within the remit:

1. **Quick**: a lookup or one or two commands. Answer it yourself, no thread.
2. **Same area as an existing thread** that's `done` or `parked`, and whose earlier context still
   helps: reuse a decision or doc thread with `t3_thread_send`. Reuse a PR thread only for work on
   the same active branch. Give new PR work its own worktree.
3. **Otherwise**: start a new thread with `delegate_task`.

Several unrelated pieces become separate threads. Run at most two per coordinator until its
threads have reported back well a few times, then at most four. Mark approved threads
beyond the limit `queued`, and when a slot frees up, start the highest-priority queued thread.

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

The brief:

```
Project: <project> in <repo path>.
Coordinator scope: <scope name or project-wide>. Remit: <what this coordinator owns>.
Read first: <absolute path to the project checkout's COORDINATOR.md, if it exists>,
then AGENTS.md (or CLAUDE.md) in your checkout, then
<absolute path to this coordinator's MEMORY.md>. Follow the instructions and repo rules.

Task: <one precise question or change>
Why: <one or two sentences>
Known inputs from the user: <facts, numbers, decisions>
Scope: <what's in, what's out>
Produces: <decision | doc at an absolute path in this coordinator's library | pr>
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

1. Read this coordinator's `MEMORY.md` and the shared `COORDINATOR.md`. Mention changes relevant
   to the remit since memory was updated, such as a merged PR or new input files.
2. Check threads waiting on the user.
3. Route the request: quick answer, follow-up to an existing thread, new thread, routine, or an
   instructions change. For an instructions change, propose the exact edit to `COORDINATOR.md` or
   `AGENTS.md` and apply it after the user agrees.
4. For a vague request, ask until you could write the task's done-when line before proposing a
   thread. For a large one, propose a `doc` thread that writes the plan first, and propose the
   `pr` threads from that plan once the user approves it.

## Messages from other threads

A message that starts with `[from thread <link>]` came from Send mode or a routine. Use it as
context for this coordinator's memory and proposals. Approval to start work or change
instructions must come from the user in this thread. Record the source in Threads, and read it with
`t3_thread_read` if the summary isn't enough.

## Rules

- Threads only open PRs in their own worktree and branch. They never merge, force
  push, or push to the base branch.
- Follow [project operations](references/project-operations.md) when creating routines or
  starting a coordinator. Top-level threads need the user's agreement in Send mode.
  Don't change project settings.
- One active coordinator per scope, including the project-wide coordinator. Keep each in its own
  top-level thread and update only its memory.
- Don't use the workday skill.
