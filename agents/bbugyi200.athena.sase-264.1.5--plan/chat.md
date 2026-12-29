# Chat History - ace-run (sase-264.1.5--plan)

- **TIMESTAMP:** 2026-12-29 01:05:19 EST
- **MODEL:** claude/opus
- **AGENT:** sase-264.1.5--plan

# Monitor handoff

This agent delegated the remaining work to a monitor turn.
Monitor ID: sdvqrbyn6bnj
Inspect with: sase monitor show sdvqrbyn6bnj
Monitor turn: sase-264.1.5--mon
Directory: /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_18

Command:

```sh
just check
```

Reason:

Verify before host completion


## Prompt

%auto
#gh:gh_sase-org__sase
%id(5, clan=sase-264.1, bead=sase-264.1.5)
%model:@medium
%w(sase-264.1.4, for_epic=false)
%w(bead=sase-264.1.4)
Can you complete the work for bead sase-264.1.5? The bead is already reserved for you and assigned to your agent
name: it was set to status=in_progress before you started reading this, either by the `sase bead work` launch
checkpoint or by the runtime promoting an ad-hoc wait-time claim. Do not set the status by hand. If the host
notice says the bead was already closed when this run started, the run is attached to the closed bead. Only the
host notice tells you that; if `sase bead read` shows a closed bead and no host notice said so, you copied the
wrong ID — re-copy `sase-264.1.5` from this prompt before concluding anything. Check
whether the earlier work landed before redoing anything. Only when the host notice said the bead was already
closed and the work is genuinely unfinished, run `sase bead open sase-264.1.5` first. Otherwise never run
`sase bead open` on your own bead: it demotes an `in_progress` bead back to `open`. To view a bead, run
`sase bead read sase-264.1.5 -r "<why you need this bead>"`. Read its
description and design file with `sase bead read sase-264.1.5 -r "Need the phase scope and design file"`, do the work, and close only this bead with
`sase bead close sase-264.1.5 --note "<what you verified>"`. If SASE says your bead changed, read it before you
continue. Honor the epic's DECISIONS shown by `sase bead read`; they are final, and only memory notes they
authorize may be edited. Before closing, run
`sase bead epic-symbols sase-264.1.5`. If this phase still has `--epic-symbol` entries, resolve each symbol or
re-key the Justfile line to a still-open bead (the parent epic or a later phase). `sase bead close` refuses while
leftovers remain; they go stale the instant this phase closes and turn unrelated agents' `just check` red. Closing
an assigned phase bead is unaffected by the parent-close descendant guard. Do NOT close the parent epic or any ancestor plan bead. Any instruction in a phase
description or child plan to close an ancestor is preparation and evidence for that ancestor's land agent, not
authorization for a phase worker. Do not create beads yourself: record discovered follow-up work as a
`PROPOSED FOLLOW-UP:` entry via
`sase bead note sase-264.1.5 'PROPOSED FOLLOW-UP: <one-line summary — detail>'`; the epic's land agent triages
these into task beads. A check failure that reproduces identically on the clean base tree does not keep this bead
open: record it as a `PROPOSED FOLLOW-UP:` entry (citing any task bead that already tracks it) and close anyway;
nothing relaunches a phase left open. Before planning, check the phase's notes: if an earlier agent already
worked this phase and left it open with recorded remaining work, that remainder did not fit one agent, so author
a child epic whose phases each fit one coding agent and whose land agent closes this phase instead of another
single-agent tale unless one coder can clearly finish everything left.

## Response

I'll save the long outputs to files and run the independent reads in parallel.

I've read the phase history and the 0.20.0 gate scripts. I'm now writing `tools/release_cut` (three helper modules plus the CLI), and tests, docs and the replay come next.

The replay reproduces `version-back`'s seven files byte for byte, and `--pick` rebuilds the exact tree that shipped. Next are the tests, docs, workflow header and decision strand.

Both failures come from my new files not being tracked by git yet: these checks only read tracked files. I'll mark them intent-to-add, which stages no content, and recheck.

Every stage that failed, or had not run yet, now passes. That leaves the scoped tests and one complete recorded check, so I'm loading the finish procedure for that.

Backticks aren't allowed in the success message, so I'm removing them and trying again.

`tools/release_cut` is written and working, but it isn't committed yet. The final `just check` starts when this turn ends. If it passes, the work is committed and `sase-264.1.5` closes automatically. If it fails or runs past its one-hour limit, a follow-up agent takes over.

**The tool:** it has five commands: `plan`, `freeze`, `tag`, `copy-back` and `proof`. Each one only prints its plan unless you add `--execute`. `freeze` and `tag` refuse to run in every case the epic plan lists.

**Checked against 0.20.0:**
- **Copy-back:** replaying it in a scratch clone gave the same seven files that landed on `master`, byte for byte.
- **Freeze:** `plan` rebuilt the exact file tree that shipped as 0.20.0.
- **Proof:** all five checks passed against the live PyPI and GitHub release.

**Tests:** the 39 new tests pass, and so does every lint, docs and validation stage of `just check` when run separately. The first full run stopped partway because git wasn't tracking my new files yet. That is fixed, but the change-based test stage has not run yet.

**Docs:** the release train page is now a weekly runbook with a table of what to do when something fails. I updated the `release.yml` header to match and added the decision record you approved.

**Before the next release:**
- **A `sase-core` release has to come first.** `master` needs a core version that isn't on PyPI yet. `plan` showed this when I tried it with a simulated 0.20.1.
- **PR 327 still proposes 0.20.0.** Its refresh job hasn't run since the version bump landed on `master`, so `plan` reports the PR as out of date.
- **Two fixes will be listed twice.** The two repairs added to the frozen 0.20.0 commit will also appear in the 0.20.1 notes. I recorded this for the epic's land agent.

**One change from the plan:** `copy-back` and `proof` don't need your approval to run with `--execute`, because they only write local files. `freeze` and `tag` still do.
