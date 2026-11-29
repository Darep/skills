# Project operations

## Becoming the coordinator

1. Get the current thread and project ids from `t3_thread_list`, and the registered
   workspace root from `t3_project_read`. Choose the scope and validate its memory as
   described in [SKILL.md](../SKILL.md). The canonical title is
   `<project>: Coordinator` for project-wide and `<project>: Coordinator [<scope>]` for a named scope.
2. Find the coordinator for the requested scope (see [Finding the coordinator](#finding-the-coordinator)).
   If a different active thread owns it, give the user its link. A takeover needs the user's
   decision and the old thread to be archived first. Start only in a top-level thread with no
   other coordinator assignment. Check the current thread's parent and title, and
   compare its id with the other validated memory entries for the project.
3. Rename this top-level thread to the canonical title with `t3_thread_update` and pin it
   with `t3_thread_organize`. Verify its id and link with exact-title lookup before saving
   them, and stop on duplicate matches. Create the scope's state directory, `library/`,
   and `MEMORY.md` if needed. Keep existing memory on restart or takeover.
4. Seed new named memory from the user's remit and relevant project context. Clarify an
   ambiguous remit before dispatching workers. Seed new project-wide memory from the README,
   `AGENTS.md`/`CLAUDE.md`, `COORDINATOR.md`, the last ~20 commits, open PRs, and open workday
   tasks for this repo if the `workday` skill is installed. Reconcile this coordinator's
   routines as described below.
5. On the first project-wide run only, start one thread right away: area `explore`, produces `doc`,
   task "Explore the repository without changing anything. Write what it is, how it's built and
   checked, what looks wrong or unfinished, and three to five proposed next threads, each with
   area, produces, task, and done-when." Its proposed threads become proposals when it reports.
6. If the project-wide coordinator finds no `COORDINATOR.md`, propose one from what you learned,
   covering the topics under "The project" in [SKILL.md](../SKILL.md). Write it only after the
   user agrees.
7. Reply with the remit, open questions, and any setup recommendations.

## Memory template

Include the `Scope` line for named scopes only.

```markdown
# <project>

Coordinator memory for <repo path>. Updated <YYYY-MM-DD>.
Scope: <scope name>
Coordinator thread: <thread id> <thread link>

## Summary
2 to 5 sentences on the remit, where it stands, and what's next.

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

Routines run as their own threads in the project, then report to the coordinator that owns the
routine. When reconciling `list_scheduled_tasks`, use recorded task ids and each routine's
prompt to identify ownership. Named routines have a `Coordinator scope: <scope>` line. Legacy
prompts that send results to the coordinator without a scope belong to the project-wide
coordinator. Skip unrelated tasks and report any disagreement between memory and the prompt.

1. Propose it like a thread: name, schedule, what each run does, and that every run spends
   tokens whether or not anything changed. Wait for the user's go.
2. Create it with `schedule_task`: the project's `projectId`, `bindToCurrentThread: false`,
   `freshSession: true`, and `fixed_time` with `timeOfDay` and `weekdays` for calendar schedules.
   Use `<project>: <name>` for the title, or `<project>: [<scope>] <name>` for a named scope.
   Write a standalone prompt with the project, the exact check to run, and absolute paths to
   shared `COORDINATOR.md` if present and this coordinator's `MEMORY.md`. For a named routine,
   include the scope line. Direct Send mode to that exact scope, or explicitly to the project-wide
   coordinator, with the result in at most three sentences or "nothing new".
3. Record it in memory's Routines with the scheduled task id.
4. To change or pause an owned routine, call `schedule_task` with its `scheduledTaskId`
   (`enabled: false` pauses it). Delete one only when the user asks.

## Fresh start and retirement

Because memory is the handoff, the coordinator can start over at any time. When its conversation
has been compacted more than once, or the user says it's gotten slow or confused, bring memory up
to date and tell the user to restart it: from any thread, `t3_thread_send` to the coordinator
with `freshContext: true` and the matching command, such as `/coordinator feature/search`.

When a scope is finished and the user wants to retire it, resolve or hand off its active workers,
pause its routines, then archive the coordinator thread. Keep the memory and library for reference.

## Finding the coordinator

1. Resolve the requested scope before looking up threads. Read `Coordinator thread` from its
   validated memory. Use `t3_thread_read` with `afterPosition: -1` and `limit: 1` to check thread
   metadata without fetching recent worker results. Verify that the stored thread is unarchived,
   top-level, and in the same `projectId`. If its title names a different coordinator scope,
   report the conflict and stop lookup.
2. If there is no valid stored thread, use `t3_thread_list` scoped to that `projectId` with
   `titleContains` set to the canonical title. Page as needed. For top-level threads with
   that exact title, check archive state with `t3_thread_read` before counting them.
3. If fallback lookup finds more than one match, ask which thread owns the scope. Resolve
   a missing or archived named target in that scope only.

## Sending work to the coordinator

In Send mode, from any thread in the project:

1. Find the coordinator for the named target, or the project-wide coordinator for an unqualified
   handoff.
2. Write the message: `[from thread <this thread's link>]`, then at most three plain sentences on
   what the work is, where it stands, and what's left or what to decide. No secrets or tokens.
3. Show the user the message and ask for the go, unless this thread is a routine run. Send it with
   `t3_thread_send` and `mode: "queue"`, and give the user the coordinator's link.
4. If that coordinator is missing, offer to start it. On a yes, use `t3_thread_launch` in the
   project with the canonical title and the matching `/coordinator` or `/coordinator <scope>`
   command, followed by a blank line and the summary from step 2. On a routine run, report
   the missing coordinator and stop.

## Overview

A read-only summary across projects, from any thread. It writes nothing.

1. Read project-wide memory at `~/work/coordinator/*/MEMORY.md` and named memory at
   `~/work/coordinator/*/scopes/*/MEMORY.md`. Match by registered workspace root and validate
   the scope against its directory key. Flag and skip entries with conflicting headers.
2. Group coordinators by project. Label each scope and give at most four lines per coordinator:
   the first sentence of Summary and the coordinator's link, threads `running` or `needs you`
   with the Next of each `needs you` row, `you` rows that are `todo` (high priority first), and
   Next checks due within 7 days or overdue.
3. Put projects that need the user first (`needs you`, an overdue check, or a `you` row older
   than a week), then projects with running threads, then the rest.
4. Mark archived coordinators as archived. Flag active memory updated over 30 days ago as stale.
   For a missing coordinator, flag its memory as orphaned and suggest its matching command.
5. End with one line listing T3 projects that have no coordinator memory, from `t3_project_list`,
   skipping archived projects and scratch folders.

Don't start threads, send messages, or change memory from Overview. Point the user to the
matching coordinator, or offer Send.
