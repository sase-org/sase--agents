# Chat History - ace-run (sase-23l.5)

- **TIMESTAMP:** 2026-12-23 01:24:44 EST
- **MODEL:** claude/opus
- **AGENT:** sase-23l.5

## Prompt

%auto
#gh:gh_sase-org__sase
%id(5, clan=sase-23l, bead=sase-23l.5)
%model:@medium
%w(sase-23l.3, for_epic=false)
%w(bead=sase-23l.3)
Can you complete the work for bead sase-23l.5? The bead is already reserved for you and assigned to your agent
name: it was set to status=in_progress before you started reading this, either by the `sase bead work` launch
checkpoint or by the runtime promoting an ad-hoc wait-time claim. Do not set the status by hand. If the host
notice says the bead was already closed when this run started, the run is attached to the closed bead. Only the
host notice tells you that; if `sase bead read` shows a closed bead and no host notice said so, you copied the
wrong ID — re-copy `sase-23l.5` from this prompt before concluding anything. Check
whether the earlier work landed before redoing anything. Only when the host notice said the bead was already
closed and the work is genuinely unfinished, run `sase bead open sase-23l.5` first. Otherwise never run
`sase bead open` on your own bead: it demotes an `in_progress` bead back to `open`. To view a bead, run
`sase bead read sase-23l.5 -r "<why you need this bead>"`. Read its
description and design file with `sase bead read sase-23l.5 -r "Need the phase scope and design file"`, do the work, and close only this bead with
`sase bead close sase-23l.5 --note "<what you verified>"`. Honor the epic's DECISIONS shown by
`sase bead read`; they are final, and only memory notes they authorize may be edited. Before closing, run
`sase bead epic-symbols sase-23l.5`. If this phase still has `--epic-symbol` entries, resolve each symbol or
re-key the Justfile line to a still-open bead (the parent epic or a later phase). `sase bead close` refuses while
leftovers remain; they go stale the instant this phase closes and turn unrelated agents' `just check` red. Closing
an assigned phase bead is unaffected by the parent-close descendant guard. Do NOT close the parent epic or any ancestor plan bead. Any instruction in a phase
description or child plan to close an ancestor is preparation and evidence for that ancestor's land agent, not
authorization for a phase worker. Do not create beads yourself: record discovered follow-up work as a
`PROPOSED FOLLOW-UP:` entry via
`sase bead note sase-23l.5 'PROPOSED FOLLOW-UP: <one-line summary — detail>'`; the epic's land agent triages
these into task beads. A check failure that reproduces identically on the clean base tree does not keep this bead
open: record it as a `PROPOSED FOLLOW-UP:` entry (citing any task bead that already tracks it) and close anyway;
nothing relaunches a phase left open. Before planning, check the phase's notes: if an earlier agent already
worked this phase and left it open with recorded remaining work, that remainder did not fit one agent, so author
a child epic whose phases each fit one coding agent and whose land agent closes this phase instead of another
single-agent tale unless one coder can clearly finish everything left.

## Response

I'll run independent reads and test groups in parallel from here. Next I'm looking at the wiring code and the places the gates go.

The prepared-completion check will live in `sase.finalizers`. The monitor supervisor already preloads that package, so a mid-run code swap can't break the check. Writing it now.

Now wiring it into the handlers and the prepared-completion path.

Now the tests: refusals through the real handlers across two real clones, then both prepared-completion checks.

All 1,459 neighbouring tests pass. Before the full check I'm looking for upstream landings that overlap with this work and smoke-testing the new code against the real bead store.

The full check passes. One last look for upstream landings that touch the same files, especially the reminder phase, before I close out.

Nothing overlaps upstream. I'm recording the contract the recovery and reminder phases need, then closing the bead.

Phase `sase-23l.5` is done: an agent can no longer finish its turn while its bead has changes it hasn't read. The full project check passes and the bead is closed. The host commits the code after this turn ends.

**What now refuses:** these commands print the change notice, change nothing and exit 1 until the agent reads the bead:
- `sase final submit`, `sase final prepare` and `sase final defer`
- `sase monitor start`
- `sase plan propose`
- closing its own bead, with either `sase bead close` or `sase bead update --status closed`

The plan didn't list `sase final defer` or `sase bead update --status closed`. I added them because either one would have been a way around the refusal. People, SASE's own closes and anything inside `sase tool run` are never refused.

**Prepared completions:** the host checks for unread changes after syncing the bead store, and again just before the first commit. If it finds any, it starts the follow-up agent instead of committing. Once a commit has landed, later changes count as too late and are ignored.

**`sase final context`:** it now lists unread changes and the ones read this turn, so a parent agent can see what a helper read.

**When a change can't be fetched:** if a change was published but this clone can't fetch it (for example, the remote is down), it's logged and doesn't block the agent. No read could clear it, so blocking would leave the agent unable to finish.

**For later phases,** I left notes on the bead:
- **`sase-23l.4` (reminder):** it should reuse the notice I added instead of writing a second copy.
- **`sase-23l.7` (retry):** it needs to limit the refusal to changes that arrived before finishing started. Otherwise a late change can still block the declaration.

The first check run stopped at the symvision lint because `sase-bob` wasn't open in this workspace. Opening it fixed that with no code change.
