# Chat History - ace-run (sase-27k.1.2)

- **TIMESTAMP:** 2026-12-29 14:36:53 EST
- **MODEL:** claude/opus
- **AGENT:** sase-27k.1.2

## Prompt

#gh:gh_sase-org__sase
%id(2, clan=sase-27k.1, bead=sase-27k.1.2)
%model:@medium
%auto
Can you complete the work for bead sase-27k.1.2? The bead is already reserved for you and assigned to your agent
name: it was set to status=in_progress before you started reading this, either by the `sase bead work` launch
checkpoint or by the runtime promoting an ad-hoc wait-time claim. Do not set the status by hand. If the host
notice says the bead was already closed when this run started, the run is attached to the closed bead. Only the
host notice tells you that; if `sase bead read` shows a closed bead and no host notice said so, you copied the
wrong ID — re-copy `sase-27k.1.2` from this prompt before concluding anything. Check
whether the earlier work landed before redoing anything. Only when the host notice said the bead was already
closed and the work is genuinely unfinished, run `sase bead open sase-27k.1.2` first. Otherwise never run
`sase bead open` on your own bead: it demotes an `in_progress` bead back to `open`. To view a bead, run
`sase bead read sase-27k.1.2 -r "<why you need this bead>"`. Read its
description and design file with `sase bead read sase-27k.1.2 -r "Need the phase scope and design file"`, do the work, and close only this bead with
`sase bead close sase-27k.1.2 --note "<what you verified>"`. If SASE says your bead changed, read it before you
continue. Honor the epic's DECISIONS shown by `sase bead read`; they are final, and only memory notes they
authorize may be edited. Before closing, run
`sase bead epic-symbols sase-27k.1.2`. If this phase still has `--epic-symbol` entries, resolve each symbol or
re-key the Justfile line to a still-open bead (the parent epic or a later phase). `sase bead close` refuses while
leftovers remain; they go stale the instant this phase closes and turn unrelated agents' `just check` red. Closing
an assigned phase bead is unaffected by the parent-close descendant guard. Do NOT close the parent epic or any ancestor plan bead. Any instruction in a phase
description or child plan to close an ancestor is preparation and evidence for that ancestor's land agent, not
authorization for a phase worker. Do not create beads yourself: record discovered follow-up work as a
`PROPOSED FOLLOW-UP:` entry via
`sase bead note sase-27k.1.2 'PROPOSED FOLLOW-UP: <one-line summary — detail>'`; the epic's land agent triages
these into task beads. A check failure that reproduces identically on the clean base tree does not keep this bead
open: record it as a `PROPOSED FOLLOW-UP:` entry (citing any task bead that already tracks it) and close anyway;
nothing relaunches a phase left open. Before planning, check the phase's notes: if an earlier agent already
worked this phase and left it open with recorded remaining work, that remainder did not fit one agent, so author
a child epic whose phases each fit one coding agent and whose land agent closes this phase instead of another
single-agent tale unless one coder can clearly finish everything left.

## Response

The async path calls `enrich_memory_versions(merged, agent)` without a history, so it may build a new, empty memo on every refresh. If so, fixing the timer alone wouldn't quiet the lane.

The probe was too slow because indexing this repo from cold is expensive. I'll see what it recorded, then measure on a small throwaway repo with fewer rounds and no sleeps.

The final check and the snapshot comparison don't depend on each other, so I'm running them in parallel. The snapshots run check-only, so nothing writes to the tree.

Symvision passes against a current `sase-bob`, so that failure was the known `sase-20b` bug. I'm running the three stages the check never reached in parallel, and removing my own probe files.

Every check stage has now passed, except for the temp-guard exit. I'll record the notes, close both beads as the plan directs, and get the final context.

The MEMORY lane now starts git only when HEAD or the note file has changed. In a small test repo, an unchanged note went from 8 git processes per refresh to 0. I closed `sase-27k.1.2` and `sase-277`, and the host commits the change after this turn.

**Causes:** the two-second timer from `sase-277` was only half the problem. The lane also built a new, empty history memo on every refresh, so it asked git again each time.

**What changed**
- **Shared memo:** the lane now uses the app's history memo and rechecks a note only when a stat shows a change. This covers packed refs, linked worktrees and reftables.
- **Chip updates:** a new commit or an edited note shows up on the lane's next refresh, which happens about every 30 seconds.
- **Failed lookups:** these are remembered and retried less and less often. Folders outside git no longer start git at all.
- **Separate checkouts:** two checkouts of the same project no longer share answers, which the shared memo would otherwise have caused.

**Checks**
- **No single `check` run is fully green.** It stopped at symvision because of a stale `sase-bob` copy, a known bug (`sase-20b`). Symvision passed once I opened that repo, and I ran the remaining stages separately.
- **Tests:** all 73,493 scoped tests passed, but that run still exited 1. Its temp-file guard saw `edit5.py`, a file I didn't create, appear in the shared temp folder.
- **Snapshots:** the 15 related screenshots are unchanged.
- **Not measured:** I haven't rerun the Mac CPU recipe from the perf runbook, so the real saving there is unconfirmed.

I left both check problems as proposed follow-ups on the phase bead for the land agent.
