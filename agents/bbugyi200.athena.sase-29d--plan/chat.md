# Chat History - ace-run (sase-29d)

- **TIMESTAMP:** 2026-12-30 12:41:35 EST
- **MODEL:** claude/opus
- **AGENT:** sase-29d

## Pipe Hand-off

# Pipe hand-off

This agent handed the remaining work to its next agent-session member.
Successor: sase-29d--review

Reason:

Review the queue fix plan, then propose it

Piped prompt:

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

## Prompt

#gh:gh_sase-org__sase
%id(sase-29d, bead=sase-29d)
%m:@xlarge
Can you complete the work for task bead sase-29d by running the `sase bead read sase-29d -r "Need the task scope"` command,
reviewing the command's output, doing the work, and then closing the bead by running the
`sase bead close sase-29d --note "<what you verified>"` command? If SASE says your bead changed, read it
before you continue.

If the host notice says the task bead was already closed when this run started, the run is attached to the closed
bead. Only the host notice tells you that; if `sase bead read` shows a closed bead and no host notice said so, you
copied the wrong ID — re-copy `sase-29d` from this prompt before concluding anything. Check whether the
earlier work landed before redoing anything. Only when the host notice said the bead was already closed and the
work is genuinely unfinished, run `sase bead open sase-29d` first; otherwise never run `sase bead open` on
your own bead, and view it with `sase bead read sase-29d -r "<why you need this bead>"` instead.
The `sase bead close` step is then a safe no-op or the real close.
Is this something we can/should fix? If so, use your /sase_plan skill to plan the appropriate changes. Don't propose your plan yourself. Once it validates, use `/sase_handoff` to have it reviewed by `codex/gpt-6.3-astra`. The reviewer should make only improvements it has high confidence in, use `/sase_var` to set `grill_notes` to a JSON list of one-line strings saying what it changed and why (`[]` if nothing), and then propose the plan.

## Response

The screenshot shows sase-29b and sase-29c parked with 12 units free, and neither had a capacity limit of its own. I'm now checking those two runs' own records to see what was blocking them.

I'll keep commands narrow and run independent lookups side by side. These runs are relaunches from about 12:27 onward, so next I need the original 11:55–12:01 runs shown in the screenshot.

The core already handles multipliers in `waiters.rs` and `candidate.rs`, so I'll read those, plus the Python side again from the right directory.

Two open beads look related: sase-295 (editing to a multiplier budget makes admission use the machine limit) and sase-26i. I'll read those, and rerun the patched repro with an explicit path.

The root cause and scope are clear, so I'm writing the plan.

The plan validates, master still has the bug, and the bead hasn't changed. I'll remove my scratch files and hand off to the reviewer.

The handoff is staged. I'll check whether a final declaration is needed.

Yes, we can and should fix this. I've written a small plan for it, and `codex/gpt-6.3-astra` will review it and then propose it to you. Nothing is fixed yet, so sase-29d stays open.

**What went wrong:** `sase-29b` and `sase-29c` had room to start, but were stuck behind `sase-299` and `sase-29a`, which had a `0.5x` capacity.
- **Real limit:** `0.5x` of 32 is 16 units, and 20 were in use, so those two were right to wait.
- **What the others saw:** a bug drops the `0.5x` when one agent reads another's queue record. Everyone behind saw a limit of 32, assumed `sase-299` was about to start, and waited for it.

I reproduced this with the real scanner, and a trial fix cleared it. The timeline fits too: `sase-29a` and `sase-299` were withdrawn at 12:09:13 and 12:09:17, and two dev agents that had waited an hour started at 12:09:21 and 12:09:24.

**What the plan does:**
- Corrects the check that drops the multiplier, which is one condition.
- Takes an agent's capacity settings from one place, which also finishes `sase-295`, where editing a queued agent from `3` to `0.6x` blocks the queue the same way.
- Adds tests that every agent reads a queued agent's limit the way that agent does.

**Overlap with `sase-292`:** its approved plan already includes the same one-condition fix, but that hadn't landed when I last checked, at about 12:41. My plan works whichever lands first.

**Until the fix is installed:** use a plain number such as `%q:16` instead of `0.5x`. Agents already queued at that point need a relaunch to pick it up.
