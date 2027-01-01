# Chat History - ace-run (sase-2ax.1.1)

- **TIMESTAMP:** 2027-01-01 16:19:48 EST
- **MODEL:** claude/opus
- **AGENT:** sase-2ax.1.1

## Prompt

#gh:gh_sase-org__sase
%id(sase-2ax.1.1, bead=sase-2ax.1.1)
%clan(sase-2ax.1, tribe=epic, summary_script=sase_clan_summary_epic)
%model:@medium
%auto
Can you complete the work for bead sase-2ax.1.1? The bead is already reserved for you and assigned to your agent
name: it was set to status=in_progress before you started reading this, either by the `sase bead work` launch
checkpoint or by the runtime promoting an ad-hoc wait-time claim. Do not set the status by hand. If the host
notice says the bead was already closed when this run started, the run is attached to the closed bead. Only the
host notice tells you that; if `sase bead read` shows a closed bead and no host notice said so, you copied the
wrong ID — re-copy `sase-2ax.1.1` from this prompt before concluding anything. Check
whether the earlier work landed before redoing anything. Only when the host notice said the bead was already
closed and the work is genuinely unfinished, run `sase bead open sase-2ax.1.1` first. Otherwise never run
`sase bead open` on your own bead: it demotes an `in_progress` bead back to `open`. To view a bead, run
`sase bead read sase-2ax.1.1 -r "<why you need this bead>"`. Read its
description and design file with `sase bead read sase-2ax.1.1 -r "Need the phase scope and design file"`, do the work, and close only this bead with
`sase bead close sase-2ax.1.1 --note "<what you verified>"`. If SASE says your bead changed, read it before you
continue. Honor the epic's DECISIONS shown by `sase bead read`; they are final, and only memory notes they
authorize may be edited. Before closing, run
`sase bead epic-symbols sase-2ax.1.1`. If this phase still has `--epic-symbol` entries, resolve each symbol or
re-key the Justfile line to a still-open bead (the parent epic or a later phase). `sase bead close` refuses while
leftovers remain; they go stale the instant this phase closes and turn unrelated agents' `just check` red. Closing
an assigned phase bead is unaffected by the parent-close descendant guard. Do NOT close the parent epic or any ancestor plan bead. Any instruction in a phase
description or child plan to close an ancestor is preparation and evidence for that ancestor's land agent, not
authorization for a phase worker. Do not create beads yourself: record discovered follow-up work as a
`PROPOSED FOLLOW-UP:` entry via
`sase bead note sase-2ax.1.1 'PROPOSED FOLLOW-UP: <one-line summary — detail>'`; the epic's land agent triages
these into task beads. A check failure that reproduces identically on the clean base tree does not keep this bead
open: record it as a `PROPOSED FOLLOW-UP:` entry (citing any task bead that already tracks it) and close anyway;
nothing relaunches a phase left open. Before planning, check the phase's notes: if an earlier agent already
worked this phase and left it open with recorded remaining work, that remainder did not fit one agent, so author
a child epic whose phases each fit one coding agent and whose land agent closes this phase instead of another
single-agent tale unless one coder can clearly finish everything left.

## Response

I've read the phase scope and the verdict rule. Next I'm reading the contribution and standing-task code in sase-core before making the four changes.

The cause, the "fixed means gone" rule and the set-aside end times are written. Next comes the operation that stores a reviewed verdict, then the bindings and tests.

Clippy caught one lint in my test. I'm fixing that, then rebuilding the extension for the proof.

The full gate passes. `cp` is an interactive alias here, so the extension was never replaced. I'm rerunning the proof with that fixed.

The released reader works on the new store, and the cause survives its writes. One more case could lose a cause: an older core merging a stream.

Before closing, two last checks: an older core merging a stream with a cause, and sase's own standing tests against the new core, since the pin will move to it.

The `core-record` phase is finished and bead `sase-2ax.1.1` is closed. All the code is in sase-core, and the host commits it when this turn ends.

**What changed**
- **Causes:** a contribution can now say why it didn't end as done, with a kind and an optional line of up to 160 characters. Full and home paths are cut to their last part, and line breaks are refused. The schema version stays at 1.
- **Reviewed verdicts:** the host can store the verdict on the closed bead of a reviewed run.
  - Repeating the same verdict changes nothing, and a different one for the same close is refused.
  - A verdict stops counting once the bead is reopened, and ordinary updates can't change it.
- **Fixed means gone:** a run whose items no longer appear in the check is `fixed`, even if an agent was interrupted. This is the verdict-rule half of `sase-2az`.
- **Set-aside ends:** the start decision now also returns when each set-aside item comes back.

**Checks**
- The full sase-core check passed.
- sase's 133 standing-task and contribution tests passed against the new core.
- The released `sase-core-rs` 0.47.4 can read and write a store that holds a cause and a verdict, and both survive its writes.

**One limit:** if a machine still on the old core merges bead histories that have diverged, it drops the causes from the merged events. Update any machine that merges bead stores before relying on causes there. This is in the bead's notes, along with the new function names for the next phases.

I didn't change the sase repo. This phase adds no calls to the new functions there, so the next phase that does will move the sase-core pin.
