---
name: conductor
description: Carry a formed plan through to approved MRs, doing the implement, verify, review, commit, MR, CI and review-thread loop without step-by-step prompting. Use when the user says "conduct", "conductor", "execute the plan", "run the plan", or asks to carry on with a planned task.
---

# Conductor

Take a plan whose items are already decided and drive each item to an approved MR. You are the lead: subagents implement, and you verify, review, and keep the record. The user decides design, scope, and anything posted under their name.

## The plan

Use the plan the user names. Otherwise look, in order, for a task tracker entry with a Todo list that matches the current repo or branch (such as a `workday` task), an active phase in `docs/plans/<slug>/plan.md`, or a plan agreed earlier in the chat. Write progress back to where the plan lives. For a chat plan, offer to record it in the user's tracker first, so a later run can resume it.

Before the first run, list the items as MR-sized slices: their order, which ones stack on which, and how you'll show each one works. Get the user's go once. After that, don't ask whether to continue between steps.

## Each run

Reviews take days, so a run picks up wherever the last one stopped. Start by syncing every item that has an MR. Use `gh` for GitHub and `glab` for GitLab, matching the remote. Check the pipeline, unresolved threads, approvals, and conflicts. Then take the next step for each item in plan order, until every item is waiting on someone else or on a gate.

## Item loop

1. **Preflight.** Look for an existing branch or MR for the item first. Create a worktree from the latest trunk. Find the repo's verification and local-environment skills in `.agents/skills/`, `.claude/skills/`, and `AGENTS.md`.
2. **Implement.** Spawn one subagent per item in its worktree. Give it the item, how it will be checked, and these constraints: make the smallest change that solves the item; add new code beside existing code rather than rewriting it, unless the plan says otherwise; make no unrelated changes; commit locally and don't push. Run independent items in parallel and stacked items in order.
3. **Verify.** Check the subagent's claims yourself. Rerun the tests, type checks, and lint. Use the repo's verification skill for behaviour changes, and the full local stack when a change crosses services. Prove each claim with a run; "should work" isn't verification. Keep each command and its result for the MR's Verification section. If something can't be verified locally, say what's missing and treat it as a gate.
4. **Shrink.** Run `ponytail-review` on the diff and apply the cuts that keep behaviour.
5. **Review.** Run `interrogate` with medium reviewer effort. Check each finding against the code, then:
   - In scope and real: fix it. Amend the commit it belongs to, or add a commit if the fix stands alone.
   - Outside the diff, or a bug that predates it: add a follow-up Todo and don't fix it here.
   - Disputes the plan, the design, or a stated assumption: it's a gate.

   Rerun `interrogate` once if the fixes were more than trivial. Never run more than two rounds.
6. **Commit.** Use Conventional Commits, one per logical change, ordered so they tell the story.
7. **Open the MR** with `opening-a-pr`. Follow the plan's stacking.
8. **Watch CI.** Fix failures the change caused and push with `--force-with-lease`. For runner or infrastructure failures, retry once and note it. Running the conductor counts as the user's request to babysit.
9. **Handle threads.** For a reviewer thread that asks for an in-scope change, make it, verify it, push, and draft a short reply. For a question or disagreement, draft a reply. Skip threads the MR author left as notes for reviewers. Show the drafts; post only the ones the user approves, with their edits.
10. **Record.** After every step that changes state, tick the Todo, append a changelog line with SHAs and MR references, and update the status and next action.

An item is done for the conductor once its MR is approved, its pipeline is green, and no thread needs action. Set the next action to `merge and deploy !<iid>`. When a later sync shows the MR merged, remove its worktree and local branch.

## Gates

Stop and ask, giving the finding, your reading of it, and the options, when:

- the plan needs the user's go;
- a review finding or thread disputes the design or scope;
- something would be posted to the forge beyond pushing your own branches and opening MRs (thread replies, comments on others' MRs, approvals);
- the next step merges, deploys, deletes a remote branch, or touches a shared or production environment;
- a change can't be verified.

Other items keep moving while one waits at a gate.

## Offline

If the forge is unreachable, for example because the VPN is down, keep doing the local steps for every item and queue the forge steps. Say what's queued and run it when the forge answers again.

## Report

End each run with:

1. One line per item: its state, MR link, and what it waits on.
2. Each decision needed, with enough context to decide without rereading the session.
3. Draft thread replies.
4. Follow-ups found.
