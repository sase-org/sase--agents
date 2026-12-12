# Chat History - ace-run (sase-1xe.3)

- **TIMESTAMP:** 2026-12-12 15:03:51 EST
- **MODEL:** claude/opus
- **AGENT:** sase-1xe.3

## Prompt

%auto
#gh:gh_sase-org__sase
%id(3, clan=sase-1xe, bead=sase-1xe.3)
%model:@medium
%w(sase-1xe.2, for_epic=false)
%w(bead=sase-1xe.2)
Can you complete the work for bead sase-1xe.3? The bead is already reserved for you and assigned to your agent
name: it was set to status=in_progress before you started reading this, either by the `sase bead work` launch
checkpoint or by the runtime promoting an ad-hoc wait-time claim. Do not set the status by hand. If the host
notice says the bead was already closed when this run started, the run is attached to the closed bead. Only the
host notice tells you that; if `sase bead read` shows a closed bead and no host notice said so, you copied the
wrong ID — re-copy `sase-1xe.3` from this prompt before concluding anything. Check
whether the earlier work landed before redoing anything. Only when the host notice said the bead was already
closed and the work is genuinely unfinished, run `sase bead open sase-1xe.3` first. Otherwise never run
`sase bead open` on your own bead: it demotes an `in_progress` bead back to `open`. To view a bead, run
`sase bead read sase-1xe.3 -r "<why you need this bead>"`. Read its
description and design file with `sase bead read sase-1xe.3 -r "Need the phase scope and design file"`, do the work, and close only this bead with
`sase bead close sase-1xe.3 --note "<what you verified>"`. Honor the epic's DECISIONS shown by
`sase bead read`; they are final, and only memory notes they authorize may be edited. Before closing, run
`sase bead epic-symbols sase-1xe.3`. If this phase still has `--epic-symbol` entries, resolve each symbol or
re-key the Justfile line to a still-open bead (the parent epic or a later phase). `sase bead close` refuses while
leftovers remain; they go stale the instant this phase closes and turn unrelated agents' `just check` red. Closing
an assigned phase bead is unaffected by the parent-close descendant guard. Do NOT close the parent epic or any ancestor plan bead. Any instruction in a phase
description or child plan to close an ancestor is preparation and evidence for that ancestor's land agent, not
authorization for a phase worker. Do not create beads yourself: record discovered follow-up work as a
`PROPOSED FOLLOW-UP:` entry via
`sase bead note sase-1xe.3 'PROPOSED FOLLOW-UP: <one-line summary — detail>'`; the epic's land agent triages
these into task beads. A check failure that reproduces identically on the clean base tree does not keep this bead
open: record it as a `PROPOSED FOLLOW-UP:` entry (citing any task bead that already tracks it) and close anyway;
nothing relaunches a phase left open. Before planning, check the phase's notes: if an earlier agent already
worked this phase and left it open with recorded remaining work, that remainder did not fit one agent, so author
a child epic whose phases each fit one coding agent and whose land agent closes this phase instead of another
single-agent tale unless one coder can clearly finish everything left.

## Response

I've read the phase design, the original bug and the core admission planner. Next I'm reading the Python engine and the binding before I write failing tests.

Baseline is 52 passing. Now the failing tests, starting with a real proc and a coordinator restart, which is the phase's "done when" case.

They fail for the right reason: today `unit-2` starts as soon as `unit-1` is merely *eligible*. Now the core change.

Now a binding test that calls it the way an old caller does, without the new argument.

This PyO3 version needs the `_bound` forms. I'll fix that, then write the Python side while it compiles.

Rust side passes. I'll install it into this workspace's own `.venv` (not the production install) and write the Python side.

That edge case is safe: all 400 recent dismissed records carry a directory. Now I'll update the four tests that encode the bug, giving their producers real terminal records, and share the helpers.

One flaw from rereading: a session that settles unsuccessfully could still report the message "completed". I'll fix that, then check the resolver read-only against real sessions on this machine.

The resolver gives the right answer for all 13 real names I checked, including sessions ending on a monitor turn and ones still running. Now the docs, then the full checks in both repos.

The sase-core check passed. Now the one in the main repo.

Two leaked coordinators. Both run from this workspace's `.venv` against pytest temp homes, with the test's `run-chain` bundle, so they came from my two test runs. I'll stop exactly those two PIDs.

Both full checks are green. Now the bead bookkeeping. I'll confirm the follow-up claims before recording them.

Same-plan waits now resolve when the unit being waited on finishes, not when it launches, so sase-11k is fixed. I closed `sase-1xe.3`; the host commits both repos after this turn, and the full checks passed in `sase` and `sase-core`.

**What changed**
- **Waits:** a dependent unit starts only after the proc or agent it waits on has finished. This holds if the coordinator restarts partway through.
- **Outcomes:** `%if::` now sees the real result, so a failed or killed unit is visible. Units that are skipped, cancelled or fail to launch still release the wait at once.
- **Compatibility:** the stricter rule in `sase-core` is opt-in, so released sase versions keep their current behaviour instead of hanging.

A new test runs a real proc across a coordinator restart and confirms the dependent doesn't start early. Most of the new tests failed on the old code, as they should.

**Behaviour you may notice**
- **Agent waits cover the whole session.** Previously a planner counted as done while its coder was still running. This also applies to waits on agents outside the plan.
- **Chained scheduler batches that use `%if` or `%proc` start one at a time.** Their members no longer all launch up front.
- **A named agent that crashes without recording a result still holds up its dependents.** Waits on agents outside the plan already worked this way.

**Follow-ups noted on the bead for the epic's lander**
- **New deadlock risk:** if a unit has `%hold(future)` and also waits on another agent in the same plan, the hold blocks that agent until it expires (2 hours by default). Procs already had this problem; this change extends it to agents.
- **Remote agents:** waits on agents sent to another machine still resolve at launch, because there is no local record of them finishing. The docs now say so.
- **Older gaps:** waits inside a launch plan don't follow epics that an agent launches, and they treat a hijacked agent as failed.
