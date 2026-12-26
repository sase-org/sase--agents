# Chat History - ace-run (sase-252.1.3)

- **TIMESTAMP:** 2026-12-26 12:32:40 EST
- **MODEL:** claude/opus
- **AGENT:** sase-252.1.3

## Prompt

#gh:gh_sase-org__sase
%id(3, clan=sase-252.1, bead=sase-252.1.3)
%model:@small
%auto
Can you complete the work for bead sase-252.1.3? The bead is already reserved for you and assigned to your agent
name: it was set to status=in_progress before you started reading this, either by the `sase bead work` launch
checkpoint or by the runtime promoting an ad-hoc wait-time claim. Do not set the status by hand. If the host
notice says the bead was already closed when this run started, the run is attached to the closed bead. Only the
host notice tells you that; if `sase bead read` shows a closed bead and no host notice said so, you copied the
wrong ID — re-copy `sase-252.1.3` from this prompt before concluding anything. Check
whether the earlier work landed before redoing anything. Only when the host notice said the bead was already
closed and the work is genuinely unfinished, run `sase bead open sase-252.1.3` first. Otherwise never run
`sase bead open` on your own bead: it demotes an `in_progress` bead back to `open`. To view a bead, run
`sase bead read sase-252.1.3 -r "<why you need this bead>"`. Read its
description and design file with `sase bead read sase-252.1.3 -r "Need the phase scope and design file"`, do the work, and close only this bead with
`sase bead close sase-252.1.3 --note "<what you verified>"`. If SASE says your bead changed, read it before you
continue. Honor the epic's DECISIONS shown by `sase bead read`; they are final, and only memory notes they
authorize may be edited. Before closing, run
`sase bead epic-symbols sase-252.1.3`. If this phase still has `--epic-symbol` entries, resolve each symbol or
re-key the Justfile line to a still-open bead (the parent epic or a later phase). `sase bead close` refuses while
leftovers remain; they go stale the instant this phase closes and turn unrelated agents' `just check` red. Closing
an assigned phase bead is unaffected by the parent-close descendant guard. Do NOT close the parent epic or any ancestor plan bead. Any instruction in a phase
description or child plan to close an ancestor is preparation and evidence for that ancestor's land agent, not
authorization for a phase worker. Do not create beads yourself: record discovered follow-up work as a
`PROPOSED FOLLOW-UP:` entry via
`sase bead note sase-252.1.3 'PROPOSED FOLLOW-UP: <one-line summary — detail>'`; the epic's land agent triages
these into task beads. A check failure that reproduces identically on the clean base tree does not keep this bead
open: record it as a `PROPOSED FOLLOW-UP:` entry (citing any task bead that already tracks it) and close anyway;
nothing relaunches a phase left open. Before planning, check the phase's notes: if an earlier agent already
worked this phase and left it open with recorded remaining work, that remainder did not fit one agent, so author
a child epic whose phases each fit one coding agent and whose land agent closes this phase instead of another
single-agent tale unless one coder can clearly finish everything left.

## Response

I've read the cleanup classifier and the hijack ledger. Next I'm checking how `epic_rearm` and the epic launch path use them, then I'll make held phases `PRESERVE`.

Design settled: classification will ask the hijack ledger first, so any phase, land agent, session member or assigned retry under an active hold is kept and named in the preview. Writing it now.

The 142s run stopped at three failures. I'll look at each one directly, and run the test groups in parallel from here on.

The doctor failures are gone: the venv had an old core build. Next I'll look at the 18 setup errors and fix my two test mistakes.

Docs are updated. Rerunning the ordering comparison with both halves in parallel, plus the formatter.

`sase-bob` simply isn't checked out in this workspace, so symvision has nothing to compare those pragmas with. I'll open it through `sase repo`, then see which remaining stages can run side by side.

The full lane is green: 13,103 passed, 8 skipped. With the stages I ran separately, every `just check` stage has now passed. Cleaning up my temp files, recording the follow-up and closing the bead.

`sase bead work` no longer deletes and relaunches a phase whose agent is held for recovery. I've closed `sase-252.1.3`, and the host commits the change when this turn ends.

**The bug:** a hijacked agent has a `done.json`, so cleanup treated it as finished. Bead work now checks the hijack ledger first. It keeps the slot if an active hijack covers the phase, the land agent, a session member or the retry assigned to the bead.

**What you'll see:**
- **Preview:** a held agent shows as `PRESERVE (HELD)` with the command to continue it, for example `sase agent recover -a continue sase-1.2`. The epic's dead waiting agents still launch, both by hand and through `epic_rearm`.
- **Nothing to launch:** if holds leave nothing to launch, the command says so and names the held agents. Task beads follow the same rules.
- **Hold continued during a launch:** the rest of the epic still launches. Before, this would have aborted the whole launch.
- **Hold dismissed during a launch:** the launch stops and asks for a rerun, and nothing is deleted.

I also fixed a small race in the ledger: listing active hijacks could come back empty if one record settled during the read, which would have hidden every other hold.

**Checks:** the full test lane passed (13,103 passed, 8 skipped). Of the 23 new tests in `test_cli_work_held_phase.py`, 21 fail when the ledger lookup is disabled.

`sase tool run check` itself stopped at the symvision step because `sase-bob` wasn't checked out in this workspace. I opened it and ran the remaining steps one by one, and they all pass. There is no single green `check` run on record.

**For later phases:**
- The hold wording is in `_hold_detail` in `src/sase/bead/cli_work_cleanup_holds.py`, where the `pause` phase can add its reboot label.
- I left one proposed follow-up on the bead: pytest loses some shared fixtures when test files from different folders are passed in alternating order. This change didn't cause it.
