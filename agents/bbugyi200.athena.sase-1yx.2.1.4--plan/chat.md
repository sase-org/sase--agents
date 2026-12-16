# Chat History - ace-run (sase-1yx.2.1.4--plan)

- **TIMESTAMP:** 2026-12-15 20:09:04 EST
- **MODEL:** claude/opus
- **AGENT:** sase-1yx.2.1.4--plan

**Plan:** /home/bryan/.sase/plans/202612/gate_kill_guard.md


## Proposed Plan Preview

*Plan submitted for review.*

**Plan file:** `/home/bryan/.sase/plans/202612/gate_kill_guard.md`

> - **PARENT:**
>   [202612/rails_reboot_and_gate_fixes.md](202612/rails_reboot_and_gate_fixes.md)
> # Gate kill guard · killing an agent row never kills a live gate turn
> This child epic implements phase `sase-1yx.2.1.4` (gate-kill-guard, dev-f half a) of the
> rails epic `sase-1yx.2.1` (`plan:202612/rails_reboot_and_gate_fixes.md`). Landing this
> epic triggers the upward close cascade, which closes `sase-1yx.2.1.4`. No agent in this
> epic closes `sase-1yx.2.1.4`, `sase-1yx.2.1`, `sase-1yx.2`, `sase-1yx`, or any other
> ancestor.
> Governing decisions: `decisions:rust-core-required`, `decisions:guarded-recipes`,
> `decisions:check-full-is-explicit`, `decisions:global-install-is-human-only`.

*See full plan file for details.*

## Prompt

%auto
#gh:gh_sase-org__sase
%id(4, clan=sase-1yx.2.1, bead=sase-1yx.2.1.4)
%model:@large
%w(sase-1yx.2.1.3, for_epic=false)
%w(bead=sase-1yx.2.1.3)
Can you complete the work for bead sase-1yx.2.1.4? The bead is already reserved for you and assigned to your agent
name: it was set to status=in_progress before you started reading this, either by the `sase bead work` launch
checkpoint or by the runtime promoting an ad-hoc wait-time claim. Do not set the status by hand. If the host
notice says the bead was already closed when this run started, the run is attached to the closed bead. Only the
host notice tells you that; if `sase bead read` shows a closed bead and no host notice said so, you copied the
wrong ID — re-copy `sase-1yx.2.1.4` from this prompt before concluding anything. Check
whether the earlier work landed before redoing anything. Only when the host notice said the bead was already
closed and the work is genuinely unfinished, run `sase bead open sase-1yx.2.1.4` first. Otherwise never run
`sase bead open` on your own bead: it demotes an `in_progress` bead back to `open`. To view a bead, run
`sase bead read sase-1yx.2.1.4 -r "<why you need this bead>"`. Read its
description and design file with `sase bead read sase-1yx.2.1.4 -r "Need the phase scope and design file"`, do the work, and close only this bead with
`sase bead close sase-1yx.2.1.4 --note "<what you verified>"`. Honor the epic's DECISIONS shown by
`sase bead read`; they are final, and only memory notes they authorize may be edited. Before closing, run
`sase bead epic-symbols sase-1yx.2.1.4`. If this phase still has `--epic-symbol` entries, resolve each symbol or
re-key the Justfile line to a still-open bead (the parent epic or a later phase). `sase bead close` refuses while
leftovers remain; they go stale the instant this phase closes and turn unrelated agents' `just check` red. Closing
an assigned phase bead is unaffected by the parent-close descendant guard. Do NOT close the parent epic or any ancestor plan bead. Any instruction in a phase
description or child plan to close an ancestor is preparation and evidence for that ancestor's land agent, not
authorization for a phase worker. Do not create beads yourself: record discovered follow-up work as a
`PROPOSED FOLLOW-UP:` entry via
`sase bead note sase-1yx.2.1.4 'PROPOSED FOLLOW-UP: <one-line summary — detail>'`; the epic's land agent triages
these into task beads. A check failure that reproduces identically on the clean base tree does not keep this bead
open: record it as a `PROPOSED FOLLOW-UP:` entry (citing any task bead that already tracks it) and close anyway;
nothing relaunches a phase left open. Before planning, check the phase's notes: if an earlier agent already
worked this phase and left it open with recorded remaining work, that remainder did not fit one agent, so author
a child epic whose phases each fit one coding agent and whose land agent closes this phase instead of another
single-agent tale unless one coder can clearly finish everything left.
Think this through thoroughly and create a plan using your `/sase_plan` skill. Choose and author the appropriate
tier, validate and revalidate until it passes, then submit it with `sase plan propose` (as the skill instructs)
before making any file changes.


## Response

Reading the bead and epic plan; my phase (gate-kill-guard) has no prior notes, so I'm starting fresh. Next I'll load the planning skill and investigate the kill paths.

Investigating the kill paths now: CLI kill, the gate turn's pid/claim stamping, and next the TUI cleanup planner and the process-tree sweep.

Still mapping the kill paths: now tracing how a gate turn's metadata inherits the creator's scratch key and how the TUI/Rust cleanup planner treats gate rows.

The three investigations agree on the main gaps. Spot-checking the key claims myself before writing the plan.

Plan validates cleanly. Submitting it.

I haven't changed any code yet. This turn produced an epic plan for `sase-1yx.2.1.4` (gate-kill-guard), and it's now staged for your approval. Nothing starts until you approve it. The bead stays in progress: landing the plan's child epic closes it.

**What I found:** several kill paths can take down a live gate's decision run today.
- **Inherited scratch key:** a gate member copies its creator's `launch_scratch_key`. Decision runs and option commands also keep whatever key the answering process had. The kill sweep matches processes by that key, so killing the creator can reach the decision run. It can also reach a follow-up still attached to the decision run.
- **Hidden killable row:** while a decision runs, its workspace claim makes the TUI show a hidden STARTING row. That row carries the decision run's pid and the creator's name. Kill-all and group kills pick it up.
- **Kill-all has no gate check.** In the other bulk kills (marked, group, clan, panel), a gate whose decision is running is sent to "cancel", which refuses. That aborts cleanup for the rest of the batch after the TUI has already sent its kill signal.
- **CLI kill of a gate by its exact name:** while the gate is pending, `sase agent kill <session>--gate` signals the creator.
- **Already safe:** killing by session name never picks a live gate member. The TUI's warning on a direct kill of a settling gate is correct and stays.

**The plan, in three phases:**
1. **`process-guard`** (medium):
   - Gate members stop inheriting the creator's scratch key.
   - Decision runs and option commands get a gate marker in their environment instead.
   - Both the immediate kill signal and the full process sweep skip gate-owned processes and everything under them, unless the kill targets that gate.
   - `sase agent kill` on a pending gate cancels it rather than signalling the creator.
2. **`row-guard`** (medium):
   - The live gate claim no longer creates a row.
   - Every bulk kill skips gates with a running decision, the way it already skips running named procs, without failing the batch.
   - Pending gates still cancel as before.
3. **`exit-proof`** (small): runs once the first two are done.
   - One test with real processes kills the creator every way you can, and checks that the decision run, its command and the follow-up all survive.
   - It also does a docs sweep and records `DEV-CLOSE: dev-f` on `sase-1yx.2`.

The first two phases can run in parallel. The plan makes no sase-core change. Session-name lookup already skips live gate members, and the guard belongs in the Python layer that actually sends signals.

**Out of scope:** a gate that is auto-approved and runs inside the creator's own `sase` command still dies with the creator, but its approved command keeps running.
