# Chat History - ace-run (sase-29z--review)

- **TIMESTAMP:** 2026-12-31 10:16:13 EST
- **MODEL:** claude/opus
- **AGENT:** sase-29z--review

**Plan:** /home/bryan/.sase/plans/202612/scaled_capacity_star.md


## Proposed Plan Preview

*Plan submitted for review.*

**Plan file:** `/home/bryan/.sase/plans/202612/scaled_capacity_star.md`

> - **BEAD:** sase-29z
> # Plan: Show a scaled capacity as `c24*` and explain it in the `Queue:` field
> Task bead: `sase-29z` (Bob task `sase.md#^no-cap-perc-in-nodes`).
> ## Problem
> An agent launched with `%q:0.75x` on a machine with a limit of 32 shows `c0.75x=24` on
> its row. The row only needs the 24. The rest is long, and it is the reader who has to
> work out what it means.
> The `Queue:` field already explains the share for a hold alone or when no reason is
> available. A capacity wait takes a different path. Its arithmetic omits the calculation.
> ```

*See full plan file for details.*

## Prompt

%model:codex/gpt-6.3-astra
#fork:sase-29z
%macros_enabled:false
Review the implementation plan for task bead sase-29z, improve it only where you have high confidence, record what you changed, and then propose it. Do not implement the plan.

The plan is `sase_plan_scaled_capacity_star.md` in the root of this workspace. It is git-ignored, already passes `sase plan validate`, and has not been proposed.

What Bryan asked for (run `sase bead read sase-29z -r "Reviewing the plan"` for the full text and the screenshot):
- Stop showing the `<N>x` syntax on agent rows. Show the capacity number it comes to, for example `c24` instead of `c0.75x=24`.
- Mark that number somehow, perhaps with a star.
- Explain clearly in the deck header's `Queue:` field how the capacity was calculated.
- The planner leads the design. It must be intuitive, reliable and beautiful.

Steps:
1. Read the bead and the plan. Read `sase_sizes.md`, `ace.md`, `tui.md`, `tui_perf.md`, `docs_writing.md`, `lint_and_test.md` and `roster:decisions` with your `/sase_memory_read` skill.
2. Check the plan against the code. The main files are:
   - `src/sase/ace/tui/widgets/_queue_weight_badge.py`, `_queue_lanes.py` and `_clan_queue_budget.py`
   - `src/sase/ace/tui/widgets/prompt_panel/_agent_queue_field.py`, `_queue_reason.py`, `_clan_queue_line.py`, `_agent_queue_section.py`, `_queue_detail_signature.py` and `_agent_display_hint_cache.py`
   - `src/sase/ace/tui/models/_multiplier_budget.py`, `_agent_runner_slot_types.py` and `agent_runner_slots.py`
   - the tests and docs that the plan names
   Look for wrong claims, missed places that draw the badge, cases where the row and the `Queue:` field would disagree, stale-repaint gaps, and missing tests.
3. Make only improvements you have high confidence in. Keep the design unless you can show that part of it is wrong. Points where the planner made a choice and you may want to look hard: `*` as the mark, `c?` when the machine limit is not known (other machines do not report theirs), the row showing the share before any raise to the agent's weight, and the wording for finished agents. Do not mention any workspace directory in the plan. Change no other file.
4. If you edit the plan, run `sase plan validate sase_plan_scaled_capacity_star.md` until it passes.
5. Use your `/sase_var` skill to set `grill_notes` to a JSON list of one-line strings, each saying what you changed and why. Set it to `[]` if you changed nothing.
6. Propose the plan with `sase plan propose sase_plan_scaled_capacity_star.md`, as your `/sase_plan` skill describes, and finish through `/sase_final`. Leave the bead open and record no return on it. The agent that implements the approved plan does both.

Notes that save time: this workspace's `.venv` holds an old `sase_core_rs` that cannot read fractions and does not raise a share to the agent's weight, so numbers from it are misleading. The installed `sase` is current. For example, it gives 0.1x of 32 as 3.2 units, and an admission limit of 4 for an agent of weight 4.
%macros_enabled:true

## Response

I’ll use `/sase_memory_read` and `/sase_plan` to check the plan against the bead, code, and tests. I’ll keep edits to the plan, record the reasons with `/sase_var`, then propose it and finish through `/sase_final`.

I found two cases where the plan could let the row and `Queue:` disagree. A remote row can carry a local limit, and a restored implicit integer can hide a valid multiplier. I’ll check both against the refresh and session code before revising the plan.

I reproduced the mismatch with the current Rust binding. A running session showed its starter’s 24-unit share while `Queue:` explained the active turn’s 16 units. I also checked the PNG test and found it captures the collapsed header, so it can’t verify the new explanation yet.

I kept `c24*`, `c?`, and the pre-raise share on the row. I tightened the plan so an admission limit alone can’t be mistaken for the calculated share. I also corrected the example to use the queued turn’s 2m19s wait from the screenshot. The 41m07s value is the session age.

The revised plan passes validation with zero warnings. I checked that the plan is still git-ignored and the tracked tree is clean. I’ll record the review notes and stage the proposal now.

Reviewed and improved the plan for `sase-29z`. **Validation passed with zero warnings, and the proposal is staged for approval.**

I kept the `c24*` design, `c?` for unknown limits, and the pre-raise capacity on rows.

The revisions address mismatched session and queue values, stale refreshes, remote limits, duplicate badges, and missing visual coverage of the expanded `Queue:` field.

All nine review notes are recorded in `grill_notes`. No implementation files changed. The bead remains open with no return recorded.
