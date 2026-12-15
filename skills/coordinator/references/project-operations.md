# Project operations

## Becoming the coordinator

When this thread starts coordinating, on a first run or when taking over, use the memory and
title for the selected scope (see "The project" in [SKILL.md](../SKILL.md)).

1. Rename this thread to the scope's title (`t3_thread_update`, `action: "rename"`) and pin
   it (`t3_thread_organize`, `action: "pin"`). Look up its exact title with `t3_thread_list`
   (`titleContains`) and write the id and link to memory.
2. If the scope has no memory, initialize `MEMORY.md` and `library/` in its directory. Use the memory
   template below. For a named scope, seed Summary from the user's remit and relevant project context.
   For the project-wide coordinator, seed `MEMORY.md` from the README, `AGENTS.md`/`CLAUDE.md`,
   `COORDINATOR.md`, the last ~20 commits (scoped to owned paths on large repos), open PRs
   (filtered to `@me` and review requests on active shared repos), and open workday tasks for this
   repo if the `workday` skill is installed.
3. Check routines with `list_scheduled_tasks` for the project, and reconcile this coordinator's
   routines with its memory (see [Routines](#routines)).
4. On the project-wide coordinator's first run only, if solo founder mode is enabled, start with
   the [founder briefing](solo-founder.md) and propose exploration only if needed. Otherwise
   start one thread right away: area `explore`,
   produces `doc`,
   task "Explore the repository (or its owned scope if defined) without changing anything. Write
   what it is, how it's built and checked, what looks wrong or unfinished, and three to five
   proposed next threads, each with area, produces, task, and done-when." Its proposed threads
   become proposals when it reports.
5. For the project-wide coordinator, if neither repo-root `COORDINATOR.md` nor
   `~/work/coordinator/<project>/COORDINATOR.md` exists, propose one from what you learned,
   covering the topics under "The project" in [SKILL.md](../SKILL.md) (suggesting the untracked
   path under `~/work/coordinator/<project>/` on shared repos where root instructions shouldn't be
   committed). Write it only after the user agrees.
6. Reply with the Summary, the open questions, and any setup recommendations (instructions,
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

Routines run as their own threads in the project, then report to the coordinator when there is
something new. Reconcile routines by their scope, using the task id in memory when recorded;
routines with no scope belong to the project-wide coordinator.

1. For [solo founder routines](solo-founder.md), use the same scheduling and approval process.
   A due morning, planning or review brief counts as a change even with no repository activity.
   Check the date and last delivered period to suppress duplicate runs. Alerts remain silent
   without a new actionable signal. Check dates and prior alerts even if the forge is quiet.
   Check existing task IDs before adding a schedule. Update existing matches in place.
   Verify the time zone, weekdays and next run after saving.
   Propose it like a thread: name, schedule, and what each run does. Wait for the user's go.
2. Create it with `schedule_task`: the project's `projectId`, `bindToCurrentThread: false`,
   `freshSession: true`, a `title` of `<project>: <name>` (or `<project>: [<scope>] <name>`
   for a named scope), and `fixed_time` with `timeOfDay` and `weekdays` for calendar schedules.
   Start every routine with a cheap deterministic gate (such as a scoped `git log` or `gh`/`glab`
   query since the last run) and stay silent on no-op runs so idle schedules don't wake the
   coordinator. Write the prompt so it stands alone: `Routine "<name>" for <project>.` (add
   `Coordinator scope: <scope>.` for a named scope) `Read <COORDINATOR.md path> and <this
   coordinator's MEMORY.md path>. First run <deterministic gate>; if nothing changed, stop
   without messaging the coordinator. Otherwise <what to check>, then use the coordinator skill's
   Send mode to send the <project-wide | <scope>> coordinator your result in at most three
   sentences or the requested founder brief with evidence links.`
3. Record it in memory's Routines with the scheduled task id.
4. To change or pause a routine, call `schedule_task` with its `scheduledTaskId` (`enabled: false`
   pauses it). Delete one only when the user asks.

### Suggested routines

Good defaults to propose during setup when they fit the repo (scope checks to `COORDINATOR.md`'s
owned paths, team labels, or `@me` on large shared repos):

- **Verification upkeep** (weekly, for repos with a `verify-*` skill): gate on commits touching
  relevant paths since the last run; run `/maintain-verification-skill` in its own worktree/branch,
  open at most one PR of proven harness or map fixes, and send the coordinator any product
  regressions it finds.
- **Gardening buffer** (weekly): scan recent churn in owned paths for recurring anti-patterns or
  tech debt and append findings to `<this coordinator's library path>/gardening.md` instead of
  proposing one-off PRs; stop silently until a pattern repeats enough to warrant a structural fix.
- **PR & CI watch** (weekdays morning, for repos using PRs and CI): inspect open PRs tracked in
  `MEMORY.md` plus unlinked PRs authored by or requesting review from `@me` via `gh`/`glab` for
  failed checks, merge conflicts, new unresolved review comments, or merges/closes; check recent
  base-branch CI status before blaming a branch for an upstream outage or known flake.
- **Friction / retro miner** (biweekly, once running ~5+ worker threads a month): read worker
  threads finished since the last run (`t3_thread_list` / `t3_thread_read`), focusing on
  `rethink needed`, `needs you`, and overruled review findings; append recurring failure modes to
  `<this coordinator's library path>/friction.md` and propose 1–3 fixes, preferring lint rules,
  type checks, or test/harness guardrails over prose in `COORDINATOR.md`.
- **Test-quality sweep** (weekly or biweekly, for repos with active test churn): inspect tests
  added or changed in owned-scope commits merged since the last run for mock-testing, weak
  assertions, and untested behavior (using `audit-tests` criteria), and buffer findings in
  `<this coordinator's library path>/test-gaps.md` instead of opening one-off PRs.
- **External inbox triage** (daily or weekdays, for repos with external trackers or dependency
  churn): poll new issues, tickets, error reports, or dependency PRs assigned to `@me`, mentioning
  `@me`, or matching owned labels/components since the last run; cluster related items,
  cross-check `MEMORY.md` for overlap, and send a short digest.
- **Upstream / contract watch** (daily or twice weekly, for large or monorepo setups): check
  merged commits outside owned paths that touch watched shared libraries, schemas, feature flags,
  or CI/build templates listed in `COORDINATOR.md`; stop silently when untouched, otherwise send a
  short heads-up.

## Fresh start

Because memory is the handoff, the coordinator can start over at any time. When its conversation
has been compacted more than once, or the user says it's gotten slow or confused, bring memory up
to date and tell the user to restart it: from any thread, `t3_thread_send` to the coordinator
with `freshContext: true` and the message `/coordinator` or `/coordinator <scope>`.

## Finding the coordinator

1. Read `Coordinator thread` from the selected scope's `MEMORY.md`.
2. If memory has no id or `t3_thread_send` fails, look up the scope's exact title with
   `t3_thread_list` (`projectId`, `titleContains`, no `parentThreadId`).

## Sending work to the coordinator

In Send mode, from any thread in the project:

1. Find the named coordinator (for example, "send this to the triage coordinator"). An
   unqualified handoff goes to the project-wide coordinator.
2. Write the message: `[from thread <this thread's link>]`, then at most three plain sentences on
   what the work is, where it stands, and what's left or what to decide. No secrets or tokens.
   Founder routines may include the required brief and evidence links.
3. Send it with `t3_thread_send` and `mode: "queue"`. For a user handoff, reply with the sent
   summary and coordinator's link. A scheduled worker stops after successful delivery.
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
4. Flag memory updated over 30 days ago as stale, and suggest the coordinator's matching
   `/coordinator` command if `Coordinator thread` is missing.
5. End with one line listing T3 projects that have no coordinator memory, from `t3_project_list`,
   skipping archived projects and scratch folders.

Don't start threads, send messages, or change memory from Overview. Point the user to the
project's coordinator, or offer Send.
