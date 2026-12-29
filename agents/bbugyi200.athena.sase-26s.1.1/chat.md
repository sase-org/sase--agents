# Chat History - ace-run (sase-26s.1.1)

- **TIMESTAMP:** 2026-12-28 19:00:56 EST
- **MODEL:** claude/opus
- **AGENT:** sase-26s.1.1

## Prompt

#gh:gh_sase-org__sase
%id(sase-26s.1.1, bead=sase-26s.1.1)
%clan(sase-26s.1, tribe=epic, summary_script=sase_clan_summary_epic)
%model:@medium
%auto
Can you complete the work for bead sase-26s.1.1? The bead is already reserved for you and assigned to your agent
name: it was set to status=in_progress before you started reading this, either by the `sase bead work` launch
checkpoint or by the runtime promoting an ad-hoc wait-time claim. Do not set the status by hand. If the host
notice says the bead was already closed when this run started, the run is attached to the closed bead. Only the
host notice tells you that; if `sase bead read` shows a closed bead and no host notice said so, you copied the
wrong ID — re-copy `sase-26s.1.1` from this prompt before concluding anything. Check
whether the earlier work landed before redoing anything. Only when the host notice said the bead was already
closed and the work is genuinely unfinished, run `sase bead open sase-26s.1.1` first. Otherwise never run
`sase bead open` on your own bead: it demotes an `in_progress` bead back to `open`. To view a bead, run
`sase bead read sase-26s.1.1 -r "<why you need this bead>"`. Read its
description and design file with `sase bead read sase-26s.1.1 -r "Need the phase scope and design file"`, do the work, and close only this bead with
`sase bead close sase-26s.1.1 --note "<what you verified>"`. If SASE says your bead changed, read it before you
continue. Honor the epic's DECISIONS shown by `sase bead read`; they are final, and only memory notes they
authorize may be edited. Before closing, run
`sase bead epic-symbols sase-26s.1.1`. If this phase still has `--epic-symbol` entries, resolve each symbol or
re-key the Justfile line to a still-open bead (the parent epic or a later phase). `sase bead close` refuses while
leftovers remain; they go stale the instant this phase closes and turn unrelated agents' `just check` red. Closing
an assigned phase bead is unaffected by the parent-close descendant guard. Do NOT close the parent epic or any ancestor plan bead. Any instruction in a phase
description or child plan to close an ancestor is preparation and evidence for that ancestor's land agent, not
authorization for a phase worker. Do not create beads yourself: record discovered follow-up work as a
`PROPOSED FOLLOW-UP:` entry via
`sase bead note sase-26s.1.1 'PROPOSED FOLLOW-UP: <one-line summary — detail>'`; the epic's land agent triages
these into task beads. A check failure that reproduces identically on the clean base tree does not keep this bead
open: record it as a `PROPOSED FOLLOW-UP:` entry (citing any task bead that already tracks it) and close anyway;
nothing relaunches a phase left open. Before planning, check the phase's notes: if an earlier agent already
worked this phase and left it open with recorded remaining work, that remainder did not fit one agent, so author
a child epic whose phases each fit one coding agent and whose land agent closes this phase instead of another
single-agent tale unless one coder can clearly finish everything left.

## Response

Nobody has fixed this on `sase-core` master yet, so I'm reading the rest of the rebuild and probe paths before making the change.

Now the remaining bits I need: the status and verify paths, the `queries.rs` mismatch path, the existing newer-version test, and the exact v3 schema for a real fixture.

The cause matches the plan: both in-place paths run the v4 DDL before anything reads the stored version. I'm implementing the version check inside the write transaction now.

Core change is in. Now the tests, using a real version 3 file: the exact table definitions from before `0e5a6694`, with rows made deliberately stale so that reusing any of them fails the test.

The full `sase-core` gate passed (11m42s, after a 29-minute queue). Next I'll check how the pin moves when `sase` itself has no edits, then load the finalizer.

Now the `sase` gate. It also builds this workspace's extension, which lets me try the fix on a throwaway copy of a real stuck cache.

Bead caches stuck on the old version now rebuild themselves the next time they're used. I've submitted commits for `sase-core` and `sase`. They land after this turn ends, together with the core pin move, and then `sase-26s.1.1` closes.

**Cause:** `sase-core` applied the new table definitions before checking which version the cache file was. On a version 3 file that step failed with `no such column: works_on`, so the cache never upgraded and every read replayed the full history.

**Fix, in `store.rs`:**
- **Older cache:** the version is now checked first, inside the write transaction, and an older cache gets fresh tables in the same file. If several processes race, only the first one recreates them.
- **Newer cache:** a cache with a newer schema or reducer version is left alone, and the older process replays instead.

**Checks:**
- **Real data:** on a copy of a stuck cache from athena (9,743 beads), the first read took about 1.3 s of CPU and later reads 0.02 s. The upgrade also held up with four processes racing while a fifth kept the file open.
- **Tests:** new tests start from the real version 3 tables and cover the first read, the first mutation, racing readers and newer caches.
- **Full gate:** it passes in both repos. The first `sase` run failed at `symvision` only because `sase-bob` wasn't open in this workspace. I recorded that misleading error as a proposed follow-up on the bead.

**Until everything is updated:** a process still running the old core can set an upgraded cache back to version 3. The new core rebuilds it on the next use, so expect an occasional extra rebuild until those processes restart.

I also corrected the cache paragraph in the bead storage reference and noted the fix on `sase-26h.1`, where the bug was first reported.
