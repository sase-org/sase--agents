# Chat History - ace-run (sase-1xx.3)

- **TIMESTAMP:** 2026-12-13 21:22:42 EST
- **MODEL:** claude/opus
- **AGENT:** sase-1xx.3

## Prompt

%auto
#gh:gh_sase-org__sase
%id(3, clan=sase-1xx, bead=sase-1xx.3)
%model:@medium
%w(sase-1xx.1, for_epic=false)
%w(bead=sase-1xx.1)
Can you complete the work for bead sase-1xx.3? The bead is already reserved for you and assigned to your agent
name: it was set to status=in_progress before you started reading this, either by the `sase bead work` launch
checkpoint or by the runtime promoting an ad-hoc wait-time claim. Do not set the status by hand. If the host
notice says the bead was already closed when this run started, the run is attached to the closed bead. Only the
host notice tells you that; if `sase bead read` shows a closed bead and no host notice said so, you copied the
wrong ID — re-copy `sase-1xx.3` from this prompt before concluding anything. Check
whether the earlier work landed before redoing anything. Only when the host notice said the bead was already
closed and the work is genuinely unfinished, run `sase bead open sase-1xx.3` first. Otherwise never run
`sase bead open` on your own bead: it demotes an `in_progress` bead back to `open`. To view a bead, run
`sase bead read sase-1xx.3 -r "<why you need this bead>"`. Read its
description and design file with `sase bead read sase-1xx.3 -r "Need the phase scope and design file"`, do the work, and close only this bead with
`sase bead close sase-1xx.3 --note "<what you verified>"`. Honor the epic's DECISIONS shown by
`sase bead read`; they are final, and only memory notes they authorize may be edited. Before closing, run
`sase bead epic-symbols sase-1xx.3`. If this phase still has `--epic-symbol` entries, resolve each symbol or
re-key the Justfile line to a still-open bead (the parent epic or a later phase). `sase bead close` refuses while
leftovers remain; they go stale the instant this phase closes and turn unrelated agents' `just check` red. Closing
an assigned phase bead is unaffected by the parent-close descendant guard. Do NOT close the parent epic or any ancestor plan bead. Any instruction in a phase
description or child plan to close an ancestor is preparation and evidence for that ancestor's land agent, not
authorization for a phase worker. Do not create beads yourself: record discovered follow-up work as a
`PROPOSED FOLLOW-UP:` entry via
`sase bead note sase-1xx.3 'PROPOSED FOLLOW-UP: <one-line summary — detail>'`; the epic's land agent triages
these into task beads. A check failure that reproduces identically on the clean base tree does not keep this bead
open: record it as a `PROPOSED FOLLOW-UP:` entry (citing any task bead that already tracks it) and close anyway;
nothing relaunches a phase left open. Before planning, check the phase's notes: if an earlier agent already
worked this phase and left it open with recorded remaining work, that remainder did not fit one agent, so author
a child epic whose phases each fit one coding agent and whose land agent closes this phase instead of another
single-agent tale unless one coder can clearly finish everything left.

## Response

I've read the phase scope, the epic plan, and the swarm code. Next I'm tracing the launch paths that expand swarms, `%repeat`, and typed units, to find where the per-project split belongs.

I found where each split belongs. There's also an existing core-backed `alt_inspect` scanner that can locate the `%{…}` groups, so I'm checking what it reports before I write the splitter.

The prefix scanner now skips whole alternations and the fences that directives own. Next I'm handling blank lines between directives, then writing the splitter module itself.

Next I'm adding Rust tests for the per-unit project, then making the Python admission engine use it for conditions and procs.

Existing tests pass (1243). Now I'm writing tests for the new behavior: swarms, repeat chains, typed units, and per-unit projects.

The tests for all three splits pass. Now I'm documenting the behavior in the reference pages.

Docs are in. Now running the full check in `sase-core`, then in `sase`.

`sase-core` passes. `sase` has one failure out of 65,462: a TUI garbage-collection test, with `sase-1v2` listed as a possible owner. I'll check whether it's mine instead of assuming it's a flake.

All three follow-ups reproduce. I'm recording them on the phase bead, then closing it.

Phase `sase-1xx.3` is done and closed: a prompt that starts by picking projects, like `%{+bob-cli | +sase}`, now runs completely in each project. `sase-core` passed its check. The `sase` check had one failure in about 65,000 tests, the known flake tracked by `sase-1v2`; it passed all three reruns on its own.

| The prompt also has | What launches now |
| --- | --- |
| A macro swarm | One complete swarm per project, each with its own clan, and none in home |
| `%repeat` | One chain per project, waiting only on its own earlier rounds |
| `%if::` or `%proc` | One unit per project, running in that project |

- **Names:** an explicit `%id:audit` becomes `audit.bob_cli` and `audit.sase`.
- **Bare waits:** a bare `%wait` or `#fork` in the first agent of a split run is now a launch error that says to name the agent. Otherwise the second project would wait on the first project's agent.

**Change in `sase-core`:** typed plans used one project for every `%proc`, so splitting alone would have run the same process twice in the first project. Each unit now uses its own project. `sase-core-revision.txt` has to move past that commit before the new syntax is switched on; with the old pin, both processes still run in the first project.

**For the land agent:**
- **`sase-1xv`:** the bug as filed is fixed. I left that bead open because you asked me to close only this one.
- **Still broken:** if a branch holds more than the project, as in `%{+sase %m:opus | +bob-cli %m:sonnet} #swarm`, the later swarm agents still go to home. The plan's definition leaves that case out, so I recorded it as a proposed follow-up.
- **Other follow-ups:** I also recorded two older bugs with project refs, one in nested swarms and one where `#git:home` gets inserted inside `%m:%{…}`.

The macro reference docs cover the new behavior.
