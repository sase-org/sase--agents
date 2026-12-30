# Chat History - ace-run (sase-292--review)

- **TIMESTAMP:** 2026-12-30 08:56:00 EST
- **MODEL:** claude/opus
- **AGENT:** sase-292--review

**Plan:** /home/bryan/.sase/plans/202612/capacity_multiplier_units.md


## Proposed Plan Preview

*Plan submitted for review.*

**Plan file:** `/home/bryan/.sase/plans/202612/capacity_multiplier_units.md`

> - **BEAD:** sase-292
> # Plan: Show what an `<N>x` capacity comes to, as `c0.6x=12`
> ## Problem
> An agent launched with `%q:0.6x` shows `c0.6x` on its row. The agent beside it shows
> `c3`. To compare them you have to know the machine's limit and multiply.
> The screenshot on the bead also shows a second problem. On a machine with a limit of 20,
> `0.6x` is 12 units. The TUI says 20 in three places:
> - the detail pane says `capacity budget 0.6x (20.0)`
> - the queue ladder says `4.0 free`, when 16 units are in use and only 12 are allowed
> - the header says `3 queued (2 c20, 1 c3)`, so it counts both `0.6x` agents as having no

*See full plan file for details.*

## Prompt

%model:codex/gpt-6.3-astra
#fork:sase-292
%macros_enabled:false
Review and then propose the implementation plan for task bead sase-292. The plan is written and validated. It is in the file sase_plan_capacity_multiplier_units.md at the root of this workspace. Read that file in full first. Do not implement anything in this turn, and do not change any file other than the plan.

Background:
- The bead asks for agent rows to show `c<N>x=<M>` (for example `c0.6x=12`) when the `<N>x` capacity syntax is used. Bryan asked for a design that is intuitive, reliable and beautiful. Run `sase bead read sase-292 -r "<why>"` for the exact scope. Its attached screenshot is linked in the bead's note.
- The plan also fixes a bug that would make the new number wrong. `resolve_authored_queue_capacity_multiplier` in src/sase/macro/queue_directive.py drops the multiplier when `queue_capacity` is present but null, and the shared scan cache always writes it as null. I reproduced this: after a cache round trip a 0.6x agent on a limit of 20 gets limit 20 instead of 12, is ranked first as startable, and blocks a default agent behind it with `queue-order`. Treating null as absent, patched in at runtime, restored the correct limit and order. No source file has been changed.
- The Rust binding `resolve_queue_capacity_multiplier` already exists in the pinned sase-core, so the plan needs no sase-core change.

What to do:
1. Check the plan against the code it names. Look for wrong file or symbol names, missed places that draw or cache the capacity badge, wrong claims about behavior, gaps in the tests, and anything unclear to a coder who has only the plan.
2. Change the plan only where you have high confidence that the change is an improvement. Do not restyle it, widen its scope, or swap a design choice for one you merely prefer. Changing nothing is a fine result.
3. Do not mention any workspace directory in the plan. Read `sase_sizes.md` and `roster:decisions` with your sase_memory_read skill if you change the size or a governing decision. Keep `tier: tale` unless you are confident it is wrong.
4. Run `sase plan validate sase_plan_capacity_multiplier_units.md` again after any edit, until it passes.
5. Use your sase_var skill to set the output variable `grill_notes` to a JSON list of one-line strings. Each string says what you changed and why. Use `[]` if you changed nothing.
6. After that, propose the plan with `sase plan propose sase_plan_capacity_multiplier_units.md`, as your sase_plan skill describes, and finish through your sase_final skill. Do not close the bead: the coder who implements the approved plan does that.
%macros_enabled:true

## Response

I’ll read the full plan first, then check it against the bead, the code, and the tests. I’ll use the SASE memory and plan skills for the review, then the variable and finalization skills to record any edits and submit the proposal.

The screenshot matches the plan’s diagnosis. I also found a case where the header and ladder can disagree. The header recognizes a multiplier when the snapshot restores an implicit integer beside it, while the ladder checks the integer first. I’ll verify that path and check how the selected detail pane refreshes.

I reproduced both issues in memory. After a JSON round trip, the `0.6x` agent’s limit changed from 12 to 20 and the default agent was blocked. I also saw the ladder omit a `1.5x` badge that the header showed. I’ll add regression checks for both, plus a check that changing the limit updates the open detail pane without moving the selection.

The revised plan validates with zero warnings. I also confirmed that a selected turn can keep a stale sibling badge in its cached member list. The plan now covers that cache and preserves the existing header, inspector, and tooltip formats. I’ll do a final consistency check before recording `grill_notes` and proposing it.

Reviewed and revised the sase-292 plan. **Validation passed with zero warnings**, and the proposal is staged for approval.

I preserved the `c0.6x=12` design and medium tale tier. The revisions address a missing ladder badge, stale member-list caches, live limit changes, and stronger regression tests for the admission bug.

All changes are recorded in `grill_notes`. Only the plan was edited. The bead remains open for implementation after approval.
