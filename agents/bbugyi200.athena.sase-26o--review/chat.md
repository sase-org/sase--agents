# Chat History - ace-run (sase-26o--review)

- **TIMESTAMP:** 2026-12-28 11:54:27 EST
- **MODEL:** claude/opus
- **AGENT:** sase-26o--review

**Plan:** /home/bryan/.sase/plans/202612/stray_remote_ref_workspace.md


## Proposed Plan Preview

*Plan submitted for review.*

**Plan file:** `/home/bryan/.sase/plans/202612/stray_remote_ref_workspace.md`

> - **BEAD:** sase-26o
> # Stop one stray Git ref from failing every agent in a workspace
> ## What went wrong
> On 2026-12-28 at 11:21 on athena, `sase-260.1.4` and `sase-252.1.8.1.4` failed before
> their models started. Both were assigned the same workspace and logged this error.
> ```
> verified preservation failed: remote-tracking refs have no matching configured remote: refs/remotes/pr/327
> ```
> An agent fetched PR 327 into that ref on Dec 26. No remote is named `pr`. A clean
> checkout skips capture, so the problem surfaced only after a reset left three untracked

*See full plan file for details.*

## Prompt

%model:codex/gpt-6.3-astra
#fork:sase-26o
Review the implementation plan for task bead sase-26o, improve it only where you are highly confident, and then propose it. You are the reviewer Bryan asked for, so do not hand the plan to anyone else, do not implement it, and do not close sase-26o.

The plan is `sase_plan_stray_remote_ref_workspace.md` in the root of this workspace. It is a valid tale of size medium, and git ignores it on purpose.

Bryan's request, from the bead: fix the failing agents on athena, namely sase-260.1.4 and sase-252.1.8.1.4.

What the previous turn established:
- Both failed on 2026-12-28 at 11:21 while preparing workspace 13, with "verified preservation failed: remote-tracking refs have no matching configured remote: refs/remotes/pr/327". Logs: ~/.sase/workflows/202612/gh_sase-org__sase_ace-run-261228_104558.txt and gh_sase-org__sase_ace-run-261228_080014.txt in the same folder.
- That ref's reflog shows an agent created it on Dec 26 with git fetch. Of the 32 sase workspaces, only this one had a ref outside its configured remotes.
- In a throwaway repo, snapshot_git_repo succeeded with only a stray ref (nothing to save) and with only an untracked file. With both it raised the same error.
- With git 2.47.3, rev-list with --not --remotes=origin ignored a stray ref and did match an origin branch with a slash in its name.
- The saved patch for sase-260.1.4 passes git apply --check on 3bf7d2135b when Justfile and .env are excluded.
- An earlier sase-260.1.4 failure at 10:38 has a different cause. It is filed as sase-26p, so keep it out of this plan.
- No test or code from the plan has been written or run yet.

Files worth reading:
- src/sase/workspace_provider: _snapshot_capture_payload_objects.py, _snapshot_restore.py, slot_refusal.py
- src/sase/axe: runner_workspace_prepare.py, runner_workspace_heal.py, runner_workspace_reclone.py, runner_workspace_protection.py, runner_workspace_errors.py
- src/sase/running_field/_claim.py
- the tests the plan names

What to do:
1. Use your /sase_plan skill and check the plan against the code. Look hardest at these points: whether counting only configured remotes as published can ever leave a needed commit out of a snapshot; whether prepare_workspace_with_reclone is the right single place to record a refusal, and whether the project name it records matches what the allocator looks up; whether a temporary snapshot failure could take healthy workspaces out of rotation; and whether step 3, the note on sase-260.1.4, is still useful given that bead's state now.
2. Edit the plan only for improvements you have high confidence in. If you find none, leave it unchanged. Prefer removing words to adding rules, keep it one tale in plain language, and never mention a workspace directory in it.
3. Run sase plan validate on the file until it passes.
4. Use your /sase_var skill to set grill_notes to a JSON list of one-line strings, each saying what you changed and why. Use [] if you changed nothing. For example: sase var set grill_notes --json --value '["Dropped X because Y"]'
5. Propose the plan with sase plan propose sase_plan_stray_remote_ref_workspace.md, then finish through /sase_final.

## Response

I’ll use `/sase_plan` and `/sase_memory_read` to check the plan against the snapshot and allocation code, then check the recovery bead’s current state. I’ll keep edits to the plan, record the reasons with `/sase_var`, and finish through `/sase_final` after proposing it.

I found two gaps in the refusal step. The wrapper catches only the first preparation attempt, and the cleanup helper turns every snapshot error into the same message. As written, a temporary disk error could leave a healthy workspace sidelined indefinitely. I’ll check how to narrow that behavior while preserving the existing safeguards.

`sase-260.1.4` is still in progress. Its notes say the first run finished testing but made no commit, and they don’t mention the saved patch. I’ll use `/sase_agents_status` to check the relaunch before deciding whether to keep the recovery note.

The relaunch was still queued, so the recovery note could save work. I’ll keep it conditional and correct the patch instructions to name both exclusions. I also verified that if a ref moves between Git’s two reads, the pack can omit `HEAD` while the manifest names only its parent. Using the same captured commit IDs for both reads closes that gap.

The revised plan keeps one medium tale. It covers both preparation attempts and the snapshot taken before re-creation, uses the allocator’s project key, and puts the new regression cases where pytest will collect them. I’ll recheck the phase status, then validate and propose the plan.

Reviewed and proposed the revised `sase-26o` plan. **Validation passed with zero warnings.** It remains one medium tale.

The revisions protect unpublished commits, prevent temporary snapshot failures from sidelining healthy workspaces, and cover both preparation attempts. I retained the conditional recovery note because `sase-260.1.4` was still queued.

All review changes and reasons are recorded in `grill_notes`. No implementation was performed, and `sase-26o` remains open pending approval.
