# Chat History - ace-run (sase-22l.3)

- **TIMESTAMP:** 2026-12-21 19:23:13 EST
- **MODEL:** claude/opus
- **AGENT:** sase-22l.3

## Prompt

%auto
#gh:gh_sase-org__sase
%id(3, clan=sase-22l, bead=sase-22l.3)
%model:@medium
%w(sase-22l.1, for_epic=false)
%w(bead=sase-22l.1)
Can you complete the work for bead sase-22l.3? The bead is already reserved for you and assigned to your agent
name: it was set to status=in_progress before you started reading this, either by the `sase bead work` launch
checkpoint or by the runtime promoting an ad-hoc wait-time claim. Do not set the status by hand. If the host
notice says the bead was already closed when this run started, the run is attached to the closed bead. Only the
host notice tells you that; if `sase bead read` shows a closed bead and no host notice said so, you copied the
wrong ID — re-copy `sase-22l.3` from this prompt before concluding anything. Check
whether the earlier work landed before redoing anything. Only when the host notice said the bead was already
closed and the work is genuinely unfinished, run `sase bead open sase-22l.3` first. Otherwise never run
`sase bead open` on your own bead: it demotes an `in_progress` bead back to `open`. To view a bead, run
`sase bead read sase-22l.3 -r "<why you need this bead>"`. Read its
description and design file with `sase bead read sase-22l.3 -r "Need the phase scope and design file"`, do the work, and close only this bead with
`sase bead close sase-22l.3 --note "<what you verified>"`. Honor the epic's DECISIONS shown by
`sase bead read`; they are final, and only memory notes they authorize may be edited. Before closing, run
`sase bead epic-symbols sase-22l.3`. If this phase still has `--epic-symbol` entries, resolve each symbol or
re-key the Justfile line to a still-open bead (the parent epic or a later phase). `sase bead close` refuses while
leftovers remain; they go stale the instant this phase closes and turn unrelated agents' `just check` red. Closing
an assigned phase bead is unaffected by the parent-close descendant guard. Do NOT close the parent epic or any ancestor plan bead. Any instruction in a phase
description or child plan to close an ancestor is preparation and evidence for that ancestor's land agent, not
authorization for a phase worker. Do not create beads yourself: record discovered follow-up work as a
`PROPOSED FOLLOW-UP:` entry via
`sase bead note sase-22l.3 'PROPOSED FOLLOW-UP: <one-line summary — detail>'`; the epic's land agent triages
these into task beads. A check failure that reproduces identically on the clean base tree does not keep this bead
open: record it as a `PROPOSED FOLLOW-UP:` entry (citing any task bead that already tracks it) and close anyway;
nothing relaunches a phase left open. Before planning, check the phase's notes: if an earlier agent already
worked this phase and left it open with recorded remaining work, that remainder did not fit one agent, so author
a child epic whose phases each fit one coding agent and whose land agent closes this phase instead of another
single-agent tale unless one coder can clearly finish everything left.

## Response

Writing the regression test first, so I can confirm it fails on the unfixed code.

Both tests fail for the reported reason: the runner holds fd 3 on the lock and still has the marker. Now the fix.

Focused tests pass. Next is a quick mutation check that the release-before-wait test really guards the fix, then formatting and the full check.

`cp` is aliased to prompt before overwriting, so the restore didn't happen and the file still has the mutation. Restoring it now.

The fix is restored and verified. Running the full check now.

Every stage of the check passed. Recording evidence and closing the phase bead.

Strand escalations no longer hold the code-swap lock for their whole run, so they stop stalling `sase update` (`sase-22h`). `sase-22l.3` is closed, and the host commits the change after this turn.

**Cause:** the escalation launcher hands `sase run` an open lock descriptor. `sase run` ignored it, so the detached agent runner inherited it and kept the lock until it exited.

**Fix (`launch_query` in `src/sase/main/query_handler/_launch.py`):**
- When the handoff marker is present, `sase run` takes over the lock before spawning anything and holds it only for the launch.
- It releases the lock before any wait or restart for a code swap, so it can't deadlock with an update.
- If the lock is refused, or a swap completed since the command started, it retries once in a fresh process. If that isn't possible, it exits with an error and starts no agent.
- A plain `sase run` takes no lock, as before.

While a launch holds the lock, update progress shows it as `sase run`, without the prompt text. I also corrected the module docstrings and added a short paragraph to the update docs.

**Testing:** the new regression tests run the real bootstrap into the launch path with a stand-in runner. Before the fix they failed with the runner holding the lock descriptor; now an exclusive lock succeeds while the runner is still alive. `sase tool run check` passed. I did not test a real escalation launch through the sase-core spawner.

**For the land agent:**
- Escalation agents that are already running keep the lock until they exit, and each host needs an updated SASE install before the fix applies there.
- Two suggestions in `sase-22h` are not done, and I recorded both on the phase bead:
  - closing inherited descriptors in the sase-core spawner, which the plan put out of scope because it overlaps `sase-228`
  - naming the process that holds the lock when no holder record exists
