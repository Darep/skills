# Coordinator memory

For named scopes, add `Scope: <scope>` above `Coordinator thread`.

```markdown
# <project>

Coordinator memory for <repo path>. Updated <YYYY-MM-DD>.
Coordinator thread: <thread id> <thread link>

## Summary
2 to 5 sentences: what the project is, where it stands, what's next.

## Active outcomes
- <goal and agreed scope, authorization, acceptance checks, dependencies and owner, or link to plan>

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

Keep the index under about 150 lines. Link longer plans and evidence from it.
Fold completed rows older than three months into Decisions. For independent tasks,
a thread row is enough. For shared outcomes keep the combined check, tested revisions
and remaining gaps with the goal until it is met or parked.

- **Who**: `claude` for a worker of any model, `you` for actions only the user can take.
- **Area**: a short name for the part of the project the thread works in (`billing`, `runway`,
  `ci`).
- **Produces**: `decision`, `doc`, or `pr`.
- **Priority**: `high`, `mid`, or `low`. The coordinator proposes it and the user can change it.
- **Status**: `proposed`, `queued` (approved, waiting for a dependency or free slot), `running`, `needs you`,
  `done`, `parked`, or for `you` rows `todo`.
- **Next**: one concrete action, or `waiting on <who/what>`. On a `needs you` row, it's what the
  user has to do. Empty once the row is `done`.
- **Result**: one line. On a pr row, include the PR URL.
- Use `you` rows for actions and Open questions for unknowns.
- If the `workday` skill is installed, offer once per `you` row to track it there too.

## Reconciliation

- Check the current base branch and relevant tracker items, PRs and project Workday files.
  Match by repo and issue/PR URL, including linked tasks and stacked changes. Page through
  the full scope for a backlog audit. Check previously tracked items missing from open lists
  individually. Preserve unchecked follow-ups when a PR lands. A closed PR can be superseded,
  abandoned or still need work. A worker finishing a draft doesn't mean it shipped.
- Use the workday skill when updating authorized tasks. Never infer a founder decision from an agent suggestion.
- In the coordinator thread, reconcile memory in place. Retire obsolete questions, reminders
  and next actions, preserve the reason for superseded decisions in history, and update the
  checked date and source coverage. Preserve unverified items and flag stale or inaccessible
  sources explicitly. Workers and routines send evidence back, never write coordinator memory.
