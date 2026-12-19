# Chat History - ace-run (1ot--review)

- **TIMESTAMP:** 2026-12-19 15:41:24 EST
- **MODEL:** agy/gemini-4-neon-xhigh
- **AGENT:** 1ot--review

**Plan:** /home/bryan/.sase/plans/202612/fix_weird_unknown_monitor_ghost.md


## Proposed Plan Preview

*Plan submitted for review.*

**Plan file:** `/home/bryan/.sase/plans/202612/fix_weird_unknown_monitor_ghost.md`

> # Prevent ghost `[agent] unknown (MONITORED)` rows
> ## Reproduction and scope
> The reported row appeared under **✗ Failed** with no prompt or assigned agent. The
> original investigation associated it with a sequential session relaunched via `,x` while
> a descendant monitor was active. The following code paths explain the symptom.
> 1. `src/sase/ace/tui/actions/agent_workflow/_entry_relaunch.py` calls
>    `_do_kill_agent(current, on_settled=settle)` without a cleanup plan. A dismissible or
>    PID-less root takes `_dismiss_done_agent` directly. That path plans with
>    `CLEANUP_MODE_DISMISS_COMPLETED`, which omits live monitor descendants. Focused owner
>    cleanup in `src/sase/ace/tui/actions/agents/_kill_action_flow.py` uses

*See full plan file for details.*

## Prompt

%model:codex/gpt-6.3-astra
#fork:1ot
Review the validated tale plan at sase_plan_fix_weird_unknown_monitor_ghost.md for the ^fix-weird-unknown task ("Fix weird unknown agent showing in TUI!", currently in ~/bob/_conflicts/sase.kellys-macbook-pro-local-2026-12-19T150908-0500.md with screenshot ~/bob/img/20261219_150822.png; note sase bob claim already refused with task_not_found due to the vault conflict, so stay unbound and do not edit ~/bob).

Your instructions:
1. Critically review sase_plan_fix_weird_unknown_monitor_ghost.md against the codebase, checking:
   - accuracy of every referenced file path, function signature, and interaction (procs/settlement.py, procs/runtime.py, axe/agent_meta.py, axe/run_agent_exec_markers.py, monitor/_proc_adapter_artifacts.py, monitor/_proc_adapter_followup.py, monitor/supervise_finish.py, monitor/start_runtime.py, monitor/store.py, agent/names/_wipe_execute.py, ace/tui/actions/agent_workflow/_entry_relaunch.py, and sase-core bindings);
   - edge cases, race conditions (including concurrent rmtree vs settlement, ToolRun/scratch/workspace-claim cleanup when artifacts_dir is gone, stop_monitor vs stop_named_proc for pending/running/settling monitors, and kill-and-edit test stub compatibility);
   - scope, tier/size appropriateness (tale / medium), governing decision citations, and toobig line-count headroom.
2. Edit sase_plan_fix_weird_unknown_monitor_ghost.md if and only if you find improvements you have high confidence in. Do not modify tracked source files and do not reference workspace directory names in the plan.
3. If you edit the plan, run `sase plan validate sase_plan_fix_weird_unknown_monitor_ghost.md` until validation passes cleanly.
4. Once satisfied with the validated plan, submit it with `sase plan propose sase_plan_fix_weird_unknown_monitor_ghost.md` (following `/sase_plan`), then complete your turn through `/sase_final`.

## Response

I’ll use `/sase_plan` and `/sase_memory_read` to check the plan against the code and project decisions, then `/sase_repo` to verify the Rust bindings. I’ll keep the review unbound, leave Bob and tracked source files untouched, and finish through `/sase_final` after proposal.

I found two gaps that warrant edits. The proposed early return could leave a workspace claim behind, and the Rust stop barrier already accepts targets without a PID. I’ll check how those paths handle retries and concurrent deletion before revising the plan.

I confirmed that stopping an already-settling proc can conflict with a result Rust has frozen. I’ll reproduce that case and the ghost row in a temporary SASE home, then use the results to refine the stop sequence and regression tests.

The isolated replay recreated the same failed `MONITORED` row for both a killed command and a successful one. I also verified that the existing Rust planner includes a nested monitor when the focused root has no PID. The revised plan can keep the medium tale and reuse the current bindings.

I found more ways the directory can come back. Diagnostics, continuation capture and workspace-retention records can all create parent directories. I’m covering those writes in the plan, along with tests that interrupt settlement between checkpoints and verify that cleanup still runs.

A TUI probe caught one more issue. When a completed root still has a PID, the current kill helper targets it even though Rust selected only its monitor. I’ve added a regression case for that path and identified two test doubles that need to accept the new marker-writing option.

The revised medium tale passed validation with zero warnings. I verified the referenced Python paths and symbols and confirmed that both repositories have clean tracked files. I’ll submit the plan now.

Reviewed and improved [the implementation plan](sase_plan_fix_weird_unknown_monitor_ghost.md).

I reproduced the ghost row in an isolated environment and corrected the plan to address settlement races, workspace-claim cleanup, monitor stop sequencing, and kill-and-edit compatibility.

- **Tier and size** — retained `tale / medium`.
- **Validation** — passed with zero warnings.
- **Proposal** — staged successfully for approval.

No tracked source files or Bob vault files were modified. The task remains unbound, and `/sase_final` confirmed no declaration was required.
