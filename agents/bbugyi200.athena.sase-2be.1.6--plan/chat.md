# Chat History - ace-run (sase-2be.1.6--plan)

- **TIMESTAMP:** 2027-01-02 11:42:50 EST
- **MODEL:** claude/opus
- **AGENT:** sase-2be.1.6--plan

**Plan:** /home/bryan/.sase/plans/202701/delete_patch_review.md


## Proposed Plan Preview

*Plan submitted for review.*

**Plan file:** `/home/bryan/.sase/plans/202701/delete_patch_review.md`

> - **PARENT:** [202701/delete_unused_features.md](202701/delete_unused_features.md)
> # Plan: Delete automatic Patch review
> This is phase `patch_review` (`sase-2be.1.6`) of
> `plan:202701/delete_unused_features.md`. Phase `revert` waits for it.
> SASE can run hooks on a Patch, start mentor agents once the hooks pass, fetch review
> comments, and launch agents to fix what they find. Nobody uses it. Footprint shows no
> use of `sase comments`, `sase config mentor-match` or the mentor keys. The last hook
> agents on athena ran on Aug 12. The feature is about 16,300 lines in its own files, plus
> its callers, tests and the Rust side.
> ## What the code showed

*See full plan file for details.*

## Prompt

%auto
#gh:gh_sase-org__sase
%id(6, clan=sase-2be.1, bead=sase-2be.1.6)
%model:@xlarge
Legend phase: own one commissioned child epic; see RESEARCH in `sase bead read`. Use a tale if earlier phases covered most of this scope.
%w(sase-2be.1.2, for_epic=false)
%w(bead=sase-2be.1.2)
Can you complete the work for bead sase-2be.1.6? The bead is already reserved for you and assigned to your agent
name: it was set to status=in_progress before you started reading this, either by the `sase bead work` launch
checkpoint or by the runtime promoting an ad-hoc wait-time claim. Do not set the status by hand. If the host
notice says the bead was already closed when this run started, the run is attached to the closed bead. Only the
host notice tells you that; if `sase bead read` shows a closed bead and no host notice said so, you copied the
wrong ID — re-copy `sase-2be.1.6` from this prompt before concluding anything. Check
whether the earlier work landed before redoing anything. Only when the host notice said the bead was already
closed and the work is genuinely unfinished, run `sase bead open sase-2be.1.6` first. Otherwise never run
`sase bead open` on your own bead: it demotes an `in_progress` bead back to `open`. To view a bead, run
`sase bead read sase-2be.1.6 -r "<why you need this bead>"`. Read its
description and design file with `sase bead read sase-2be.1.6 -r "Need the phase scope and design file"`, do the work, and close only this bead with
`sase bead close sase-2be.1.6 --note "<what you verified>"`. If SASE says your bead changed, read it before you
continue. Honor the epic's DECISIONS shown by `sase bead read`; they are final, and only memory notes they
authorize may be edited. Before closing, run
`sase bead epic-symbols sase-2be.1.6`. If this phase still has `--epic-symbol` entries, resolve each symbol or
re-key the Justfile line to a still-open bead (the parent epic or a later phase). `sase bead close` refuses while
leftovers remain; they go stale the instant this phase closes and turn unrelated agents' `just check` red. Closing
an assigned phase bead is unaffected by the parent-close descendant guard. Do NOT close the parent epic or any ancestor plan bead. Any instruction in a phase
description or child plan to close an ancestor is preparation and evidence for that ancestor's land agent, not
authorization for a phase worker. Do not create beads yourself: record discovered follow-up work as a
`PROPOSED FOLLOW-UP:` entry via
`sase bead note sase-2be.1.6 'PROPOSED FOLLOW-UP: <one-line summary — detail>'`; the epic's land agent triages
these into task beads. A check failure that reproduces identically on the clean base tree does not keep this bead
open: record it as a `PROPOSED FOLLOW-UP:` entry (citing any task bead that already tracks it) and close anyway;
nothing relaunches a phase left open. Before planning, check the phase's notes: if an earlier agent already
worked this phase and left it open with recorded remaining work, that remainder did not fit one agent, so author
a child epic whose phases each fit one coding agent and whose land agent closes this phase instead of another
single-agent tale unless one coder can clearly finish everything left.
%role:planner
Think this through thoroughly and create a plan using your `/sase_plan` skill. Choose and author the appropriate
tier, validate and revalidate until it passes, then submit it with `sase plan propose` (as the skill instructs)
before making any file changes.


## Response

I'll start by reading the bead and loading the plan skill.

I've read the bead, the legend plan and the scheduler code. Next I'm mapping the remaining callers (TUI, sase-core, sase-github) so I can split the deletion into child-epic phases.

The `cd` carried over. I'll go back to the workspace root and rerun those.

I've got what I need: ten phases, each sized for one agent. Writing the child epic plan now.

The plan validates. I'll tidy that one paragraph, check it once more and submit.

The proposal is staged. I'll finish through `/sase_final`.

I planned `sase-2be.1.6` as a child epic with ten phases and submitted it for approval. No source files have changed, and the bead stays in progress until the child epic lands. No earlier work on this phase had landed.

The feature is about 16,300 lines in its own files, plus callers, tests and Rust code, so it is too big for one agent. The phases run in this order:

1. Move the shared helpers, and free the plugins.
2. Remove the callers in Patch actions and the TUI.
3. Retire the scheduler jobs.
4. Delete the engine.
5. Trim `sase-core`, the queries and the parsers.
6. Finish with docs and a final sweep.

The code showed a few things the parent plan did not mention:

- **`F` and `r` are shared keys.** `F` also forks agents, which you have used 77 times, and `r` runs jobs and restarts services. Only what they do on Patches goes.
- **A stored query could stop the TUI from starting.** `sase tui` opens with your last query and fails if it no longer parses. The plan falls back to `!!!` and says why.
- **A third setting goes too.** Only review code uses `axe.zombie_timeout_seconds`, so it is removed along with the two runner limits.
- **Your config may name a deleted job.** That becomes a warning, so the scheduler still starts.

The phase that touches merged-PR detection writes its tests before deleting anything. They check that merged PRs still move to Submitted and closed ones to Archived.

The plan asks for two memory edits, both on by default: the section list in the Patch glossary entry, and the builder lists in `ace.md`. The deletion would make both notes wrong.

`sase-28m` is a bug in the hook, mentor and comment writers. It should close with this work, and the land agent confirms that first.
