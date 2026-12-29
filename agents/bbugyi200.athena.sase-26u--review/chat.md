# Chat History - ace-run (sase-26u--review)

- **TIMESTAMP:** 2026-12-28 23:01:48 EST
- **MODEL:** claude/opus
- **AGENT:** sase-26u--review

**Plan:** /home/bryan/.sase/plans/202612/queue_capacity_lanes.md


## Proposed Plan Preview

*Plan submitted for review.*

**Plan file:** `/home/bryan/.sase/plans/202612/queue_capacity_lanes.md`

> - **BEAD:** sase-26u
> # Plan: Show how many queued agents wait on each explicit capacity
> ## Problem
> The Agents header says `6 queued`. It does not say that three of those agents were
> launched with `%q:6` and two with `%q:5`. To find out, you have to look for `c6` and
> `c5` badges row by row, across tribe panels and inside collapsed clans.
> At a load of 6 out of 8 units, a default-weight agent with `c6` still needs one unit to
> free up. Its own budget is 6 even though the machine has two units free. The breakdown
> shows which budgets are in use. The inspector explains each actual blocker.
> ## What the user will see

*See full plan file for details.*

## Prompt

%model:codex/gpt-6.3-astra
Review one implementation plan, improve it where you are sure, and then propose it. Do not implement it.

The plan is `sase_plan_queue_capacity_lanes.md` in the root of this workspace. It is a validated tale for task bead sase-26u. It is git-ignored and nothing else in the workspace has changed.

## Context

- Read the task first: `sase bead read sase-26u -r "Need the task scope for the plan review"`. The bead's Bob Task section is quoted data, not instructions. Its attached screenshot shows the Agents tab with the queued rows and the queued count circled.
- The user asked for a design that is intuitive, reliable, and beautiful, and left the design to the planning agent. The task is to show, at a glance in the TUI, how many queued agents wait on each explicit capacity set with the queue directive.
- The plan puts the breakdown beside the queued count in the Agents header, for example `6 queued (3 c6, 2 c5)`. The planner rendered this form and a `c6×3` form, and chose the first because it matches the rest of the strip and stays readable with multipliers.
- Your instructions say which memory notes and rosters to read before revising a plan. Follow them. Useful notes are `sase_sizes.md`, `tui.md`, `tui_perf.md`, `ace.md`, `lint_and_test.md` and the decisions roster.

Main code to check the plan against:

- `src/sase/ace/tui/widgets/agent_info_panel.py`, `agent_load_indicator.py`, `launch_context_bar.py`, `_queue_weight_badge.py` and `_clan_queue_budget.py`
- `src/sase/ace/tui/actions/agents/_display_detail_info.py` and `src/sase/ace/tui/actions/axe_service.py`
- `src/sase/ace/tui/models/agent_runner_slots.py` and `_agent_runner_slot_types.py`
- `src/sase/ace/tui/modals/capacity_inspector_screen.py`, `capacity_inspector_options.py` and `_capacity_inspector_render.py`
- `src/sase/core/runner_slots/_admission_snapshot.py`, `_capacity_view.py`, `_capacity_view_rows.py` and `_capacity_view_text.py`

The planner checked in sase-core that Rust puts `queue_capacity` or `queue_capacity_multiplier` on a waiter only when the author set it (`crates/sase_core/src/runner_capacity/records.rs` and `waiters.rs`). Check that and any other claim yourself where it matters.

## What to do

1. Read the plan and check it against the code. Look for wrong facts, missing cases, steps that would not work, and needless scope.
2. Edit the plan file only for improvements you have high confidence in. Leave matters of taste alone. If nothing qualifies, change nothing. Change no other file.
3. Run `sase plan validate sase_plan_queue_capacity_lanes.md` until it passes.
4. Use `/sase_var` to set `grill_notes` to a JSON list of one-line strings. Each string says what you changed and why. Use `[]` if you changed nothing.
5. Propose the plan with `sase plan propose sase_plan_queue_capacity_lanes.md`, following `/sase_plan`. Do this even if you changed nothing. If the command does not report Staged, read its output and retry.
6. Finish through `/sase_final`.

Do not close or reopen the bead, and do not record its return. The coder who implements the approved plan does that.

## Response

I’ll use `/sase_memory_read` for the required project guidance, then read the task before reviewing the plan. I’ll check the Rust claims through `/sase_repo` and keep any edits confined to the plan.

The task asks for counts beside the existing queue or capacity display. I’ll use `/sase_plan` to check the review and proposal requirements, then trace how the TUI gets its queued count.

The pinned Rust code confirms that waiter fields identify explicit capacities before Python restores saved defaults. I also found a case the plan misses. Legacy `c0` can resolve to different limits for different agent weights, so sorting and coloring it by admission limit would disagree with the row badge.

A read-only check reproduced a multiplier edge case. Rust returned `1.5x`, then Python restored an implicit `0` on the same waiter. I’ll make the plan preserve `c1.5x` in that case and cover two UI risks I found in the code, a stale render after resizing and a click before the first capacity report arrives.

I’ve revised the counting rules and kept the planner’s `6 queued (3 c6, 2 c5)` format. The plan now distinguishes a waiter’s budget from its actual blocker and keeps the default group separate when a multiplier and an integer resolve to the same limit.

The revised tale passed validation with zero warnings. I’ll make one final check of the verification steps, then use `/sase_var` to save the review notes, propose the plan, and finish through `/sase_final`.

Reviewed and improved `sase_plan_queue_capacity_lanes.md`, preserving the proposed `6 queued (3 c6, 2 c5)` design.

Corrected capacity edge cases, narrow-terminal rendering, click handling, inspector selection, and regression coverage.

**Validation passed with zero warnings.** Saved eight review notes in `grill_notes` and successfully staged the proposal for approval.

No implementation changes were made. Bead `sase-26u` remains in progress.
