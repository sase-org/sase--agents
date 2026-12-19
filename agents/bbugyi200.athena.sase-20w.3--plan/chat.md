# Chat History - ace-run (sase-20w.3)

- **TIMESTAMP:** 2026-12-19 11:43:08 EST
- **MODEL:** muse/muse-spark-1.3-contributor
- **AGENT:** sase-20w.3

## Prompt

%auto
#gh:gh_sase-org__sase
%id(3, clan=sase-20w, bead=sase-20w.3)
%model:@medium
%w(sase-20w.2, for_epic=false)
%w(bead=sase-20w.2)
Can you complete the work for bead sase-20w.3? The bead is already reserved for you and assigned to your agent
name: it was set to status=in_progress before you started reading this, either by the `sase bead work` launch
checkpoint or by the runtime promoting an ad-hoc wait-time claim. Do not set the status by hand. If the host
notice says the bead was already closed when this run started, the run is attached to the closed bead. Only the
host notice tells you that; if `sase bead read` shows a closed bead and no host notice said so, you copied the
wrong ID — re-copy `sase-20w.3` from this prompt before concluding anything. Check
whether the earlier work landed before redoing anything. Only when the host notice said the bead was already
closed and the work is genuinely unfinished, run `sase bead open sase-20w.3` first. Otherwise never run
`sase bead open` on your own bead: it demotes an `in_progress` bead back to `open`. To view a bead, run
`sase bead read sase-20w.3 -r "<why you need this bead>"`. Read its
description and design file with `sase bead read sase-20w.3 -r "Need the phase scope and design file"`, do the work, and close only this bead with
`sase bead close sase-20w.3 --note "<what you verified>"`. Honor the epic's DECISIONS shown by
`sase bead read`; they are final, and only memory notes they authorize may be edited. Before closing, run
`sase bead epic-symbols sase-20w.3`. If this phase still has `--epic-symbol` entries, resolve each symbol or
re-key the Justfile line to a still-open bead (the parent epic or a later phase). `sase bead close` refuses while
leftovers remain; they go stale the instant this phase closes and turn unrelated agents' `just check` red. Closing
an assigned phase bead is unaffected by the parent-close descendant guard. Do NOT close the parent epic or any ancestor plan bead. Any instruction in a phase
description or child plan to close an ancestor is preparation and evidence for that ancestor's land agent, not
authorization for a phase worker. Do not create beads yourself: record discovered follow-up work as a
`PROPOSED FOLLOW-UP:` entry via
`sase bead note sase-20w.3 'PROPOSED FOLLOW-UP: <one-line summary — detail>'`; the epic's land agent triages
these into task beads. A check failure that reproduces identically on the clean base tree does not keep this bead
open: record it as a `PROPOSED FOLLOW-UP:` entry (citing any task bead that already tracks it) and close anyway;
nothing relaunches a phase left open. Before planning, check the phase's notes: if an earlier agent already
worked this phase and left it open with recorded remaining work, that remainder did not fit one agent, so author
a child epic whose phases each fit one coding agent and whose land agent closes this phase instead of another
single-agent tale unless one coder can clearly finish everything left.

## Response

Bridge work for `sase-20w.3` is complete and committed through the final declaration, though the bead itself stays open.

What I built in `sase-bob` is host-aware startup reconciliation. The admission adapter now exposes the exact launch proc's reconciled status (`active`, `finished`, `missing`, `unavailable`) with a fake-backed equivalent, and harvest keeps a submitted launch `Queued` while its proc is active or inside the 60-second reserve-to-ack grace period. That means no hold, notification, acknowledgement, or retry during normal startup. Finished procs without proof, missing evidence past the grace period, invalid timestamps, and unreadable stores all take the safe hold path with one deduplicated alert, and exit zero alone never counts as proof. Proof wins over proc state in the same pass, the reservation stays sticky, a 30-minute fallback stops a stale active proc from hiding failure forever, and legacy gate-backed launches are untouched. Previously proven rows keep progressing through mapping even when the journal shows a legacy release, and stale `held / launch unproven` notes on launched rows get repaired to `Running`, `Needs you`, or `Queued`. Grant-backed `Running` notes age into `Checking` instead of renewing a false heartbeat. I also updated `docs/dispatch.md` with the timing and the two evidence kinds.

Verification stayed green: 159 focused tests passed across `test_harvest.py`, `test_grant_harvest.py`, and the new adapter test, including 8 new tests covering the 95-second startup, the ack gap, lost acks, late proof, stale procs, and stale-note repair. Ruff check and format are clean, and `just _lint-symvision` passes. Two failures reproduce identically on the clean base (`test_core_evaluator_holds_a_blocked_waiting_grant` and `test_research_harvest_grant_proof_and_declined_via_tick`), so I recorded both as `PROPOSED FOLLOW-UP` entries rather than treating them as blockers.

One honest caveat: I couldn't close the bead. `sase bead close` refuses because `origin/master`'s Justfile still carries `--epic-symbol "sase-20w.3(launch_proc_status)"`, and only landing can clear it. The working tree re-keys that row to the still-open parent epic `sase-20w` and adds the `launch_proc_status` URI pragma, so nothing goes stale. The land agent should drop the re-keyed row at landing, when the pragma stands alone, and then close `sase-20w.3`.
