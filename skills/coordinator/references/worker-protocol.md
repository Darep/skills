# T3 workers

## Dispatch and follow-up

Reuse a finished or parked decision or doc thread with `t3_thread_send` when its context
helps. Reuse an implementation worker only for the same active branch. Use a fresh
reviewer for independent review.

Start new workers asynchronously with `delegate_task`, titled `<area>: <what>`.
Use `research` for decisions and docs, `implementation` for code, and
`isolation: "worktree"` for anything editing repo files. Specify the intended base
and PR target. Worktrees start at the parent commit. Have the worker check for
unrelated commits and report a wrong base before editing. For dependent branches,
identify the exact prerequisite commit or wait for it to land.

Give each worker a self-contained brief. Include the project, repo, scope and remit,
absolute paths to the applicable project instructions and scope memory, and the repo
rules to read in its checkout. Give the goal, known decisions, boundaries, dependencies,
deliverable and acceptance check. Supply the library destination for docs. For code,
include publishing limits, the absolute installed path of [PR work](pr-work.md) and
permission to start the reviewers it requires. A follow-up can refer to unchanged context.

Ask for a concise result with the artifact link, evidence and any material assumptions,
blockers or suggested memory changes. For PRs require the tested revision, scope decisions,
review depth, findings and dispositions. Workers never write coordinator memory.

Record each link and running state. End the turn after dispatching the ready batch.
T3 delivers reports asynchronously. Don't poll or consume completion reports early.

## Blockers

Tell workers to use the host's question tool when it can keep them waiting, or to
report `needs user` with the question and a recommendation otherwise.

When checking active work, match relevant running rows by link with `t3_thread_list`
(`projectId`, `includeSubagents: true`, page as needed). Use `t3_pending_request`
with `action: "list"` and the worker's `threadId` to check for questions.

Mark a blocked worker `needs you` and link to it. For a live question, direct the user
to answer there. For a stopped worker, collect the answer here and resume it with
`t3_thread_send`. On `rethink needed`, present the unresolved findings and recommend
a new approach, smaller scope or parking the work. Wait for the user's decision.
