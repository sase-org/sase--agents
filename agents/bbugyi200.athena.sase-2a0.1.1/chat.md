# Chat History - ace-run (sase-2a0.1.1)

- **TIMESTAMP:** 2027-01-01 09:33:01 EST
- **MODEL:** claude/opus
- **AGENT:** sase-2a0.1.1

## Prompt

%id(1, clan=sase-2a0.1, bead=sase-2a0.1.1)
#gh:gh_sase-org__sase
%model:@medium
%auto
%queue(capacity=0.75x)
Can you complete the work for bead sase-2a0.1.1? The bead is already reserved for you and assigned to your agent
name: it was set to status=in_progress before you started reading this, either by the `sase bead work` launch
checkpoint or by the runtime promoting an ad-hoc wait-time claim. Do not set the status by hand. If the host
notice says the bead was already closed when this run started, the run is attached to the closed bead. Only the
host notice tells you that; if `sase bead read` shows a closed bead and no host notice said so, you copied the
wrong ID — re-copy `sase-2a0.1.1` from this prompt before concluding anything. Check
whether the earlier work landed before redoing anything. Only when the host notice said the bead was already
closed and the work is genuinely unfinished, run `sase bead open sase-2a0.1.1` first. Otherwise never run
`sase bead open` on your own bead: it demotes an `in_progress` bead back to `open`. To view a bead, run
`sase bead read sase-2a0.1.1 -r "<why you need this bead>"`. Read its
description and design file with `sase bead read sase-2a0.1.1 -r "Need the phase scope and design file"`, do the work, and close only this bead with
`sase bead close sase-2a0.1.1 --note "<what you verified>"`. If SASE says your bead changed, read it before you
continue. Honor the epic's DECISIONS shown by `sase bead read`; they are final, and only memory notes they
authorize may be edited. Before closing, run
`sase bead epic-symbols sase-2a0.1.1`. If this phase still has `--epic-symbol` entries, resolve each symbol or
re-key the Justfile line to a still-open bead (the parent epic or a later phase). `sase bead close` refuses while
leftovers remain; they go stale the instant this phase closes and turn unrelated agents' `just check` red. Closing
an assigned phase bead is unaffected by the parent-close descendant guard. Do NOT close the parent epic or any ancestor plan bead. Any instruction in a phase
description or child plan to close an ancestor is preparation and evidence for that ancestor's land agent, not
authorization for a phase worker. Do not create beads yourself: record discovered follow-up work as a
`PROPOSED FOLLOW-UP:` entry via
`sase bead note sase-2a0.1.1 'PROPOSED FOLLOW-UP: <one-line summary — detail>'`; the epic's land agent triages
these into task beads. A check failure that reproduces identically on the clean base tree does not keep this bead
open: record it as a `PROPOSED FOLLOW-UP:` entry (citing any task bead that already tracks it) and close anyway;
nothing relaunches a phase left open. Before planning, check the phase's notes: if an earlier agent already
worked this phase and left it open with recorded remaining work, that remainder did not fit one agent, so author
a child epic whose phases each fit one coding agent and whose land agent closes this phase instead of another
single-agent tale unless one coder can clearly finish everything left.

## Response

The prerequisites have landed and no earlier work exists for this phase, so I'm building it from scratch. I'm reading the `%queue` parser in `sase-core` now, then the Python launch paths.

The Rust side is written. I'm fixing one missing import and running the targeted tests, while I read the remaining Python call sites in parallel.

Fixing those two expected lists, then running the core test crates and building the extension for this checkout at the same time.

Docs and the memory note are done. I'm now running the full `sase-core` check and rebuilding this checkout's extension at the same time. The `sase` check needs that build, so it comes right after.

One more expected list to update. I'm fixing it, then running both full checks in parallel.

Core passes fully, and the `sase` check has one failure out of 76,000 tests. I'm finding out whether that startup-import budget failure is mine.

Startup footprint is now 598 bytes below the base tree. First I'm running the lints that this move could affect and the epic-symbol check side by side, then the full check again.

Both full checks pass. I'm recording the follow-ups and closing the phase bead, then I'll submit the final declaration.

The role line now works within a session: `%q(0.5x, p=20, role=worker) #plan` leaves the planner alone, and its coder later queues with those settings. I closed `sase-2a0.1.1`. The full checks pass in both `sase` and `sase-core`, and the host will commit both repos.

**What it does now**
- **Parsing:** every row of the plan's first table behaves as written, including the refused ones. An unknown role stops the launch and lists the project's roles.
- **Lookup:** capacity, priority and weight are looked up separately. The line sits between the turn's own prompt and `roles:` in config.
- **Later turns:** the line survives a question, a monitor, a gate and a runner restart.
- **Borrowing:** a planner that asks for `worker` ignores the line, both when it gets the units at once and when it has to queue. Afterwards its record returns to `planner` with its old weight.

**Different from the plan**
- **Docs location:** the new section is in `directive-syntax.md`, because `directive-launch.md` is over its word limit and may not grow. The lookup order is in `runner-slots.md`, and the macros memory note is updated.
- **Startup budget:** my change first pushed the TUI's startup code over its limit. I moved some lookup code to load only when needed, so startup now loads slightly less than before.

**Not tested yet:** I tested this against the real admission code with made-up turns, not in a live session. The epic's landing step covers that.

**Until the next phases land:** editing a queued agent can still drop its role line, and a line doesn't yet reach swarm members or an epic's workers.

I recorded one follow-up on the bead: `%q(capacity=3, foo=1)` says `capacity=` was renamed instead of pointing at `foo=`. That bug was there before this work.
