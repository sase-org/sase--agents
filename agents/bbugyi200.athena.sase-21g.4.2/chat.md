# Chat History - ace-run (sase-21g.4.2)

- **TIMESTAMP:** 2026-12-19 14:05:19 EST
- **MODEL:** muse/muse-spark-1.3-contributor
- **AGENT:** sase-21g.4.2

## Prompt

#gh:gh_sase-org__sase
%id(2, clan=sase-21g.4, bead=sase-21g.4.2)
%model:@medium
%auto
Can you complete the work for bead sase-21g.4.2? The bead is already reserved for you and assigned to your agent
name: it was set to status=in_progress before you started reading this, either by the `sase bead work` launch
checkpoint or by the runtime promoting an ad-hoc wait-time claim. Do not set the status by hand. If the host
notice says the bead was already closed when this run started, the run is attached to the closed bead. Only the
host notice tells you that; if `sase bead read` shows a closed bead and no host notice said so, you copied the
wrong ID — re-copy `sase-21g.4.2` from this prompt before concluding anything. Check
whether the earlier work landed before redoing anything. Only when the host notice said the bead was already
closed and the work is genuinely unfinished, run `sase bead open sase-21g.4.2` first. Otherwise never run
`sase bead open` on your own bead: it demotes an `in_progress` bead back to `open`. To view a bead, run
`sase bead read sase-21g.4.2 -r "<why you need this bead>"`. Read its
description and design file with `sase bead read sase-21g.4.2 -r "Need the phase scope and design file"`, do the work, and close only this bead with
`sase bead close sase-21g.4.2 --note "<what you verified>"`. Honor the epic's DECISIONS shown by
`sase bead read`; they are final, and only memory notes they authorize may be edited. Before closing, run
`sase bead epic-symbols sase-21g.4.2`. If this phase still has `--epic-symbol` entries, resolve each symbol or
re-key the Justfile line to a still-open bead (the parent epic or a later phase). `sase bead close` refuses while
leftovers remain; they go stale the instant this phase closes and turn unrelated agents' `just check` red. Closing
an assigned phase bead is unaffected by the parent-close descendant guard. Do NOT close the parent epic or any ancestor plan bead. Any instruction in a phase
description or child plan to close an ancestor is preparation and evidence for that ancestor's land agent, not
authorization for a phase worker. Do not create beads yourself: record discovered follow-up work as a
`PROPOSED FOLLOW-UP:` entry via
`sase bead note sase-21g.4.2 'PROPOSED FOLLOW-UP: <one-line summary — detail>'`; the epic's land agent triages
these into task beads. A check failure that reproduces identically on the clean base tree does not keep this bead
open: record it as a `PROPOSED FOLLOW-UP:` entry (citing any task bead that already tracks it) and close anyway;
nothing relaunches a phase left open. Before planning, check the phase's notes: if an earlier agent already
worked this phase and left it open with recorded remaining work, that remainder did not fit one agent, so author
a child epic whose phases each fit one coding agent and whose land agent closes this phase instead of another
single-agent tale unless one coder can clearly finish everything left.

## Response

Done — bead `sase-21g.4.2` is closed and the work is submitted for host commit.

What changed in `sase-bob`:
- [harvest.py](sase/repos/linked/sase-bob/src/bob_sase/harvest.py): session `gate_answered` now outranks stale live records (Queued, no terminal facts); recycled names leave observations untouched; marker fallback uses an explicit empty ID set; direct plan gates keep plan reason without mode upgrade; first child observations show Queued/Failed with `Epic · k/n`; child questions survive missing lookups; direct-to-plan escalation works after parent closure.
- [test_harvest.py](sase/repos/linked/sase-bob/tests/test_harvest.py): 11 new replays plus a strengthened recycled-name test.
- [dispatch.md](sase/repos/linked/sase-bob/docs/dispatch.md): unenforced waits corrected to Needs you, with enforced behavior and observation gaps documented.

Verification: 162 harvest tests pass and ruff is clean. `sase tool run check` stops at 7 mypy errors in untouched files that reproduce identically on clean base `8f0f5f2`, so I recorded them as a `PROPOSED FOLLOW-UP` and closed anyway per the bead instructions. No epic-symbol entries remained.
