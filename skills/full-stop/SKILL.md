---
name: full-stop
description: On explicit request, finish a change and take its GitHub PR or GitLab MR through CI and review. Leave the merge to the user.
disable-model-invocation: true
---

# Full Stop

Run only when the user invokes this workflow. Ignore “full stop” used for emphasis.
You may commit, rebase and push this task's branch, open the PR and babysit it.
Respect any narrower limits the user sets.

**Never merge the PR, delegate merging, enable auto-merge, enter a merge
queue or push to the base branch.** For this task's own PR, disable existing
auto-merge and remove it from any merge queue before starting and before
each push. If you can't confirm manual control, stop and say why.

1. **Finish the change.** Check for an existing task branch and PR first.
   Use the PR's source branch or create a task branch off the intended base.
   Make the smallest change that solves the task. Keep unrelated changes out.
2. **Prove it.** Verify the behavior with a before/after reproduction,
   focused checks or a run of the affected UI. Keep permanent tests only
   when they meet the repo's testing bar.
3. **Publish.** Follow [opening-a-pr](../opening-a-pr/SKILL.md). Rebase onto
   the latest intended base and recheck the result. Use `--force-with-lease`
   only on your own task branch against the remote head you verified. Update
   the existing PR or open one ready for review. Preserve existing drafts.
   Answer questions about the diff without changing the PR's draft status.
4. **Follow through.** This invocation includes [babysit-pr](../babysit-pr/SKILL.md).
   Read that file directly and follow it for each PR through handoff, even
   when automatic skill selection is disabled. Include the verification
   evidence and any remaining risks in the handoff.
