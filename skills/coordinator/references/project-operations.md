# Project operations

## Named scopes

Use the project-wide paths and title by default. For a named scope, use the title
`<project>: Coordinator [<scope>]` and put `MEMORY.md` and `library/` under
`~/work/coordinator/<project>/scopes/<scope-key>/`. A scope is one or two slash-separated
components matching `[a-z0-9][a-z0-9-]*`, with `all` and `project-wide` reserved. Validate the name
before using it. Replace `/` with `+` in the directory key, so `feature/search` becomes
`feature+search`. Check the workspace root as usual. If existing named memory has a missing
or mismatched `Scope: <scope>` line, report the conflict and stop lookup for that scope.

On an ordinary request or worker report, match the current thread id to the project's
validated coordinator memory. If there's no match, use the canonical thread title to find
the scope and verify ownership. Stop if entries disagree about which scope the thread owns.

## Becoming the coordinator

When this thread starts coordinating, on a first run or when taking over, use the memory and
title for the selected scope. Confirm the current thread is top-level and has no coordinator
assignment for a different scope.

1. Find an existing coordinator for the same scope (see "Finding the coordinator"). If one
   exists and it isn't this thread, ask the user which one to keep. Don't run two.
2. Rename this thread to the scope's title (`t3_thread_update`, `action: "rename"`) and pin
   it (`t3_thread_organize`, `action: "pin"`). Look up its exact title with `t3_thread_list`
   (`titleContains`) and write the id and link to memory.
3. If the scope has no memory, initialize `MEMORY.md` and `library/` in its directory. Use the memory
   template below. For a named scope, seed Summary from the user's remit and relevant project context.
   For the project-wide coordinator, seed `MEMORY.md` from the README, `AGENTS.md`/`CLAUDE.md`,
   `COORDINATOR.md`, the last ~20 commits, open PRs, and open workday tasks for this repo if
   the `workday` skill is installed.
4. Check routines with `list_scheduled_tasks` for the project, and reconcile this coordinator's
   routines with its memory (see [Routines](#routines)).
5. On the project-wide coordinator's first run only, start one thread right away: area `explore`,
   produces `doc`,
   task "Explore the repository without changing anything. Write what it is, how it's built and
   checked, what looks wrong or unfinished, and three to five proposed next threads, each with
   area, produces, task, and done-when." Its proposed threads become proposals when it reports.
6. For the project-wide coordinator, if `COORDINATOR.md` is missing, propose one from what you
   learned, covering the topics under "The project" in [SKILL.md](../SKILL.md). Write it only after
   the user agrees.
7. Reply with the Summary, the open questions, and any setup recommendations (instructions,
   routines), and say you're ready.

## Memory template

For named scopes, add `Scope: <scope>` above `Coordinator thread`.

```markdown
# <project>

Coordinator memory for <repo path>. Updated <YYYY-MM-DD>.
Coordinator thread: <thread id> <thread link>

## Summary
2 to 5 sentences: what the project is, where it stands, what's next.

## Decisions
- YYYY-MM-DD <what the user decided, and why if it isn't obvious>

## Open questions
- <question>: <what would resolve it>

## Threads
| Who | Area | Title | Produces | Priority | Status | Next | Result | Link |

## Library
- library/<file>: <one line on what it is>, from <thread link>

## Routines
| Name | Schedule | What it does | Scheduled task id |

## Next checks
- YYYY-MM-DD <what to look at, and why then>
```

## Routines

Routines run as their own threads in the project, then report to the coordinator. For a
named scope, use the title `<project>: [<scope>] <name>` and include `Coordinator scope: <scope>`
in the prompt. Give it the scope's memory path and tell Send mode to target that scope.
Reconcile routines by their scope, using the task id in memory when recorded. Existing
coordinator routines with no scope go to the project-wide coordinator.

1. Propose it like a thread: name, schedule, what each run does, and that every run spends
   tokens whether or not anything changed. Wait for the user's go.
2. Create it with `schedule_task`: the project's `projectId`, `bindToCurrentThread: false`,
   `freshSession: true`, a `title` of `<project>: <name>`, and `fixed_time` with `timeOfDay` and
   `weekdays` for calendar schedules. Write the prompt so it stands alone: `Routine "<name>" for
   <project>. Read COORDINATOR.md and ~/work/coordinator/<project>/MEMORY.md. <What to check>.
   Then use the coordinator skill's Send mode, without asking first, to send the coordinator
   your result in at most three sentences, or "nothing new".`
3. Record it in memory's Routines with the scheduled task id.
4. To change or pause a routine, call `schedule_task` with its `scheduledTaskId` (`enabled: false`
   pauses it). Delete one only when the user asks.

## Fresh start

Because memory is the handoff, the coordinator can start over at any time. When its conversation
has been compacted more than once, or the user says it's gotten slow or confused, bring memory up
to date and tell the user to restart it: from any thread, `t3_thread_send` to the coordinator
with `freshContext: true` and the message `/coordinator` or `/coordinator <scope>`.

## Finding the coordinator

1. Check memory ownership as described in [SKILL.md](../SKILL.md) and [Named scopes](#named-scopes).
   Read `Coordinator thread` from the selected scope's memory. Use `t3_thread_read` to verify its
   `projectId` and archive state. Stop if the stored thread belongs to a different scope.
2. If the stored thread is missing, archived, or in another project, use `t3_thread_list` with
   the project's id and
   scope's title as `titleContains`. Only count threads with that exact title and no
   `parentThreadId`. For a named scope, verify they are unarchived with `t3_thread_read`.
3. More than one match: ask the user which is the coordinator.

## Sending work to the coordinator

In Send mode, from any thread in the project:

1. Find the named coordinator (for example, "send this to the triage coordinator"). An
   unqualified handoff goes to the project-wide coordinator.
2. Write the message: `[from thread <this thread's link>]`, then at most three plain sentences on
   what the work is, where it stands, and what's left or what to decide. No secrets or tokens.
3. Show the user the message and ask for the go, unless this thread is a routine run. Send it with
   `t3_thread_send` and `mode: "queue"`, and give the user the coordinator's link.
4. If the requested scope has no coordinator, offer to start one. On a yes, use `t3_thread_launch`
   in the project with the scope's title and the matching `/coordinator` command, followed by
   a blank line and the summary from step 2. On a routine run, report the missing coordinator and stop.

## Overview

A read-only summary across projects, from any thread. It writes nothing.

1. Read `~/work/coordinator/*/MEMORY.md` and `~/work/coordinator/*/scopes/*/MEMORY.md`.
2. Group coordinators by project. For each coordinator, label its scope and give at most four lines:
   the first sentence of the Summary and the coordinator's link, threads `running` or `needs you`
   with the Next of each `needs you` row, `you` rows that are `todo` (high priority first), and
   Next checks due within 7 days or overdue.
3. Put projects that need the user first (`needs you`, an overdue check, or a `you` row older
   than a week), then projects with running threads, then the rest, one line each.
4. Flag memory updated over 30 days ago as stale, and a missing or archived coordinator thread as
   orphaned, and suggest the coordinator's matching `/coordinator` command.
5. End with one line listing T3 projects that have no coordinator memory, from `t3_project_list`,
   skipping archived projects and scratch folders.

Don't start threads, send messages, or change memory from Overview. Point the user to the
project's coordinator, or offer Send.
