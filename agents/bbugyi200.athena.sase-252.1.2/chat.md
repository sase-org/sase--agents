# Chat History - ace-run (sase-252.1.2)

- **TIMESTAMP:** 2026-12-26 13:24:23 EST
- **MODEL:** claude/opus
- **AGENT:** sase-252.1.2

## Prompt

#gh:gh_sase-org__sase
%id(2, clan=sase-252.1, bead=sase-252.1.2)
%model:@medium
%auto
Can you complete the work for bead sase-252.1.2? The bead is already reserved for you and assigned to your agent
name: it was set to status=in_progress before you started reading this, either by the `sase bead work` launch
checkpoint or by the runtime promoting an ad-hoc wait-time claim. Do not set the status by hand. If the host
notice says the bead was already closed when this run started, the run is attached to the closed bead. Only the
host notice tells you that; if `sase bead read` shows a closed bead and no host notice said so, you copied the
wrong ID — re-copy `sase-252.1.2` from this prompt before concluding anything. Check
whether the earlier work landed before redoing anything. Only when the host notice said the bead was already
closed and the work is genuinely unfinished, run `sase bead open sase-252.1.2` first. Otherwise never run
`sase bead open` on your own bead: it demotes an `in_progress` bead back to `open`. To view a bead, run
`sase bead read sase-252.1.2 -r "<why you need this bead>"`. Read its
description and design file with `sase bead read sase-252.1.2 -r "Need the phase scope and design file"`, do the work, and close only this bead with
`sase bead close sase-252.1.2 --note "<what you verified>"`. If SASE says your bead changed, read it before you
continue. Honor the epic's DECISIONS shown by `sase bead read`; they are final, and only memory notes they
authorize may be edited. Before closing, run
`sase bead epic-symbols sase-252.1.2`. If this phase still has `--epic-symbol` entries, resolve each symbol or
re-key the Justfile line to a still-open bead (the parent epic or a later phase). `sase bead close` refuses while
leftovers remain; they go stale the instant this phase closes and turn unrelated agents' `just check` red. Closing
an assigned phase bead is unaffected by the parent-close descendant guard. Do NOT close the parent epic or any ancestor plan bead. Any instruction in a phase
description or child plan to close an ancestor is preparation and evidence for that ancestor's land agent, not
authorization for a phase worker. Do not create beads yourself: record discovered follow-up work as a
`PROPOSED FOLLOW-UP:` entry via
`sase bead note sase-252.1.2 'PROPOSED FOLLOW-UP: <one-line summary — detail>'`; the epic's land agent triages
these into task beads. A check failure that reproduces identically on the clean base tree does not keep this bead
open: record it as a `PROPOSED FOLLOW-UP:` entry (citing any task bead that already tracks it) and close anyway;
nothing relaunches a phase left open. Before planning, check the phase's notes: if an earlier agent already
worked this phase and left it open with recorded remaining work, that remainder did not fit one agent, so author
a child epic whose phases each fit one coding agent and whose land agent closes this phase instead of another
single-agent tale unless one coder can clearly finish everything left.

## Response

I've read the phase scope, the epic plan and the lead report. Next I'm looking at how the neighbouring `sase-core` modules are built, so the new restart rule matches them.

I've settled the design: one pure `machine_restart` module holding the two rules (before and after a restart) and the restart record. I'm writing the Rust code now.

The Rust module, its bindings and the Python facade are written, and the 35 new core tests pass. Now I'm running the full `sase-core` gate while building the new core into this workspace's venv.

All 70,897 tests passed. The stage failed only on the temp-leak guard, which saw six new files in the shared `~/.cache/sase/tmp`. I'll check where they came from before calling them unrelated.

The rule for what comes back after a restart is finished, along with the restart record, the Python bindings and a thin facade. Phase `sase-252.1.2` is closed, and SASE commits both repos when this turn ends.

**What it does**
- **Before a restart:** each agent is judged as paused, keeping its place, finishing first, handed over, or needing you, with a plain reason. Agents that someone stopped, or that the restart doesn't touch, get their own groups.
- **After a restart:** the rule follows the plan's table. After a plain reboot or crash, agents that were working stay paused until you continue them. An agent only starts by itself if SASE could read every fact it needs.
- **The record:** only one restart can be active per machine, and an agent is marked "starting" before its launch. If the machine restarts within 10 minutes of a recovery, everything that would have come back is held until you say so.

The code is in `sase_core::machine_restart`, and Python reaches it through `src/sase/core/machine_restart_facade.py`. Nothing calls it yet; the `waiters` and `reboot` phases will.

**Checks**
- **`sase-core`:** the full check passed, including 38 new tests covering every case the plan listed.
- **`sase`:** every lint stage and all 70,897 tests passed, but `sase tool run check` still ended red. Its temp-file guard noticed scratch files that another agent (`sase-23j.1.3`) had written to the shared temp folder during the run. I left them alone and recorded the guard problem as a proposed follow-up on the bead.

**Choices the plan left open**
- A watched command with no follow-up agent is listed under "needs you".
- The 10-minute limit counts from the last recovery start or agent launch, and it applies to planned reboots too. Running `sase reboot` twice in quick succession will therefore hold everything.
