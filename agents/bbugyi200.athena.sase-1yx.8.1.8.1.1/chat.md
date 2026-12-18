# Chat History - ace-run (sase-1yx.8.1.8.1.1)

- **TIMESTAMP:** 2026-12-17 22:45:54 EST
- **MODEL:** muse/muse-spark-1.3-contributor
- **AGENT:** sase-1yx.8.1.8.1.1

## Prompt

#gh:gh_sase-org__sase
%id(sase-1yx.8.1.8.1.1, bead=sase-1yx.8.1.8.1.1)
%clan(sase-1yx.8.1.8.1, tribe=epic, summary_script=sase_clan_summary_epic)
%model:@medium
%auto
Can you complete the work for bead sase-1yx.8.1.8.1.1? The bead is already reserved for you and assigned to your agent
name: it was set to status=in_progress before you started reading this, either by the `sase bead work` launch
checkpoint or by the runtime promoting an ad-hoc wait-time claim. Do not set the status by hand. If the host
notice says the bead was already closed when this run started, the run is attached to the closed bead. Only the
host notice tells you that; if `sase bead read` shows a closed bead and no host notice said so, you copied the
wrong ID — re-copy `sase-1yx.8.1.8.1.1` from this prompt before concluding anything. Check
whether the earlier work landed before redoing anything. Only when the host notice said the bead was already
closed and the work is genuinely unfinished, run `sase bead open sase-1yx.8.1.8.1.1` first. Otherwise never run
`sase bead open` on your own bead: it demotes an `in_progress` bead back to `open`. To view a bead, run
`sase bead read sase-1yx.8.1.8.1.1 -r "<why you need this bead>"`. Read its
description and design file with `sase bead read sase-1yx.8.1.8.1.1 -r "Need the phase scope and design file"`, do the work, and close only this bead with
`sase bead close sase-1yx.8.1.8.1.1 --note "<what you verified>"`. Honor the epic's DECISIONS shown by
`sase bead read`; they are final, and only memory notes they authorize may be edited. Before closing, run
`sase bead epic-symbols sase-1yx.8.1.8.1.1`. If this phase still has `--epic-symbol` entries, resolve each symbol or
re-key the Justfile line to a still-open bead (the parent epic or a later phase). `sase bead close` refuses while
leftovers remain; they go stale the instant this phase closes and turn unrelated agents' `just check` red. Closing
an assigned phase bead is unaffected by the parent-close descendant guard. Do NOT close the parent epic or any ancestor plan bead. Any instruction in a phase
description or child plan to close an ancestor is preparation and evidence for that ancestor's land agent, not
authorization for a phase worker. Do not create beads yourself: record discovered follow-up work as a
`PROPOSED FOLLOW-UP:` entry via
`sase bead note sase-1yx.8.1.8.1.1 'PROPOSED FOLLOW-UP: <one-line summary — detail>'`; the epic's land agent triages
these into task beads. A check failure that reproduces identically on the clean base tree does not keep this bead
open: record it as a `PROPOSED FOLLOW-UP:` entry (citing any task bead that already tracks it) and close anyway;
nothing relaunches a phase left open. Before planning, check the phase's notes: if an earlier agent already
worked this phase and left it open with recorded remaining work, that remainder did not fit one agent, so author
a child epic whose phases each fit one coding agent and whose land agent closes this phase instead of another
single-agent tale unless one coder can clearly finish everything left.

## Response

Bead `sase-1yx.8.1.8.1.1` is done and closed.

What landed in `sase-bob`: a two-project sandbox driver with private `Body Lab` and public `Sase Lab` fixtures, per-store visibility through a sandbox-only `gh` responder, and a real `sase bead work` launch replay with the final spawn intercepted. Reusable helpers live in `tests/e2e/real_sase_sandbox.py`, with coverage in `test_real_sase_sandbox.py` and setup docs in the e2e `README`.

How I checked it: fresh debug `bob` build, source-venv install, then the full `just e2e` lane — 39 passed, including the 3 new sandbox tests. `sase tool run check` is blocked only by 8 `test_harvest` failures that reproduce identically on the clean base tree, so I recorded those as a `PROPOSED FOLLOW-UP` on the bead and closed it anyway.
