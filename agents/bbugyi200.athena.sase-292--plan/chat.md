# Chat History - ace-run (sase-292)

- **TIMESTAMP:** 2026-12-30 08:48:21 EST
- **MODEL:** claude/opus
- **AGENT:** sase-292

## Pipe Hand-off

# Pipe hand-off

This agent handed the remaining work to its next agent-session member.
Successor: sase-292--review

Reason:

review the c0.6x=12 capacity plan, then propose it

Piped prompt:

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

## Prompt

#gh:gh_sase-org__sase
%id(sase-292, bead=sase-292)
%m:@xlarge
Can you complete the work for task bead sase-292 by running the `sase bead read sase-292 -r "Need the task scope"` command,
reviewing the command's output, doing the work, and then closing the bead by running the
`sase bead close sase-292 --note "<what you verified>"` command? If SASE says your bead changed, read it
before you continue.

If the host notice says the task bead was already closed when this run started, the run is attached to the closed
bead. Only the host notice tells you that; if `sase bead read` shows a closed bead and no host notice said so, you
copied the wrong ID — re-copy `sase-292` from this prompt before concluding anything. Check whether the
earlier work landed before redoing anything. Only when the host notice said the bead was already closed and the
work is genuinely unfinished, run `sase bead open sase-292` first; otherwise never run `sase bead open` on
your own bead, and view it with `sase bead read sase-292 -r "<why you need this bead>"` instead.
The `sase bead close` step is then a safe no-op or the real close.
%q(0.6x) I want you to lead the design on this one. Make sure you design this feature so it is intuitive, reliable, and (last but not least) beautiful! Don't propose your plan yourself. Once it validates, use `/sase_handoff` to have it reviewed by `codex/gpt-6.3-astra`. The reviewer should make only improvements it has high confidence in, use `/sase_var` to set `grill_notes` to a JSON list of one-line strings saying what it changed and why (`[]` if nothing), and then propose the plan. Think this through thoroughly and create a plan using your `/sase_plan` skill. Choose and author the appropriate
tier, validate and revalidate until it passes, then submit it with `sase plan propose` (as the skill instructs)
before making any file changes.


## Response

I've read the bead, the screenshot and the badge code. The screenshot shows `0.6x` resolving to 20.0 instead of 12, so I'm now tracing where the resolved limit comes from before I design the badge.

The Rust core resolves `0.6x` of 20 to 12, so the core isn't the problem. The wrong 20.0 has to come from the machine snapshot the TUI displays, so I'll follow that path next.

The one-line fix restores the right limit and queue order, and no memory note goes stale. Now I'll write the plan.

The plan validates. Handing it to the reviewer now.

The plan for sase-292 is written and validated. I've handed it to `codex/gpt-6.3-astra`, which starts when this turn ends. It will make only high-confidence edits, set `grill_notes`, and then propose the plan to you. No source files have changed, and the bead stays open for the coder.

**The design**
- An agent queued with `%q:0.6x` on a machine limited to 20 will show `c0.6x=12`, so you can compare it directly with a neighbour showing `c3`.
- The same badge appears on clan rows, the queue ladder, the member lists and the header, for example `3 queued (2 c0.6x=12, 1 c3)`.
- The `c` and `=` are dim, so the two numbers stand out. Gold still means above the machine limit.
- The number follows the limit in effect now, including a temporary override.
- If the limit isn't known, the badge stays `c0.6x`. That includes rows from other machines, which don't report their limit.

**A bug the plan also fixes**
- In your screenshot, `0.6x` of 20 resolves to 20 instead of 12, and the header counts those two agents as `c20`. Without a fix, the new badge would have read `c0.6x=20`.
- The multiplier is lost whenever a process reads the shared scan cache instead of scanning for itself.
- It also affects which agents start. I reproduced a `0.6x` agent that couldn't start being ranked first, which blocked a default agent behind it that had room.
- A trial of the one-line fix, applied only in memory, restored the correct limit and order.

Agents already queued when this is installed keep the old behavior until they start or are relaunched.
