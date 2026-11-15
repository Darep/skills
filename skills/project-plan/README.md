# project-plan

An agent skill for running a project that takes more than one session,
such as a proof of concept or a larger feature, together with coding
agents. The project's plan, decisions and evidence live in the repository
in `docs/plans/<slug>/`, as two small Markdown files that any agent or
person can pick up from. A one-file CLI checks the rules.

## Why it exists

Coding agents remember nothing between sessions. On a project that runs
for weeks, the plan, the decisions and the evidence have to live in files
that the next session can read quickly and trust. Without rules, those
files go wrong in the ways listed below. Each rule in this skill exists to
stop one of them.

- **The next session doesn't know where things stand.** A fresh agent
  re-reads code, git history and old chats to work out the state, and
  gets parts of it wrong. Here, `plan.md` opens with a one-line `Next:`
  and a short "Now" section, and the agent rewrites both at the end of
  every session. The next agent, or you after a week away, reads twenty
  lines and carries on.
- **Notes bloat until nobody reads them.** Agents append sections, copy
  text between files and add "updated on" notes. A month in, the notes
  cost thousands of tokens to read and contradict each other. Here every
  fact has one place and an ID. `plan.md` holds only what is true now,
  and history goes only in the log. `check` warns when a file grows past
  its size budget.
- **Agents decide things on their own.** An agent picks a design or
  declares a phase finished without asking, and nobody notices until
  review. Here agents only raise questions, with options and a
  recommendation. The agent records a decision only when a person makes
  it, with who decided and when, and marks a phase `done` only on their
  word.
- **Results can't be trusted later.** "It works" or "it's 30% faster" is
  worthless a month later, when nobody knows what was run. Here every
  result names the exact command that reproduces it, and each phase
  closes against exit criteria tied to measurable success criteria.
- **History gets rewritten.** An agent tidies the log or deletes an
  inconvenient decision. Here `log.md` is append-only, and `check`
  compares each change against git. It fails if old log text changed, a
  decision was deleted or an ID was reused. A question or risk can only
  leave the plan if the new log entry says how it was resolved. In CI,
  `check` runs on every merge request.
- **Nobody closes the project.** Work stops with open questions,
  environments still running and no record of the result. Here closing
  means writing the outcome against each success criterion and settling
  every open item and task. `check` fails until that is done.
- **Team decisions stay in personal notes.** Decisions about a schema or
  a rollout order sit in one person's notes or one agent's chat, where
  the team can't see them. Here the plan lives in the repository next to
  the code, and people review it in the same merge requests as the code.
  Design that outlives the project goes to `docs/design/`.

## Why it is this small

project-plan is a smaller version of aakso's
[workbook-skill](https://git.services.upcloud.com/aakso/workbook-skill),
which solves the same problems with five files per project, a generated
index and about 3,000 tokens of instructions. Agents load the
instructions in every session and pay for each piece of bookkeeping in
output tokens, so the cost adds up over a long project. This version
keeps the rules and drops most of the bookkeeping:

- It has two files instead of five. `plan.md` holds the status, phases,
  open items and decisions, and `log.md` holds the history.
- Each item is one line, such as `- Q3: ...` or
  `- D2 2026-11-09 (Alice, Q3): ...`, instead of a section of its own.
- The agent deletes resolved questions and risks from the plan and says
  in the log how they were resolved, so the plan only lists what is still
  open.
- There is no generated index. At the end of a session, the agent updates
  "Next" and "Now", appends one log entry and runs `check`.
- The instructions are about 1,400 tokens.

## What a plan looks like

```
docs/plans/<slug>/plan.md       Status, Next, Now, Goal, Phases, Open, Decisions, Outcome
docs/plans/<slug>/log.md        append-only history, newest last
docs/plans/<slug>/results/      evidence too long for a log entry
docs/design/<topic>.md          design that outlives the project, shared by all plans
```

An excerpt of a `plan.md`:

```markdown
# Endpoint PoC

Status: running, phase 1 since 2026-11-10.
Next: waiting on Joni's review of !723

## Goal

- S1: p95 latency under 50 ms at 200 requests per second, shown by `tests/load.sh`.
- X1: if S1 fails twice after tuning, stop and propose the queue design.

## Phases

### Phase 1: spike (active)

- [x] Endpoint behind a flag
- [ ] Load test against the test cluster

Exit: S1 holds, shown by `tests/load.sh`.

## Open

- Q3: Who may call the endpoint? Options: gateway only; any service. Recommend: gateway only.
- R1: The test cluster may be recycled; mitigation: scripted setup.

## Decisions

- D1 2026-11-09 (Alice, plan review): Run the PoC on the shared test cluster.
```

## Using it

Ask your agent to "start a project plan" for something. The agent
researches, drafts the goal and phases, and asks you to review them
before any work starts. In later sessions it reads `plan.md` first and
keeps it current.

`bin/project-plan` is one Python 3 file with no dependencies:

- `project-plan init <slug> --title "..."` creates `docs/plans/<slug>/`
  and prints a short section to add to the repository's `AGENTS.md`, so
  agents without the skill follow the same rules.
- `project-plan next [Q D ...]` prints the next free IDs.
- `project-plan check` checks every plan in `docs/plans/`. To run it in
  CI, copy the file into the repository's tools and run
  `project-plan check --base "$(git merge-base origin/main HEAD)" --strict`.

Personal steps, such as updating your own task tracker at the end of a
session, go in a gitignored `local.md` next to `SKILL.md`. See
`local.md.example` for its shape. Nothing from it ends up in the plan.

## When not to use it

- **A task that fits in one session.** Use the agent's plan mode, or a
  quick plan in chat.
- **Tracking your own day across repositories.** Use a personal task
  ledger, such as the workday skill. When a task starts collecting
  decisions or evidence that other people need, start a project plan for
  it in the repository and link to it from the task.
