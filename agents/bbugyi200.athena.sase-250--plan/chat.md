# Chat History - ace-run (sase-250)

- **TIMESTAMP:** 2026-12-26 06:35:21 EST
- **MODEL:** claude/opus
- **AGENT:** sase-250

## Pipe Hand-off

# Pipe hand-off

This agent handed the remaining work to its next agent-session member.
Successor: sase-250--review

Reason:

Review the sase-250 plan, then propose it

Piped prompt:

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

## Prompt

#gh:gh_sase-org__sase
%id(sase-250, bead=sase-250)
%m:@xlarge
Can you complete the work for task bead sase-250 by running the `sase bead read sase-250 -r "Need the task scope"` command,
reviewing the command's output, doing the work, and then closing the bead by running the
`sase bead close sase-250 --note "<what you verified>"` command? If SASE says your bead changed, read it
before you continue.

If the host notice says the task bead was already closed when this run started, the run is attached to the closed
bead. Only the host notice tells you that; if `sase bead read` shows a closed bead and no host notice said so, you
copied the wrong ID — re-copy `sase-250` from this prompt before concluding anything. Check whether the
earlier work landed before redoing anything. Only when the host notice said the bead was already closed and the
work is genuinely unfinished, run `sase bead open sase-250` first; otherwise never run `sase bead open` on
your own bead, and view it with `sase bead read sase-250 -r "<why you need this bead>"` instead.
The `sase bead close` step is then a safe no-op or the real close.
Is this something we can/should fix? If so, use your /sase_plan skill to plan the appropriate changes. Don't propose your plan yourself. Once it validates, use `/sase_handoff` to have it reviewed by `codex/gpt-6.3-astra`. The reviewer should make only improvements it has high confidence in, use `/sase_var` to set `grill_notes` to a JSON list of one-line strings saying what it changed and why (`[]` if nothing), and then propose the plan.

## Response

I'll start with the bead's scope.

The row is session `bob-cli-16u.1.11`: 2 turns, `--plan` and `--gate`, both ✓, with its bead closed. I'll look at its real on-disk state next.

Core's fleet facts struct may reject unknown fields, which would break mixed-version machines, so I'm checking that. I also need the pin workflow, since a core field affects how the plan is split.

The plan validates. Now I'll hand it to the reviewer you named.

Staged. Next is the final context check.

Yes, we can and should fix this, and you're right: that row should show `DONE`. I've written a plan and handed it to `codex/gpt-6.3-astra` to review and then propose. No code has changed, and `sase-250` stays open until the fix lands.

**What went wrong:** `bob-cli-16u.1.11` is finished. Its last turn was the "repair the ledger" gate you answered, and nothing was left to launch after it. The agent that made that gate had picked `ANSWERED` as its settled label. The Agents tab reads that word as "a follow-up agent is starting", so it kept the row in Running for good. I reproduced this on the real session data.

**What the plan changes:**
1. **Running count:** a custom gate's label no longer decides whether the row counts as running; the gate's actual state does. Plan and question gates behave as before.
2. **Row label:** when a custom gate is answered and no follow-up was requested, the session row shows `DONE`. The gate's own row keeps its label.
3. **`sase-core`:** a small addition lets the TUI tell "no follow-up was requested" from "the follow-up hasn't started yet". Without it, rows could flash `DONE` in the middle of a handoff.

A quick in-memory trial of the first two changes on the real session gave `DONE` in the Done group.

**Worth knowing when you review:**
- **Other labels change too:** finished sessions labelled `APPLIED` or `CONFIRMED` will also show `DONE`. Today `X` cleanup skips them because of those labels.
- **Rows from other machines:** a row like this from apollo would stop counting as running but keep its `ANSWERED` label. Changing the label there would break machines still on an older version.

The reviewer will list any edits in `grill_notes`, and the plan will then come to you for approval.
