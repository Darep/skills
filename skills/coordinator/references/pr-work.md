# PR work

Work only in your assigned worktree and branch. Check the intended base before editing.
Report unrelated parent commits or a wrong base to the coordinator. Respect the user's
limits on committing, pushing and opening PRs throughout. Never merge, force push or
push to the base branch.

## Plan before editing

Start implementing when both the fix and its scope are clear. When the approach is uncertain
or the change may alter behavior beyond the request, start with a read-only pass in the same
pr thread. Trace the current behavior through its callers, and record the smallest viable
fix, what it would change, what's out of scope, and how to verify it through the normal entry
point.

If a choice about existing behavior or scope is still unresolved—or the change touches a
one-way-door or human-required path listed in `COORDINATOR.md`—ask the user in the pr
thread before editing. State the options and recommend one. Record the answer in the
thread and update its acceptance checks. Proceed directly when planning leaves no
scope decision for the user, or once the user answers. Ask again only if new evidence
requires a decision that would change the agreed scope.

## Verification and review

Verify the agreed acceptance checks against the actual change, using the repo's
verification skill when available. Follow project review requirements. Otherwise
self-review low-risk mechanical edits, get an independent review for isolated
behavior changes and use the full loop for substantial or high-risk work. Reassess
if the diff grows or touches shared contracts.

Before publishing, commit the change and review the diff against the intended base.
Give reviewers the goal, scope decisions and acceptance checks. In the full loop,
run `interrogate` each round. Record a fix or decline for each Act on and Consider finding.
Fix in-scope defects, give concrete reasons for declines and flag unrelated issues
separately. Report unavailable required checks or reviews as blockers.

Rerun affected checks after fixes and update the commit when permitted. Repeat review for substantive changes,
including earlier findings and dispositions so reviewers reopen declines only with
new evidence. A mechanical correction conclusively verified by automation needs only
a self-check. Stop after three rounds unless the project specifies another limit.
If substantive fixes remain at the limit, leave the PR unopened, push only if
permitted and report `rethink needed` with open findings and what to reconsider.

## Opening the PR

Before opening or updating a PR, fetch the base and check drift and conflicts.
After rebasing, repeat verification and review any changed behavior.
Publish only the verified and reviewed revision. Follow `opening-a-pr` for commits,
title, body and publishing. Open ready unless the user or project requests a draft.
Leave marking a draft ready to the user.
