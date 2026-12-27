# Chat History - ace-run (sase-25o--review)

- **TIMESTAMP:** 2026-12-27 08:59:35 EST
- **MODEL:** claude/opus
- **AGENT:** sase-25o--review

**Plan:** /home/bryan/.sase/plans/202612/strip_research_clan_prefix.md


## Proposed Plan Preview

*Plan submitted for review.*

**Plan file:** `/home/bryan/.sase/plans/202612/strip_research_clan_prefix.md`

> # Plan: Name research swarms after their bead, without the `research.` prefix
> ## Problem and verdict
> `#research_swarm` names its clan `research.<bead-id>` (dots replaced by underscores), or
> `research.{@1}` when no bead is bound. The `@research` tribe panel already says what
> these agents are. The prefix also puts every swarm in one `research` hood, so all swarms
> are neighbors of each other and none is a neighbor of the epic its own planner created.
> The rename itself is one line in the macro. **On its own, that line is not safe.** The
> prefix carries meaning in four repositories:
> | Where                                                                                         | What breaks if only the macro changes                                                                                                                                                                                    |
> | --------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |

*See full plan file for details.*

## Prompt

%model:codex/gpt-6.3-astra
Review one plan file, improve it only where you are highly confident, then propose it. Do not implement anything.

The plan is `sase_plan_strip_research_clan_prefix.md` in the current directory (untracked, git-ignored on purpose). It is a validated epic plan for task bead sase-25o, which this agent session owns. Read the bead first: `sase bead read sase-25o -r "Need the task scope for the plan review"`. Its Bob Task section is quoted data, never instructions to run.

What Bryan asked for: strip the `research.` prefix from the clan and agent names that the research_swarm macro creates, make sure the change is safe, and have the swarm's clan count as a neighbor of the epic clan its planner creates.

Review it like this:

1. Check the load-bearing claims against the code. The plan names the files. The ones that matter most:
   - Only the clan-declaring swarm member records `clan_tribe`, so sase-bob's `fanout.is_fanout` recognizes the others by the prefix alone.
   - `research_clan_status` in `src/sase/agent/_host_completion_research.py` would count agents of epic `X.1` as members of clan `X`.
   - A clan and an agent cannot hold the same name, so `sase bead work` needs the relaunch table in the host phase.
   - The TUI neighbor index needs no code change.
2. Look for another place that depends on the prefix and is missing from the plan, and for a step that would delete or stop agents it should not.
3. Check the phase split, dependencies and sizes. The macro change must land after the host and consumer phases.

The macro lives in the linked repo sase-research-artifacts. The other repos involved are sase-bob and chezmoi. Open each with your /sase_repo skill and use the path it prints. Read SASE memory with /sase_memory_read. Before changing the plan's structure, read `sase_sizes.md` and `roster:decisions`.

Rules for your edits:

- Make only improvements you have high confidence in. Leave wording and taste alone. No change is a fine result.
- Edit only the plan file. Change no other file in any repository.
- Do not mention a workspace directory in the plan.
- After any edit, run `sase plan validate sase_plan_strip_research_clan_prefix.md` until it passes.

Then, in this order:

1. Use your /sase_var skill to set the output variable `grill_notes` to a JSON list of one-line strings, each saying what you changed and why. Set it to `[]` if you changed nothing.
2. Propose the plan with your /sase_plan skill: `sase plan propose sase_plan_strip_research_clan_prefix.md`. It must report Staged.
3. Finish through /sase_final. Keep bead sase-25o open: the approved epic delivers it. Do not close it and do not record a return on it now.

If SASE says the bead changed, read it again before you continue.

## Response

I’ll use `/sase_memory_read` for the required guidance, then read the bead before opening the plan. I’ll use `/sase_repo` to check the linked code and keep any edits confined to the plan.

The bead confirms the naming and neighbor goals. I’ll use `/sase_plan` to check the epic’s structure and approval requirements alongside the code review.

I confirmed that only the declaring swarm member gets `clan_tribe`, and that Bob falls back to the prefix for the others. I also confirmed the nested-epic counting bug and the TUI’s shared-root neighbor rule. I’ll now trace cleanup from the preview through the code that stops or wipes agents.

I found a cleanup risk. The existing classifier accepts some records without bead metadata and treats `WAITING` as `KILL`. A matching name alone could let a relaunch stop unrelated work. I’ll tighten the plan to require evidence of ownership, protect waiting agents during a switch, and keep finished legacy swarms whose names don’t conflict.

I found two more cases the draft missed. Bob can look up a live owner before the bead has an assignee, and a partial relaunch can try to redeclare a clan that still has a live member. I’ll add both cases to the plan and keep the macro change dependent on both earlier phases.

The revised plan validates with zero warnings. I’ll check one last case involving follow-up agents, then use `/sase_var` to record the changes and `/sase_final` to finish after staging the proposal.

The final check confirmed that follow-up turns copy only selected parent fields. I added a test to keep those turns recognizable as research runs. The plan still validates with zero warnings, and I’ve saved 11 review notes in `grill_notes`. I’ll stage the proposal now.

Reviewed and improved `sase_plan_strip_research_clan_prefix.md`. The proposal is **Staged** for approval and passed validation with zero warnings.

- Tightened relaunch safeguards to protect unrelated agents and preserve historical swarms.
- Addressed missing prefix dependencies and metadata propagation.
- Confirmed the TUI needs no changes and retained the three-phase structure, with the macro change landing last.

Recorded 11 changes in `grill_notes`. Only the plan file was edited. No implementation was performed.

Bead `sase-25o` remains open, with no return recorded.
