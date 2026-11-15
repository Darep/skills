---
name: project-plan
description: Use to plan, run, record and close a multi-session engineering project. a plan.md with status, phases, questions, risks and decisions, an append-only log.md, and reproducible evidence for every result. Not for a one-off plan of a single task in chat. Triggers: project plan, docs/plans, plan.md, "start a project plan", "log this", "where are we", PoC plan, phases, exit criteria, open questions, decisions, handoff, close the project, project is done.
---

# Project plan

A project plan lets any agent or person resume a project from two small
files: `plan.md` says what is true now, `log.md` says what happened. Each
project gets its own folder in the repository, committed with the code:

```
docs/plans/<slug>/plan.md       Status, Next, Now, Goal, Phases, Open, Decisions, Outcome
docs/plans/<slug>/log.md        append-only history, newest last
docs/plans/<slug>/results/      optional: YYYY-MM-DD-<topic>.md when evidence is too long for a log entry
docs/design/<topic>.md          design that outlives the project, shared by all plans
```

Do not add other files or sections to a plan.

`bin/project-plan` (next to this file) is one Python file with no
dependencies; it can be copied into a repository's tools for CI.

- `init SLUG --title "..."`: create `docs/plans/SLUG/` and print rules to
  add to the repository's `AGENTS.md`.
- `next [KIND...] [--dir DIR]`: print the next free IDs.
- `check [DIR] [--base REV] [--strict]`: check one plan, or every one in
  `docs/plans/`: formats, size budgets and closing rules, and that since
  `REV` (default `HEAD`) the log was only appended to, no S, X or D item
  was deleted, no ID was reused, and every removed Q or R is explained in
  the new log text. Fix every error.

## Rules

1. **Resume from `plan.md`.** Read it first, starting with "Next"; read
   `log.md` only if "Now" does not answer your question.
2. **One place per fact.** Refer to items by ID; never copy text.
3. **Current truth vs history.** Edit `plan.md` in place; history goes
   only in the log. Never edit a log entry; append a correction.
4. **Humans decide.** You add Q items with options and a recommendation.
   Write a D item, or set a phase `done`, only on the user's explicit word.
5. **Evidence.** Every result names the exact command that reproduces it.
6. **Small.** `plan.md` at most 200 lines, "Now" 15, a log entry 15.
   Move longer detail to `docs/design/` or `results/` and link it.

## Formats (`plan.md`)

- `Status: planning|running|paused|closed ...` on its own line, then
  `Next: ...`: one concrete action, or `waiting on <who or what>`. It is
  usually the first unticked task of the active phase; override it when
  that task is blocked or something else must come first. Keep it current;
  empty when closed.
- Goal: `- S1: ...` success criteria and `- X1: ...` stop criteria. Retire
  one by appending `(dropped: reason)`.
- Phases: `### Phase 1: <title> (todo|active|review|done|dropped)`, tasks
  as `- [ ]`, then `Exit:` naming the S criteria and the command that
  shows they hold. A task that won't be done ends `(dropped: reason)` or
  `(moved: link)`.
- Open: `- Q1: question. Options: ... Recommend: ...` and
  `- R1: risk; mitigation`. When one is resolved, delete the line and say
  how in the log (decided as D2, dropped, accepted, moved to a tracker).
- Decisions: `- D1 2026-11-09 (who, Q1): the decision, in one sentence.`
  Never delete; append `(superseded by D4)`.
- IDs are never reused: take them from `project-plan next`.

Log entry:

```
## 2026-11-09: Phase 1 spike in review

Who: agent (tool, session) or person.
- What was done: commands, branches, MR links.
- Results with numbers and the command; long output in results/.
- Items raised, resolved or decided; plan changes and why.
```

Results file: `## Verdict` (one paragraph against the exit or question),
`## Reproduce` (versions, commit SHAs, exact commands), `## Results`. Raw
data goes in `results/<same name>/`, sanitised of host names, addresses
and account names.

## Session

1. Start: read `local.md` next to this file if it exists, then `plan.md`,
   then the project's `AGENTS.md`.
2. While working, keep `plan.md` current: tick tasks, add Q and R items,
   edit the phases. When a phase's exit is met, record the evidence, set
   it to `review` and ask the user.
3. End, or when stopping unfinished: update "Next", rewrite "Now",
   append one log entry for the session, run `project-plan check`, and commit if `AGENTS.md`
   says so.

## Starting and closing

Start: research, then draft the Goal, out of scope and phases (Phase 0 is
tooling and environment), raising Q and R items. Set `running` only after
the user agrees with the plan. For feature work, phases are shippable
increments, and exits include merged MRs and tests in CI.

Close: write "Outcome" (result against each S, deliverables,
recommendations), resolve every Open item and unticked task, tear down
environments and log it, then set `Status: closed YYYY-MM-DD` and clear
"Next".
`project-plan check` must pass.

## Local conventions and safety

`local.md` next to this file (gitignored, shaped like `local.md.example`)
holds one person's extra steps, such as tracker or reminder hooks. Follow
it in their sessions; nothing from it goes into the plan. Committed files
must work for anyone: no personal host names, addresses, account names or
credential paths. Never commit or print secrets.
