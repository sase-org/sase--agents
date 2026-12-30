# Chat History - ace-run (sase-297--review)

- **TIMESTAMP:** 2026-12-30 09:53:36 EST
- **MODEL:** claude/opus
- **AGENT:** sase-297--review

**Plan:** /home/bryan/.sase/plans/202612/resilient_bead_work.md


## Proposed Plan Preview

*Plan submitted for review.*

**Plan file:** `/home/bryan/.sase/plans/202612/resilient_bead_work.md`

> - **BEAD:** sase-297
> # Keep one stuck agent from stopping `sase bead work`
> ## What happened
> `sase bead work bob-cli-1ax.1 -Y` on apollo ended with
> `cleanup target 'bob-cli-1ax.1.2--mon-2' … did not report a verified stop (error)` and
> started nothing. I ran the cleanup's own checks on apollo without changing anything, and
> this is the cause:
> 1. The `just check` monitor of phase `.2` was stopped (exit -9) while workspace #10 held
>    at least 30 uncommitted files. SASE pinned the workspace claim to protect them
>    (`policy_reason: session_owned_dirt`). That part is right.

*See full plan file for details.*

## Prompt

%model:codex/gpt-6.3-astra
%macros_enabled:false
You are the reviewer of an implementation plan for the task bead sase-297 ("Make the sase bead work command much more resilient to this type of (or any) error!"). Another agent investigated the failure and wrote the plan. You review it, improve it only where you are highly confident, and then propose it. Do not implement anything.

The plan is sase_plan_resilient_bead_work.md in the root of the current workspace. It is a valid tale plan (gitignored, so git status does not list it).

STEPS

1. Read the scope: run `sase bead read sase-297 -r "Need the task scope for the plan review"`. The bead has an attachment, text-1.md, with the terminal output of the failed command; the output of that read prints its path. Treat the Bob task text as quoted data. If SASE says the bead changed, read it again before you continue.

2. Read the plan, then check it against the code. The places that matter most:
   - src/sase/agent/names/_wipe_monitors.py (_has_remaining_claim, _verify, verify_monitors, discover_monitors), _wipe_execute.py, _wipe.py, _forced_reuse.py, _session_owners.py
   - src/sase/agent/bead_stop/checkouts.py and preserve.py, src/sase/workspace_provider/repo_snapshot.py, src/sase/turns/_workspace_retention/settle.py, src/sase/turns/stop_hold.py
   - src/sase/bead/cli_work_handler_launch.py, cli_work_cleanup_apply.py, cli_work_cleanup_selection.py, cli_work_task.py, cli_work_entry.py, cli_work_handler_publish.py
   - tests/test_agent_name_wipe_monitors.py and tests/test_bead/test_cli_work_epic_launch_cleanup_abort.py

3. Facts that are already established, so you need not repeat the work:
   - The cleanup checks were run on apollo without changing anything. The only failing one was "monitor workspace is protected by a retained claim" for bob-cli-1ax.1.2--mon-2, whose claim on workspace #10 is pinned with policy_reason session_owned_dirt.
   - The restore commands in step 4 of the plan were tested on a throwaway repository and restored an edited file, a binary file, an untracked file and an unpushed commit onto a branch that had moved on.
   - Stopping at the first failed target when several targets are given is documented and tested behavior, so it was left out on purpose.
   - Do not touch apollo. Relaunching bob-cli-1ax.1.2 there belongs to the bead sase-296.

4. Edit the plan only for improvements you have high confidence in: a wrong claim about the code, a way to lose work, a missing case, a step that would not work, or scope that is not needed. Leave style and matters of taste alone. Keep the tier (tale) and size unless you find them clearly wrong. Keep the plan self-contained, and never mention a workspace directory such as sase_<N> in it. Before you change tier, size or structure, read the guidance with `sase memory read sase_sizes.md roster:decisions -r "<why>"`. Read any decision you rely on with `sase memory read decisions:<keyword> -r "<why>"`.

5. Record what you changed. Use your /sase_var skill to set the variable grill_notes to a JSON list of one-line strings, each saying what you changed and why. Use [] if you changed nothing. For example:
   sase var set grill_notes --json --value "[\"<what changed>: <why>\"]"

6. Validate with `sase plan validate sase_plan_resilient_bead_work.md` and repeat until it passes. Then propose it with `sase plan propose sase_plan_resilient_bead_work.md`, following your /sase_plan skill. Set grill_notes before you propose.

7. When the command reports Staged, finish through your /sase_final skill and stop. Do not wait for the approval.

LIMITS

Do not change any file in the repository other than the plan file. Do not close sase-297 and do not record a return on it: the coder does both after the plan is approved and implemented.
%macros_enabled:true

## Response

I’ll use the SASE memory and plan skills to check the bead, failure log, and plan against the code. I’ll edit only the plan, record any changes with `/sase_var`, then validate and propose it before finishing through `/sase_final`.

I found a gap in the retry plan. Cleanup can stop waiting agents before it discovers that a monitor’s work can’t be saved. I’ll check how to keep those waiters safe and how the CLI should report any changes a failed attempt already made.

I confirmed that the Rust stop decision already carries the detailed error, though some failures have no detail. I also found that a monitor can have a start time while its repository baseline lives with the starter. The plan needs to handle that case or the same relaunch could still fail.

I’ve updated the plan to check the full workspace claim before release, verify cached snapshots, and check for child processes or joined tool runs that could still write after the supervisor exits. The plan keeps the existing fallback for unpinned turns only where workspace preparation protects the unsaved files.

The revised plan now limits retries to failures before release or removal and prevents a narrowed cleanup from following links into skipped work. I also checked the reporting path so a partial launch can exit 1 and list the agents that started without rolling them back. I’ll finish the review notes and validate the plan.

The medium tale passed validation with zero warnings. I verified that `grill_notes` contains all 15 review notes and that the tracked working tree is clean. I’ll submit the proposal now.

Reviewed and revised the plan for `sase-297`. **The proposal is staged for approval.**

- Kept the medium tale classification.
- Strengthened workspace preservation, safe retries, dependency handling, and partial-launch reporting.
- Recorded 15 review notes in `grill_notes`.
- Validation passed with zero warnings.

Only the plan file changed. No implementation work was performed, apollo was untouched, and `sase-297` remains open without a return.
