# Chat History - ace-run (sase-29d--review)

- **TIMESTAMP:** 2026-12-30 12:47:26 EST
- **MODEL:** claude/opus
- **AGENT:** sase-29d--review

**Plan:** /home/bryan/.sase/plans/202612/queue_multiplier_head_block.md


## Proposed Plan Preview

*Plan submitted for review.*

**Plan file:** `/home/bryan/.sase/plans/202612/queue_multiplier_head_block.md`

> - **BEAD:** sase-29d
> # Plan: Stop a waiting `<N>x` agent from blocking everyone behind it
> ## Answer
> Yes, we can and should fix this. `sase-29b` and `sase-29c` had room to start. They were
> stuck behind `sase-299` and `sase-29a`, which had been given a `0.5x` capacity.
> ## What went wrong
> The machine limit was 32 and 20 units were in use.
> | Agent                    | Its real budget | How the other agents saw it          |
> | ------------------------ | --------------- | ------------------------------------ |
> | `sase-299` (`0.5x`)      | 16, must wait   | 32, "can start", first in line       |

*See full plan file for details.*

## Prompt

%model:codex/gpt-6.3-astra
#fork:sase-29d
%macros_enabled:false
Review the plan in `sase_plan_queue_multiplier_head_block.md` at the root of this checkout, then propose it. Do not implement it, and do not close bead sase-29d.

Background. Bead sase-29d is a Bob task from Bryan: "Fix whatever is causing these agents to be wrongly QUEUED!" Its screenshot shows sase-29b and sase-29c queued with 12 of 32 units free. Bryan asked whether this is something we can and should fix, and for a plan if so. Read the bead with `sase bead read sase-29d -r "<why>"`.

What I found, and how sure I am:
- Confirmed by running it: `resolve_authored_queue_capacity_multiplier` in `src/sase/macro/queue_directive.py` tests for the presence of the `queue_capacity` and `wait_runners` keys. The Rust scanner returns `"queue_capacity": null` beside a multiplier, so the multiplier is dropped. Other agents then see a `0.5x` agent as eligible under the machine limit, and everyone behind it gets the `queue-order` blocker. This happens on a fresh scan and on a read from the scan cache. Treating null as absent fixed both in a monkeypatched run against real marker files.
- Confirmed from the workspace claim log: the two `0.5x` agents (sase-29a, sase-299) were withdrawn at 12:09:13 and 12:09:17, and the two parked dev agents started at 12:09:21 and 12:09:24.
- Confirmed by running it: a queued agent edited from `3` to `0.5x` (bead sase-295) blocks the queue in the same way, and the same null fix cures the block. The stale number that is still sent next to the multiplier is what step 2 removes. I read that code but did not prototype step 2.
- sase-292 is in progress, and section 1 of its approved plan (`sase artifact read plan:202612/capacity_multiplier_units.md "<why>"`) has the same one-condition fix. It was not on origin/master when I checked at about 12:41. Check again, and adjust the plan if it has landed.

Places worth checking: whether step 2's rule for choosing the source is right for every record (`_record_queue_capacity`, `_record_queue_capacity_multiplier` and the `queue_capacity_explicit` lookup in `src/sase/core/runner_slots/_admission_capacity_records.py`, compared with `marker_runner_condition_state` in `src/sase/axe/run_agent_wait_slot_state.py`), whether the listed tests would really catch the bug, and whether the overlap with sase-292 is handled well.

What to do:
1. Check the plan against the code. Edit the plan file only for improvements you have high confidence in. Leave everything else as it is, and keep it short and easy to read. Do not mention any workspace directory in it.
2. Use your `/sase_var` skill to set `grill_notes` to a JSON list of one-line strings saying what you changed and why. Use `[]` if you changed nothing.
3. Run `sase plan validate sase_plan_queue_multiplier_head_block.md` until it passes.
4. Propose the plan with `sase plan propose sase_plan_queue_multiplier_head_block.md`, following your `/sase_plan` skill, then finish through `/sase_final`.
%macros_enabled:true

## Response

I’ll use the SASE memory and plan skills to check the proposal against the code, tests, and latest `origin/master`. I’ll record any edits with `sase_var`, validate and propose the plan, then finish through `sase_final`. I’ll leave the implementation and bead untouched.

The latest `origin/master` still drops the multiplier when an integer key is present with a null value. I also found that a waiting agent treats an implicit zero differently from an explicit limit. I’ll check how that affects step 2 and which tests would catch a regression.

I reproduced a gap in step 2 with the real scanner. With an original limit of `3` and an implicit `0` in the marker, the waiting agent still uses `3`, while other agents see `32`. Both readers agree when zero is explicit. I’ll revise the source rule and add tests that distinguish those cases.

I’ve revised the plan to check both the admission limit and the fields sent to Rust. That distinction matters because Rust can apply `0.6x` correctly even when Python still sends the old `3` alongside it. I’ll record the edits in `grill_notes` and validate the final draft.

Reviewed, revised, and proposed the plan for `sase-29d`. Validation passed with zero warnings.

I corrected the implicit-zero fallback rule, strengthened the regression tests, and confirmed that the overlapping `sase-292` fix has yet to land on master. All review changes are recorded in `grill_notes`.

The proposal is staged for approval. No implementation changes were made, and `sase-29d` remains open.
