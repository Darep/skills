---
name: no-comments
description: "Use on request to remove unnecessary code comments from a diff or named files. Spawn Comment Sicko, fix accepted findings, and offer encodings for claimed constraints."
disable-model-invocation: true
---

# No comments

Spawn Comment Sicko. Act on accepted findings.

Defer to Comment Sicko's fresh perspective.

## Scope

Use the caller's files or diff. Otherwise use the current diff against the base branch, default `main`, including the working tree.

## Steps

1. Record the starting diff and the contents of any untracked files in scope so you can identify the reviewer's edits. Use the host's subagent tool to spawn a general-purpose subagent with the full [Comment Sicko prompt](agents/comment-sicko.md) and the resolved scope. Keep its work limited to the review and comment edits.
2. Inspect its report and diff. Reject application-code edits, scope escapes, exception-protected deletions, misstated `MUST KILL` reasons, and flags that treat kept intentional code as guilty. Reshape flags on our-code surprises stay actionable. Do not restore those comments. A keep survives only with proof it qualifies for an exception. Audit missed scoped lint and TypeScript suppressions. Correctness or safety suppressions stay actionable `MUST KILL`s. Restore deletions only with exact exceptions and scoped proof. Before accepting thin `IMPORTANT` or `do not remove` kills or keeps, trace the symbol and verify the claim on a live path. If a kill is ambiguous, do not restore. If a keep is refuted or still ambiguous, delete it. If you reject the report, undo only the reviewer's edits and rerun once with the failure named. If the second report fails, undo the reviewer's edits, report the remaining work, and stop.
3. Fix trivial accepted flags directly by deleting a dead path, dropping a parameter, or using the real API. If any fix needs a design, sketch the smallest change that makes the behavior clear from the code before implementing it.
4. Implement the smallest root-cause fix in scope. Remove every named workaround. If the root cause is out of scope, make the smallest in-scope fix and report the rest open. Never bolt on symptom guards.
5. Constraint comments say `do not remove`, `do not change wording`, or `talk to X before changing`. Leave keeps about things we cannot change. Offer the cheapest in-scope type, runtime, test, or CI lint. Wait for interactive approval. Unattended and eval require caller pre-approval. If approved, encode the constraint as part of the cleanup. Otherwise, report the deleted comment's constraint as open and sketch any out-of-scope work.
6. Report the deletion count and any restored comments, reruns, design sketch, fixes, encoding offers, encodings, unenforced constraints, and other open work.
