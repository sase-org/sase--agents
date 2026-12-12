# Chat History - ace-run (1m5--plan)

- **TIMESTAMP:** 2026-12-12 09:24:16 EST
- **MODEL:** claude/opus
- **AGENT:** 1m5--plan

**Plan:** /home/bryan/.sase/plans/202612/quiet_false_workspace_rescues.md


## Proposed Plan Preview

*Plan submitted for review.*

**Plan file:** `/home/bryan/.sase/plans/202612/quiet_false_workspace_rescues.md`

> # Stop false workspace-rescue notifications
> This plan covers the `^fix-recovered-notifications` task in `~/bob/sase.md`: "Fix
> whatever issue or false positive is causing these frequent notifications!"
> ## Diagnosis
> The notifications are false positives. Nothing was being lost.
> Before an in-place checkout or reset, `preserve_local_commits()` in
> `src/sase/workspace_provider/_rescue_git.py` bundles **every** local ref that is not on
> a remote: all branches, all tags, `refs/sase/recovery/*`, and all stashes. It then sends
> a `workspace-rescue` notification. An in-place checkout does not touch stashes, tags,
> recovery refs, or other branches. They are still there the next time the same pooled

*See full plan file for details.*

## Prompt

#gh:gh_sase-org__sase Can you help me complete the work associated with the ^fix-recovered-notifications
task in the ~/bob/sase.md file? Think this through thoroughly and create a plan using your `/sase_plan` skill. Choose and author the appropriate
tier, validate and revalidate until it passes, then submit it with `sase plan propose` (as the skill instructs)
before making any file changes.
 %m:@xlarge

## Response

I'll start by looking at the task and loading the plan skill.

1,506 rescues in 12 days. I'll break them down by project, cause and payload.

The strict path (`preserve_local_commits`) exploded on Dec 7. Next I'll check what the bundles contain and whether the same refs are being re-bundled.

Clear signal: 1,476 bundles since Dec 7, but only 24 distinct payloads. Next I'll read the commits that introduced this and every caller.

The bundles break down by ref type, but the specific rescue you cited (`home_10`) is the only one with a real `refs/heads/master`. I'll look at that one separately.

The root cause is now clear. Before finalizing a design I'll check the originating epic's intent, any existing beads, docs, and other consumers.

I have what I need. Writing the plan now.

The notifications behind `^fix-recovered-notifications` are false positives: no commits were being lost. I've submitted a medium tale plan to fix them, and it's waiting for your approval. I haven't changed any code yet.

**What's happening:** Two commits on Dec 6, from epic `sase-1wq`, made every workspace preparation save all unpublished refs before checkout. That includes stashes, tags, recovery refs and other branches. Checkout never touches those, so the same ones get saved and announced again each time the workspace is reused.

**Evidence on athena since Dec 7:**
- Workspace preparation wrote about 1,480 rescue bundles, but only 21 of them were distinct. One old stash in the `dev` project was saved 523 times.
- None of those bundles held commits that had actually left their checkout.
- The rescue you linked was the only one holding a branch, with four unpublished commits on `master` in the `home` project. The checkout never moved them, and they were pushed 17 seconds later.

**The fix:**
- **Smaller scope:** preparation saves only what a checkout can move, meaning a detached HEAD, the current branch and the target branch.
- **Notify only on real loss:** it still makes the backup first, then checks whether the commits are still in the checkout. If they are, it deletes the backup and stays silent; if not, or if it can't tell, it keeps the backup and notifies you.
- **Whole-checkout replacement is unchanged:** it still saves everything and always notifies.
- **Readable attachment:** the notification will attach the rescue manifest instead of a directory, which is why your screenshot shows "Could not read file."

**After it lands:**
- The false alerts will continue until you update the global `sase` install and restart the service.
- You can dismiss the current rescue rows.
- The redundant rescue entries delete themselves after 30 days.
- The plan leaves `~/bob/sase.md` alone, so closing the task is up to you.
