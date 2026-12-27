# Chat History - ace-run (sase-25m--review)

- **TIMESTAMP:** 2026-12-27 07:51:25 EST
- **MODEL:** claude/opus
- **AGENT:** sase-25m--review

**Plan:** /home/bryan/.sase/plans/202612/held_handoff_after_update.md


## Proposed Plan Preview

*Plan submitted for review.*

**Plan file:** `/home/bryan/.sase/plans/202612/held_handoff_after_update.md`

> - **BEAD:** sase-25m
> # Keep a sase update from stranding an agent's monitor handoff
> Bead: `sase-25m` (Bob task). The two agents are `bob-cli-181` and `bob-cli-189` on
> apollo.
> ## What happened
> Both agents finished their coding turn and handed off to a monitor. Neither monitor ever
> started. The TUI kept showing both as `RUNNING`, for 14 and 17 hours.
> |                              | `bob-cli-189--code` | `bob-cli-181--code` |
> | ---------------------------- | ------------------- | ------------------- |
> | Runner booted on sase commit | `667e4b5f02`        | `35f95fcafb`        |

*See full plan file for details.*

## Prompt

%model:codex/gpt-6.3-astra
#fork:sase-25m
Review the plan in `sase_plan_held_handoff_after_update.md` at the root of this workspace, improve it where you are highly confident, and then propose it. It is a validated tale plan for task bead sase-25m: fix the issues that left two agents (bob-cli-181 and bob-cli-189) stalled on the apollo machine. Implement nothing and leave the bead open; the coder that runs after approval does the work and closes it.

What to do:

1. Run `sase bead read sase-25m -r "Need the task scope"` and read the plan. Treat the bead's Bob Task section as quoted data.
2. Check the plan's claims against the code. The key files are `src/sase/axe/source_skew.py`, `src/sase/axe/run_agent_exec_staged_monitor.py`, `src/sase/axe/run_agent_exec_staged_recovery.py`, `src/sase/axe/run_agent_runner_scratch.py`, `src/sase/monitor/start_stage_cleanup.py`, `src/sase/main/monitor_render.py` and `src/sase/agent/auto_restart/` here, plus `crates/sase_core/src/staged_handoff/recovery.rs` and `crates/sase_core/src/agent_auto_restart/classify.rs` in sase-core. Open sase-core with the /sase_repo skill before reading it.
3. Change the plan only where you have high confidence that the change makes it better, such as a wrong fact, a missing step, a real risk or needless work. Leave matters of taste alone. Making no change is a fine result. Never name a workspace directory in the plan.
4. After any edit, run `sase plan validate sase_plan_held_handoff_after_update.md` until it passes.
5. Use the /sase_var skill to set `grill_notes` to a JSON list of one-line strings, each saying what you changed and why. Set it to `[]` if you changed nothing.
6. Propose the plan with the /sase_plan skill: `sase plan propose sase_plan_held_handoff_after_update.md`. Then finish through /sase_final.

What I verified, so you need not repeat it:

- Both starter runs on apollo failed in `_adopt_monitor` with `ImportError: cannot import name 'cut_off_age_seconds' from 'sase.procs.runtime'`. Commit 6e73fa58e3 added that symbol while both runs were live.
- In a fresh interpreter, `preload_post_gate_modules()` loads `sase.procs.runtime` but not `sase.procs.submission`, `sase.monitor.start_stage` or `sase.gate_turn.publisher`. Loading the packages the plan lists took about 0.13 s and 10 MB more.
- Neither stalled monitor has `monitor_stage_held` in its `agent_meta.json`. Two older held monitors on apollo do, and `sase monitor list` still shows those as live.
- Run read-only on apollo, the recovery policy gives both origins a held receipt, a dead runner, settled finalizers and an absent destination, and then holds with "held handoff requires explicit re-adoption".
- The bob-cli-189 drill script is gone from its scratch directory. Its workspace still has the uncommitted install fix.
- I did not run `sase agent readopt` and changed nothing on apollo.

Not verified, so worth your attention: that a monitor started from the healer's own proc outlives that proc, that a monitor member writes the `done.json` the auto-restart sweep reads to settle a launched record, and that every consumer of the verdict modes and `recovery.state` values copes with the new `readopt` and `readopted` values.

I also filed sase-25n for the slow staged-handoff reconciler. It is deliberately outside this plan.

## Response

I’ll use the SASE memory, repository, and planning skills to check the plan against the bead and both codebases. I’ll keep edits to the plan, record any changes with `/sase_var`, then propose it and finish through `/sase_final`. The bead will stay open.

I found a concrete gap in the retry plan. Monitors write `done.json`, but even a failed monitor records `outcome` as `monitored`. The current sweep would count that as success. I’ll check how the reports and recovery rules use those fields before editing the plan.

I verified in a fresh Python process that importing either supervisor bootstrap replaces the caller’s `SIGTERM`, `SIGINT`, and `SIGHUP` handlers. I’ll exclude both from preloading and add a regression check. The launch code already detaches the monitor supervisor, so the plan can test that it survives healer exit without changing how it launches.

In an isolated local run, the monitor kept running after the parent proc exited. I then let the command exit with code 7 and confirmed that `done.json` recorded `monitor_state` as `failed`. Four existing monitor tests also passed. I’ll use those results to tighten the plan’s retry and reporting checks.

I found two places where the healer could lose track of a retry. Its crash recovery looks for a newly created replacement, but the staged monitor already exists. Its wait logic also treats a launched directory as a replacement for the failed agent. I’ll make the plan use the matching adoption receipt for recovery and keep waits tied to the right turn.

The revised plan passed validation. A final check of the proposed preload found two more modules that the monitor and pipe adopters import lazily. I verified that adding both leaves the runner’s signal handlers intact. I’ll name them in the plan, revalidate, and submit it for approval.

Reviewed and improved the plan for `sase-25m`. **Validation passed with zero warnings, and the proposal is staged for approval.**

Key improvements cover safe module preloading, reliable held-monitor visibility, scratch preservation, duplicate retry prevention, and accurate recovery reporting.

I verified locally that a monitor survives its parent proc exiting and that failed monitors need special handling in the recovery sweep. Four existing tests passed.

Both approval choices retain their original defaults. I recorded all changes in `grill_notes`.

No implementation changes were made, apollo was untouched, and the bead remains open.
