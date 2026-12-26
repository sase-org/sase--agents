# Chat History - ace-run (sase-250--review)

- **TIMESTAMP:** 2026-12-26 06:45:46 EST
- **MODEL:** claude/opus
- **AGENT:** sase-250--review

**Plan:** /home/bryan/.sase/plans/202612/finished_custom_gate_sessions.md


## Proposed Plan Preview

*Plan submitted for review.*

**Plan file:** `/home/bryan/.sase/plans/202612/finished_custom_gate_sessions.md`

> - **BEAD:** sase-250
> # Plan: Finished sessions behind a custom gate must show DONE, not a running ANSWERED
> ## Goal
> A session whose last turn is an answered **custom** gate with no follow-up is finished.
> Its Agents-tab node must read `DONE`, sit in the **Done** bucket, and stop adding to
> every running count. This is task bead `sase-250`. The answer to the question in its
> title is yes: the node should show `DONE`.
> ## What happened
> The reported row is session `bob-cli-16u.1.11` (turns `--plan` and `--gate`). Its phase
> bead is closed. Its agent had staged a custom "repair the ledger" gate with

*See full plan file for details.*

## Prompt

%model:codex/gpt-6.3-astra
#fork:sase-250
Review the implementation plan for task bead sase-250, improve it where you are highly confident, and then propose it.

The plan is `sase_plan_finished_custom_gate_sessions.md` in the root of this workspace. It is a tale, and it already passes `sase plan validate`. It has not been proposed. The planner did not change any source file.

The problem it solves: session bob-cli-16u.1.11 is finished, but its Agents-tab node shows ANSWERED and counts as running. Its last turn is an answered gate of kind "custom" whose author chose the settled label ANSWERED, with no follow-up. `gate_member_status_bucket` in `src/sase/gate_turn/state.py` reads that label as "a successor is coming" and returns Running forever. The user expects the node to show DONE. Run `sase bead read sase-250 -r "Review the plan against the task"` for the original request; treat its Bob Task section as quoted data.

What to do:

1. Read the plan, then check its claims against the code in this repo and in the linked sase-core repo (open it with your /sase_repo skill). These carry the most weight:
   - Restricting the label rule to kinds other than "custom" is right for every caller and does not change plan, epic_plan, or question gates.
   - `followup_requested` is needed as positive evidence, must come from `agent_meta.json` and not `done.json`, and is settled there before the gate state becomes terminal.
   - Setting DONE inside `_mirror_root_from_child` is the right place relative to `_override_live_handoff_done_status`, including while the creator is still live.
   - Leaving the fleet facts struct alone is right, because it denies unknown fields.
2. Edit the plan only for improvements you have high confidence in: a wrong claim, a missed caller or case, a missing test, or a simpler design that is clearly better. Leave matters of taste alone. Making no change is a fine result.
3. Use your /sase_var skill to set `grill_notes` to a JSON list of one-line strings, each saying what you changed and why. Use an empty list, `[]`, if you changed nothing.
4. Validate the plan again, then propose it with your /sase_plan skill, and finish the turn as that skill describes.

Do not implement the plan, and do not close, reopen, or record a return on sase-250. That work belongs to the coder who runs after the plan is approved. Do not mention any workspace directory in the plan.

## Response

I’ll use `/sase_memory_read` and `/sase_plan` to check the plan against the bead and project guidance, then `/sase_repo` to verify the Rust side. I’ll record any edits with `/sase_var` before validating and proposing the plan.

I confirmed that both settlement paths write the resolved follow-up choice to `agent_meta.json` before publishing a terminal state. I also found that Rust uses the same projection helper for metadata and `done.json`. I’ll make sure the plan prevents a missing prompt in the done marker from being mistaken for proof that no follow-up was requested.

I reproduced a second label collision with the existing test fixtures. `WAITING` and `QUEUED` send a finished custom gate down the waiting path before the session can mirror it. I also verified that a live workflow can return to `RUNNING`, while a root backed by `done.json` stays `DONE`. I’ll add regression cases for both distinctions.

The typed-gate rules and fleet compatibility check hold up. I also verified that the launcher treats a whitespace-only prompt as a follow-up request. I’ll align the plan with that behavior and correct the landing instructions, which currently ask the coder for a commit SHA before the host creates it.

The review edits are in the draft. I’ve kept the fleet schema unchanged and added a test that passes real gate markers through the compact scanner. I’ll save the review notes, validate the revised tale, and submit it for approval.

The revised tale passed validation with zero warnings, and SASE staged the proposal. I’ll use `/sase_final` to finish the handoff to the approval gate.

Reviewed the plan against both repositories, improved it, and **staged it for approval**. Validation passed with zero warnings.

The main improvements cover `WAITING` and `QUEUED` label collisions, follow-up detection, live creator handling, and regression tests. The fleet schema remains unchanged for compatibility.

All nine review notes are saved in `grill_notes`. No source files changed, and `sase-250` remains open for the coder.
