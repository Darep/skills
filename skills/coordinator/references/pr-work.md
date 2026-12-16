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

## Verification and review

Use the project's review requirements where specified. Otherwise choose by risk, escalating
if the actual diff has wider consequences than expected.

| Change | Verification | Review |
| --- | --- | --- |
| Low-risk docs or trivial correction | Relevant checks | Self-review the diff |
| Small, isolated behavior change | Focused tests and static checks | One independent reviewer |
| Normal implementation | Full relevant verification | Full review loop |
| High-risk or cross-cutting change | Full verification and integration checks | Full review loop |

Verify Done when through the normal entry point, using the repo's verification skill when
available. Commit and review the diff against the intended base. Give reviewers the task, scope
decisions and acceptance checks. For an independent review, ask one fresh reviewer to check
the diff and report findings with evidence. For the full loop, run `interrogate` each round.

## Resolving findings

1. Triage each finding as `fix` or `decline` with a concrete reason, including all Act on
   and Consider findings. Fix in-scope defects. Report pre-existing issues separately.
2. Commit fixes and rerun affected checks and Done when. A purely mechanical correction
   proven by automation needs only a self-check of the correction. Escalate substantive
   changes after independent review to the full loop. Reassess risk after self-review.
3. In the full loop, repeat after substantive fixes, including earlier findings and dispositions.
   Ask for new evidence before reopening a decline. Allow up to three rounds unless the
   project sets another limit. If a substantive fix is still needed at the limit, stop, push
   the branch if permitted and report `rethink needed` with the open findings. Leave the PR unopened.

Report unavailable checks or reviews as blockers. Open a PR only for the verified, reviewed commit.

## Opening the PR

Before opening or updating a PR, fetch the base branch and check for drift or conflicts.
After a rebase, rerun Done when and review any changed behavior. Follow `opening-a-pr` for
commits, title, body and publishing. Open ready unless the user or project requests a draft.
Leave marking a draft ready to the user.
