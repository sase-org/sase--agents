# Chat History - ace-run (sase-1yx.6--plan)

- **TIMESTAMP:** 2026-12-16 10:48:29 EST
- **MODEL:** claude/opus
- **AGENT:** sase-1yx.6--plan

**Plan:** /home/bryan/.sase/plans/202612/bob_loop_epic3_enforcement.md


## Proposed Plan Preview

*Plan submitted for review.*

**Plan file:** `/home/bryan/.sase/plans/202612/bob_loop_epic3_enforcement.md`

> - **PARENT:** [202612/bob_loop_umbrella.md](202612/bob_loop_umbrella.md)
> # Bob loop epic 3 · enforcement
> This is the child epic of umbrella phase `sase-1yx.6`
> (`plan:202612/bob_loop_umbrella.md`, phase `enforcement`). Its land agent closes it,
> which closes `sase-1yx.6` through the phase cascade. Rollout-3 (`sase-1yx.7`) is the
> only place any of this goes live.
> ## What Bryan gets (after rollout-3, not before)
> 1. **No launch gate.** `#agent` on an open task in a dispatchable project launches by
>    itself, under caps he controls: 12 per New York day, 5 per tick, and a hold at 8
>    unreviewed returns. An open dependency, a paused bridge or a tripped incident holds

*See full plan file for details.*

## Prompt

%auto
#gh:gh_sase-org__sase
%id(6, clan=sase-1yx, bead=sase-1yx.6)
%model:@xlarge
%w(bead=sase-1yx.2)
%w(bead=sase-1yx.4)
Can you complete the work for bead sase-1yx.6? The bead is already reserved for you and assigned to your agent
name: it was set to status=in_progress before you started reading this, either by the `sase bead work` launch
checkpoint or by the runtime promoting an ad-hoc wait-time claim. Do not set the status by hand. If the host
notice says the bead was already closed when this run started, the run is attached to the closed bead. Only the
host notice tells you that; if `sase bead read` shows a closed bead and no host notice said so, you copied the
wrong ID — re-copy `sase-1yx.6` from this prompt before concluding anything. Check
whether the earlier work landed before redoing anything. Only when the host notice said the bead was already
closed and the work is genuinely unfinished, run `sase bead open sase-1yx.6` first. Otherwise never run
`sase bead open` on your own bead: it demotes an `in_progress` bead back to `open`. To view a bead, run
`sase bead read sase-1yx.6 -r "<why you need this bead>"`. Read its
description and design file with `sase bead read sase-1yx.6 -r "Need the phase scope and design file"`, do the work, and close only this bead with
`sase bead close sase-1yx.6 --note "<what you verified>"`. Honor the epic's DECISIONS shown by
`sase bead read`; they are final, and only memory notes they authorize may be edited. Before closing, run
`sase bead epic-symbols sase-1yx.6`. If this phase still has `--epic-symbol` entries, resolve each symbol or
re-key the Justfile line to a still-open bead (the parent epic or a later phase). `sase bead close` refuses while
leftovers remain; they go stale the instant this phase closes and turn unrelated agents' `just check` red. Closing
an assigned phase bead is unaffected by the parent-close descendant guard. Do NOT close the parent epic or any ancestor plan bead. Any instruction in a phase
description or child plan to close an ancestor is preparation and evidence for that ancestor's land agent, not
authorization for a phase worker. Do not create beads yourself: record discovered follow-up work as a
`PROPOSED FOLLOW-UP:` entry via
`sase bead note sase-1yx.6 'PROPOSED FOLLOW-UP: <one-line summary — detail>'`; the epic's land agent triages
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

Reading the epic plan and predecessor state before I write the child epic plan for epic 3 (enforcement).

Now mapping the code surfaces epic 3 builds on (sase-core, sase, sase-bob, bob-cli, bob-plugins) before writing the child epic plan.

Still mapping: checking rollout-2's live state (rule 8 scales epic 3's scope to epic 2's real use), then I'll write the plan.

Mostly done mapping. Spot-checking a few core seams (launch journal pattern, finalizer bead-decision policy, TaskTriage reconcile) so the phase specs are precise.

I have what I need. Writing the child epic plan now (12 phases across sase-core, sase, sase-bob, bob-cli, bob-plugins; everything lands inert behind default-off switches).

I wrote the child epic plan for epic 3 (enforcement) and proposed it; the proposal is staged. Under `child_plans = auto` it starts with its defaults when this turn ends. I left `sase-1yx.6` open on purpose. The child epic's land agent closes it once epic 3 lands, the same way `sase-1yx.4` closed. Nothing in the workspace changed apart from the proposed plan file, so this turn needs no commit.

**Where things stand.** Epic 2 is built but not live. Rollout-2 (`sase-1yx.5`) is still running, so there have been no live dispatches yet. Following the umbrella's rule 8, the plan builds the safety guarantees first and defers polish tuned to real use. Rollout-2 can install the newest sase and sase-bob code, so every new behavior lands switched off.

**What the plan builds (12 phases across sase-core, sase, sase-bob, bob-cli and bob-plugins):**
- **Approved launch.** The bridge records a launch grant (who, how, request ID, generation, time) in a journal kept on athena, not in the bead store. Nothing in the bead store, no task type and no agent can grant a launch, and agents are refused outright.
  - Launches are checked on the TaskTriage tick: pause switch, open dependencies, the bridge's own status report, the hold at 8 unreviewed, 12 a day and 5 a tick.
  - A launch whose start can't be confirmed stays held and is never resubmitted.
  - It sits behind a new beta flag, `approved_launch`. The umbrella asked for this flag, so it stays after this epic lands; rollout-3 turns it on.
- **Dependency check on every task launch.** `sase bead work`, the launch submitter, the TUI and TaskTriage will refuse a task with an open dependency. This is the one change not behind a switch: the umbrella calls it a fix, and it goes live at the next sase install.
- **The return contract.** A worker records its result with a new `sase bead return` command: outcome, summary, a "Check it" line, and evidence or a reason there is none.
  - A task type can opt in with `close.require_evidence`, and the bead is marked at creation, so every close path enforces it.
  - `sase final submit` and `sase final prepare` refuse a close without a return while the worker is still alive.
  - A missing return shows Failed, never "Review · thin".
- **Honest Review.** A new sase API reports whether a named agent's run actually finished. Review appears only when its finalizers succeeded and no gate is pending; a finalizer failure shows Failed.
- **Card actions.** New bob verbs `accept`, `drop` and `redo` refuse agents and are safe to repeat. The Agent Card gets `↵` Accept & close, `r` Request changes and `d` Drop behind an off switch. Request changes shows the destination project and 🔒/🌐 before sending, because the feedback becomes text in a new bead.
- **The authority handoff.** A one-time `sase bob dispatch handoff` command plus a runbook for rollout-3. It refuses while any launch gate is pending, flips authority exactly once, and can revert. Replay tests prove one request can never be launched twice.
- **Cross-repo proof phase.** It checks the umbrella's four exit criteria with a real bob and sase built from source: no close without a return, no Review after a finalizer failure, one launch authority under replay, and a redo that keeps history.

**What rollout-3 will do.** The land agent will leave a ROLLOUT MANIFEST note on `sase-1yx.6` with the switch order:
1. Turn on the return rules (`bob_sase.enforcement.enabled`).
2. Turn on the card actions.
3. Wait until no launch gate is pending.
4. Turn on the `approved_launch` flag.
5. Run `handoff --apply`.

The plan also covers four epic 2 follow-ups (#29, #35, #34/#36, and part of #38) and lists what it deliberately leaves out.
