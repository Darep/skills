# PR work

Follow these steps in the implementation worktree.

## Plan before editing

Start implementing when both the fix and its scope are clear. When the approach is uncertain
or the change may alter behavior beyond the request, start with a read-only pass in the same
pr thread. Trace the current behavior through its callers, and record the smallest viable
fix, what it would change, what's out of scope, and how to verify it through the normal entry
point.

If a choice about existing behavior or scope is still unresolved—or the change touches a
one-way-door or human-required path listed in `COORDINATOR.md`—ask the user in the pr
thread before editing. State the options and recommend one. Record the answer in the
thread's Scope and update Done when to match. Proceed directly when planning leaves no
scope decision for the user, or once the user answers. Ask again only if new evidence
requires a decision that would change the agreed scope.

## Review loop

A pr thread verifies and reviews its own change before opening the PR, in up to three rounds,
unless the instructions set another limit or exempt a kind of change. Before round 1, verify the
changes against Done when—including the repo's verification skill (e.g. `.agents/skills/verify-*`)
when one exists—and commit so the branch diff includes them. Report any check or required review
you cannot complete as a blocker. Open the PR from the commit that passed both verification and
review. Each round:

1. Run the `interrogate` skill on the branch's diff against the base branch. Use the brief's Task,
   Why, and Scope, including any decisions from planning, as the intent. From round 2 on, add the
   earlier rounds' findings and what was done with each, and ask reviewers not to raise a
   declined finding again unless they bring new evidence.
2. Triage every Act on and Consider finding as `fix` or `decline`, with a one-line reason. Fix
   real problems in this change's scope: correctness, security, data loss, broken contracts, and
   maintainability that would block a real PR. Decline findings that are speculative, outside
   the scope, a matter of taste, already handled, or in conflict with the instructions or repo
   rules. Report real pre-existing problems outside the agreed scope as follow-ups. Apply any
   review standards the instructions give. Decline an Act on finding only with a concrete reason.
3. No `fix` findings: if anything changed since the last Done when run, re-verify the reviewed
   commit (handling any in-scope defect like a `fix` finding). Once green, open the PR (see
   "Opening the PR").
4. `fix` findings before the last round: fix them, commit, rerun Done when, and start the next
   round.
5. `fix` findings in the last round: stop the review loop and don't open the PR. Push the
   branch and report `Result: rethink needed` with the open findings and what you'd reconsider.

## Opening the PR

Before opening or updating the PR, fetch the base branch and check for drift or merge conflicts;
if you rebase onto the updated base, rerun Done when on the resulting commit. Follow the
`opening-a-pr` skill for the forge (`gh` or `glab`), commits, title, body, and readiness: it opens
PRs ready. If the instructions say to open drafts, open a draft and leave marking it ready to the
user. The review loop already covers its `interrogate` step.
