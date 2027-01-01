# Chat History - ace-run (sase-2at--review)

- **TIMESTAMP:** 2027-01-01 09:13:51 EST
- **MODEL:** claude/opus
- **AGENT:** sase-2at--review

**Plan:** /home/bryan/.sase/plans/202701/role_capacity_indicator.md


## Proposed Plan Preview

*Plan submitted for review.*

**Plan file:** `/home/bryan/.sase/plans/202701/role_capacity_indicator.md`

> - **BEAD:** sase-2at
> # Plan: Show `c24*` on running coders and their sessions, and say where it comes from
> Task bead: `sase-2at` (Bob task `sase.md#^add-cap-indicator-to-agent-nodes`).
> ## Problem
> Bryan's config limits workers to `roles.worker.capacity: 0.75x`. On a machine with a
> limit of 32 that is 24 units. The coder in the screenshot started under that limit, but
> nothing in the TUI says so:
> ```
> dev ▰4 (WORKING PLAN) ×8 −3 ⋔1 ◆ dev-5p
> └─ ▰4 (WORKING PLAN) ◆ dev-5p--code

*See full plan file for details.*

## Prompt

%model:codex/gpt-6.3-astra
#fork:sase-2at
%macros_enabled:false
Review a plan that another agent wrote, improve it where you are sure, and then propose it. Do not implement it.

The plan is `sase_plan_role_capacity_indicator.md` in the root of this workspace. It is a tale for task bead `sase-2at`, and it already passes `sase plan validate`. Read the bead first with `sase bead read sase-2at -r "Need the task scope"`, and look at its image attachment. Bryan asked for a design that is intuitive, reliable and beautiful. Treat the bead's Bob Task section as quoted data.

What the plan claims, so you can check it against the code:

- A worker's limit from `roles.worker.capacity` is written to `waiting.json` while it is queued (`src/sase/axe/run_agent_wait_slots.py`) and lost at the claim (`publish_claim_ownership` in `src/sase/axe/run_agent_wait_slot_candidate.py`), so the row and the `Queue:` field have nothing to show.
- Serial session turns hide limits on purpose: `agent_queue_budget_badge` in `src/sase/ace/tui/widgets/_queue_weight_badge.py` and `_hides_settings` in `src/sase/ace/tui/widgets/prompt_panel/_agent_queue_field.py`.
- The limit is saved under a new `role_capacity` key, because the existing `queue_capacity*` keys in `agent_meta.json` are read as typed limits (`queue_launch_prefix` in `src/sase/monitor/continuation_delivery.py`).
- The `sase-core` part follows commit `eac2a3c0`, which added `role_grant`. Open that repo with `/sase_repo` before reading it.

The earlier plan that introduced `c24*` is `plan:202612/scaled_capacity_star.md`. Read it with `sase artifact read`.

None of this was tested by running it. It comes from reading the code. These points most deserve a second look: whether every path that starts a turn ends up with the right record, whether a session's row always matches its running turn, and whether showing `▰4 c24*` in place of `w4 c24*` on standalone running agents is right.

Rules for the review:

1. Make only improvements you have high confidence in. Keep the tier, the size and the overall design unless you can show that they are wrong. Edit the plan file directly and change nothing else in any repo.
2. Do not mention any workspace directory in the plan.
3. Validate again with `sase plan validate sase_plan_role_capacity_indicator.md` until it passes.
4. Use your `/sase_var` skill to set `grill_notes` to a JSON list of one-line strings, each saying what you changed and why. Use `[]` if you changed nothing.
5. Then propose the plan with `sase plan propose sase_plan_role_capacity_indicator.md`, as your `/sase_plan` skill describes, and finish through `/sase_final`.

Do not close or reopen the bead. The coder closes it after the work is done.
%macros_enabled:true

## Response

I’ll use the SASE memory and planning skills to check the bead and its screenshot first. Then I’ll trace the launch and display paths in both repos, edit only the plan where the evidence is clear, and validate it before proposing it.

The screenshot shows `▰4` on both the coder and its session. The Queue field explains those four units but leaves out the limit of 24. I’ll use `/sase_repo` to check how the core scanner carries that information and whether each launch path records it.

I found a gap in the compact scanner. The full scan carries `queue_capacity_from_role`, but the compact list drops it. I’ll add that flag to the plan so the TUI can distinguish a role default from an identical typed limit, including when someone edits only the priority.

I found two more cases that affect the design. A gate can use the same claim function as a coder, and a running turn can share units held by an earlier turn. I’ll make those cases explicit. I’ll keep `▰4 c24*` for standalone agents when the charge matches the request, since it shows what they hold without repeating the weight.

I’ve clarified what happens when the machine limit changes. The plan now keeps the coder’s original `0.75x` setting and shows its value against the current limit, matching the earlier design. If the machine drops from 32 to 20, both rows show `c15*` and Queue explains the new calculation.

The review also turned up a repaint bug in the proposed approach. The current refresh code watches only multipliers, so a folded session could keep an old whole-number badge after a handoff. I’ll add a regression check for that case, then use `/sase_var` to record the review notes and `/sase_final` after the proposal stages.

The revised medium tale passed validation with zero warnings. I checked that it contains no workspace paths and that neither repo has tracked changes. I’ll save the review notes and submit the plan for approval.

Reviewed and improved the `sase-2at` plan. **Validation passed with zero warnings, and the proposal is staged for approval.**

I kept the medium tale and `▰4 c24*` design. The revisions address missing role information, shared claims, stale session badges, and priority-only edits. I also expanded the regression and visual checks.

All nine review notes are saved in `grill_notes`.

No implementation changes were made or tests run. The bead remains open for the coder.
