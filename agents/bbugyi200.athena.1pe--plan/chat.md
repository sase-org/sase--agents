# Chat History - ace-run (1pe--plan)

- **TIMESTAMP:** 2026-12-21 07:27:38 EST
- **MODEL:** claude/opus
- **AGENT:** 1pe--plan

**Plan:** /home/bryan/.sase/plans/202612/bob_plan_coder_bead_inheritance.md


## Proposed Plan Preview

*Plan submitted for review.*

**Plan file:** `/home/bryan/.sase/plans/202612/bob_plan_coder_bead_inheritance.md`

> # Carry Mid-Turn Bead Bindings To Gate-Launched Plan Coders
> ## Problem
> Three Bob dispatch requests flipped to `failed · ended without a return` on 2026-12-21
> between 07:12 and 07:14 (TUI notifications "Launch of sase-21u failed", "Launch of
> bob-cli-11e failed", plus sase-21q). All three were `sase bob claim` runs
> (`claim_source=cli`, `mode=direct`). Each claiming agent escalated through `/sase_plan`
> and kept its Bob bead open, as the claim instructions say. The human then approved the
> PlanApproval gate, and the `--code` coder implemented the plan and landed a commit
> (`Commit expectation: met · 1 commit`). Nobody recorded `sase bead return` or closed the
> bead, so the beads are still OPEN. sase-bob harvest is behaving correctly: a settled run

*See full plan file for details.*

## Prompt

#gh:gh_sase-org__sase Is this something we can/should fix? If so, use your /sase_plan skill to plan the appropriate changes. See the ^fix-failing-bob-dispatch task in the ~/bob/sase.md file for context. %m:@xlarge

## Response

I'm tracing where the "Launch of … failed / ended without a return" bob-dispatch notification comes from, so I'm opening the sase-bob repo.

Still investigating: I'm finding the dispatch ledger entries for the two failed launches (sase-21u, bob-cli-11e) to see why they were marked "ended without a return".

Locating the ledger DB on disk so I can read the two failed requests' history.

Both beads are still OPEN with no return. Now checking what happened to the worker agents (1pd, 1p0, 1p9) that claimed them.

For comparison, an intake-launched plan-mode request (sase-20s) worked: its coder `sase-20s--code` recorded the return. Checking how that coder learned about its bead.

`create_followup_artifacts` already has code to copy the planner's live `bead_id` into the follow-up. Checking whether that code is newer than yesterday's coder launches.

Still tracing the staged plan-handoff path. The bead was bound to the planner *after* launch (by `sase bob claim`), so I'm checking whether the staged coder creation picks up that late `bead_id`.

The planner dir has `staged_successor_*` files, so the coder came from the staged-handoff delivery path. Reading how that path builds the coder's metadata.

The current code looks like it should carry `bead_id`, and 1pd's runner started after the Dec 20 09:43 reinstall, so stale code doesn't explain it. Reading the live-runner staged branch next.

Still digging: the coder was launched through the staged-handoff/adoption path. I'll inspect the planner's persisted staged-successor record to see whether `bead_id` was in its `base_meta`.

Now finding where the gate answer rebuilds the coder from `plan_gate_turn_agent_meta`.

Gate-approved coders are launched as new processes by the generic gate-turn follow-up launcher. `plan_next_action` only supplies the prompt; it does not supply metadata. Finding that launcher.

I'm checking why the bob_dispatch harvest only marked these three requests failed at 07:12, even though the tick had been running all night.

Before writing the plan, I'm confirming that gate follow-ups are `host_composed` attach children and checking which predecessor dir is available at boot.

I'm checking where `phase_bead_id` and `epic_bead_id` get set during boot, so the inheritance rule won't clobber launch-time associations.

I have the full picture and am writing the plan. The core fix is in sase's boot metadata builder. A smaller hardening change in sase-bob is offered as a reviewer decision.

The plan validates. Proposing it.

Yes, this is a real bug and we should fix it. I've staged a plan for your PlanApproval review.

**What failed:** sase-21u, sase-21q and bob-cli-11e were all claimed with `sase bob claim`. Each agent escalated through `/sase_plan`, kept its Bob bead open as instructed, and you approved the plan. The coder then implemented it and landed a commit. But nobody recorded `sase bead return` or closed the bead, so all three beads are still OPEN. The sase-bob harvest is reporting correctly: a finished run with an open bead and no return is "ended without a return".

**Root cause, in sase:** the coder never learned it owned the bead.

| session | `--plan` | `--review` / `--gate` | `--code` |
|---|---|---|---|
| 1pd | sase-21u | sase-21u | **none** |
| 1p0 | sase-21q | sase-21q | **none** |
| 1p9 | bob-cli-11e | bob-cli-11e | **none** |

- **Where it's lost:** `sase bob claim` attaches the bead to the agent partway through its turn by writing `bead_id` into its `agent_meta.json`. Pipe and gate hops carry that forward, and so do coders launched in-process after an auto-approved plan. A coder launched after a *manual* plan approval is spawned as a separate process, and `build_agent_meta` (`src/sase/axe/run_agent_directive_metadata_build.py`) never copies the bead from its predecessor.
- **Effect:** the coder's `/sase_final` has no assigned bead, so it's never asked whether to close it, and the check that refuses closing without a return never runs.
- **Why earlier Bob plan runs worked:** sase-20s and bob-cli-115 had the same missing `bead_id`. They only succeeded because their planner happened to write a "record the return and close" step into the plan text.

**The plan** (one medium coding task):
1. **sase fix:** coders and other follow-ups launched this way copy `bead_id`, `phase_bead_id` and `epic_bead_id` from their predecessor's metadata. This only happens when the new turn has no bead of its own at launch. Unit tests cover the cases that matter, including this exact regression.
2. **sase-bob hardening, your call:** have the claim instructions and the `bob_claim` skill tell a planner to end its plan with a return-and-close step. I set this to "yes" by default; you can pick "sase only" when you review.

**Not in the plan, and up to you:**
- **The three failed requests:** their ledger state can only move from `failed` to `dropped`, so they won't recover on their own. Their commits landed (e.g. `faf20ae2fa` for sase-21u). Recording returns, closing the beads, or marking the Bob tasks done is your call.
- **The late notifications:** the failures surfaced 13–17 hours after the coders finished. The dispatch tick ran all night, but sase reported these runs as not finished until 07:12. I didn't pin down why; that's a separate question.
