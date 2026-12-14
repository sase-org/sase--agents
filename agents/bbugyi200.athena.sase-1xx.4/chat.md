# Chat History - ace-run (sase-1xx.4)

- **TIMESTAMP:** 2026-12-13 21:54:50 EST
- **MODEL:** claude/opus
- **AGENT:** sase-1xx.4

## Prompt

%auto
#gh:gh_sase-org__sase
%id(4, clan=sase-1xx, bead=sase-1xx.4)
%model:@medium
%w(sase-1xx.2, for_epic=false)
%w(bead=sase-1xx.2)
Can you complete the work for bead sase-1xx.4? The bead is already reserved for you and assigned to your agent
name: it was set to status=in_progress before you started reading this, either by the `sase bead work` launch
checkpoint or by the runtime promoting an ad-hoc wait-time claim. Do not set the status by hand. If the host
notice says the bead was already closed when this run started, the run is attached to the closed bead. Only the
host notice tells you that; if `sase bead read` shows a closed bead and no host notice said so, you copied the
wrong ID — re-copy `sase-1xx.4` from this prompt before concluding anything. Check
whether the earlier work landed before redoing anything. Only when the host notice said the bead was already
closed and the work is genuinely unfinished, run `sase bead open sase-1xx.4` first. Otherwise never run
`sase bead open` on your own bead: it demotes an `in_progress` bead back to `open`. To view a bead, run
`sase bead read sase-1xx.4 -r "<why you need this bead>"`. Read its
description and design file with `sase bead read sase-1xx.4 -r "Need the phase scope and design file"`, do the work, and close only this bead with
`sase bead close sase-1xx.4 --note "<what you verified>"`. Honor the epic's DECISIONS shown by
`sase bead read`; they are final, and only memory notes they authorize may be edited. Before closing, run
`sase bead epic-symbols sase-1xx.4`. If this phase still has `--epic-symbol` entries, resolve each symbol or
re-key the Justfile line to a still-open bead (the parent epic or a later phase). `sase bead close` refuses while
leftovers remain; they go stale the instant this phase closes and turn unrelated agents' `just check` red. Closing
an assigned phase bead is unaffected by the parent-close descendant guard. Do NOT close the parent epic or any ancestor plan bead. Any instruction in a phase
description or child plan to close an ancestor is preparation and evidence for that ancestor's land agent, not
authorization for a phase worker. Do not create beads yourself: record discovered follow-up work as a
`PROPOSED FOLLOW-UP:` entry via
`sase bead note sase-1xx.4 'PROPOSED FOLLOW-UP: <one-line summary — detail>'`; the epic's land agent triages
these into task beads. A check failure that reproduces identically on the clean base tree does not keep this bead
open: record it as a `PROPOSED FOLLOW-UP:` entry (citing any task bead that already tracks it) and close anyway;
nothing relaunches a phase left open. Before planning, check the phase's notes: if an earlier agent already
worked this phase and left it open with recorded remaining work, that remainder did not fit one agent, so author
a child epic whose phases each fit one coding agent and whose land agent closes this phase instead of another
single-agent tale unless one coder can clearly finish everything left.

## Response

I've read the phase scope, and I'm now reading the two sase-core planners in full before I fix Replace and add the Add mode.

That on-disk change is my own visibility edit; I'll confirm it in the diff. Next up is the model side.

The model planner now replaces wrapped values whole and has a working Add mode, with all its tests green. Next are the project Add tests and the Python binding tests.

The full sase-core check is green. Now I'll build this core into a throwaway directory, run sase's own tests against it, and replay local prompts through the Add planners.

Over 100 failures is far more than my change should cause, so I'll look at the cause and compare with the workspace's installed core.

These failures also happen on the unmodified core: this workspace's venv doesn't have the `sase_github` plugin. I'll add it to the throwaway directory so these tests really run.

All 1039 related sase tests pass with both cores. Last robustness check: replay the local prompt history through the old and new planners, read-only and printing only counts and shapes.

Replay results: Replace gives identical output on all 12,906 local prompts, and no Add result broke a launch plan. I'll clean up, review the final tree and check for leftover epic symbols.

Phase `sase-1xx.4` is finished and its bead is closed. In sase-core, the project and model completion planners now have an Add mode beside Replace. The host commits the change after this turn.

**Add for projects**
- The new tag goes after the tags already at the prompt start, so `+bob-cli do x` becomes `+bob-cli +sase do x`.
- With no target in the prompt, Add does the same as Replace.
- A project that is already there is reported, and only the typed query is removed.
- Anything launch would reject is refused with launch's own message. That covers a `#` ref, a tag later in the prose, or a comma-joined run.
- Patch rows, and projects whose names don't fit tag syntax, are refused even when the prompt has no target yet.

**Add for models**
- `%m:opus` becomes `%m:%{opus | haiku}`, and existing `%m:%{…}` values and `%{%m:… | %m:…}` groups get one more branch.
- Aliases and efforts are kept; each result is checked against the real launch planner before it is offered.
- Keyword arguments, named branches, and branches that hold more than a model are refused with a reason.

**Replace fix**
- Accepting a model after `%m:%{opus | sonnet}` now replaces the whole value instead of inserting a second one inside it. The project half of this bug was already fixed in `sase-1xx.2`.
- A model accepted inside an alternation branch no longer deletes the closing `}` or the comma after it. One existing test expected the old behaviour, so I corrected it.

**Checks**
- The full sase-core check passes.
- 1,039 related sase tests pass against a build of this core.
- Replaying 12,906 prompts from your local history gave the same Replace output as before. None of those prompts contains a `%m:%{…}` value, so only the new tests cover that fix.

**For the next phases**
- The `composer` phase can't pass the new mode until `sase-core-revision.txt` moves past this commit. The calling contract is in the bead notes.
- I recorded one follow-up for the land agent: Replace still ignores a `%{%m:opus | %m:sonnet}` group and adds a second model next to it. That is old behaviour, and I left it unchanged.
