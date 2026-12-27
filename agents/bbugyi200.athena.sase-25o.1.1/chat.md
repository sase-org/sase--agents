# Chat History - ace-run (sase-25o.1.1)

- **TIMESTAMP:** 2026-12-27 11:03:54 EST
- **MODEL:** claude/opus
- **AGENT:** sase-25o.1.1

## Prompt

#gh:gh_sase-org__sase
%id(sase-25o.1.1, bead=sase-25o.1.1)
%clan(sase-25o.1, tribe=epic, summary_script=sase_clan_summary_epic)
%model:@medium
%auto
Can you complete the work for bead sase-25o.1.1? The bead is already reserved for you and assigned to your agent
name: it was set to status=in_progress before you started reading this, either by the `sase bead work` launch
checkpoint or by the runtime promoting an ad-hoc wait-time claim. Do not set the status by hand. If the host
notice says the bead was already closed when this run started, the run is attached to the closed bead. Only the
host notice tells you that; if `sase bead read` shows a closed bead and no host notice said so, you copied the
wrong ID — re-copy `sase-25o.1.1` from this prompt before concluding anything. Check
whether the earlier work landed before redoing anything. Only when the host notice said the bead was already
closed and the work is genuinely unfinished, run `sase bead open sase-25o.1.1` first. Otherwise never run
`sase bead open` on your own bead: it demotes an `in_progress` bead back to `open`. To view a bead, run
`sase bead read sase-25o.1.1 -r "<why you need this bead>"`. Read its
description and design file with `sase bead read sase-25o.1.1 -r "Need the phase scope and design file"`, do the work, and close only this bead with
`sase bead close sase-25o.1.1 --note "<what you verified>"`. If SASE says your bead changed, read it before you
continue. Honor the epic's DECISIONS shown by `sase bead read`; they are final, and only memory notes they
authorize may be edited. Before closing, run
`sase bead epic-symbols sase-25o.1.1`. If this phase still has `--epic-symbol` entries, resolve each symbol or
re-key the Justfile line to a still-open bead (the parent epic or a later phase). `sase bead close` refuses while
leftovers remain; they go stale the instant this phase closes and turn unrelated agents' `just check` red. Closing
an assigned phase bead is unaffected by the parent-close descendant guard. Do NOT close the parent epic or any ancestor plan bead. Any instruction in a phase
description or child plan to close an ancestor is preparation and evidence for that ancestor's land agent, not
authorization for a phase worker. Do not create beads yourself: record discovered follow-up work as a
`PROPOSED FOLLOW-UP:` entry via
`sase bead note sase-25o.1.1 'PROPOSED FOLLOW-UP: <one-line summary — detail>'`; the epic's land agent triages
these into task beads. A check failure that reproduces identically on the clean base tree does not keep this bead
open: record it as a `PROPOSED FOLLOW-UP:` entry (citing any task bead that already tracks it) and close anyway;
nothing relaunches a phase left open. Before planning, check the phase's notes: if an earlier agent already
worked this phase and left it open with recorded remaining work, that remainder did not fit one agent, so author
a child epic whose phases each fit one coding agent and whose land agent closes this phase instead of another
single-agent tale unless one coder can clearly finish everything left.

## Response

I'll load the governing memory notes, then the code.

Noted on speed: I'll parallelize independent checks and keep my probe scripts narrow from here. Next, the remaining relaunch paths.

Now I'll write part 1: recording the tribe on every member.

The rest of this phase is the bead-work rules. Before settling the design I'm checking two facts: how expensive the scans are, and whether clan members can survive as dismissed bundles only.

Design settled. I'm writing the bead-work ownership rules as two new modules, plus small hooks in the existing selection and apply code.

Only one failure: a worker-to-worker retry isn't a change of shape, so it should keep its old message. I'll fix that and write the table tests.

Now the table tests themselves.

Both files pass, including real reservations for each partial-rerun case. Now the remaining tests: tribe carry-over, readout, research status, bare auto names, neighbors and stranded.

Everything green. Docs next, then the repo-wide check.

Formatted. I'll run the fast static gates side by side first, so the full check only has to run once.

The typed plan already resolves templated clan names, so my docstring there was wrong; fixing it. Then the official check, run once as a single command as the repo requires.

28,591 passed and 1 failed. The failure is mine: I reworded a log message that a test checks.

I'll keep the original phrase in the message so the test stands as written. Before spending another full run I'm finishing my review, so that run is the last one.

All 127 pass. Final full check now, with `-k` so every stage reports even if one fails. Alongside it, a light look at whether phone retries carry these launch facts.

Every stage passes. I'll record the one follow-up I found, close this bead, and submit the final declaration.

The sase host no longer needs the `research.` prefix to recognize a swarm, and phase bead `sase-25o.1.1` is closed. No agent or clan names change yet; that is the later `flip` phase. The full `sase tool run check` passed on the final tree, and the host commits the work when this turn ends.

**What changed**
- **Tribe on every member:** each member of a launch now records the tribe declared for its clan, in a new `agent_clan_tribe` field. It survives refreshes, follow-up turns, retries, restarts and partial `sase bead work` reruns. The clan's effective tribe is untouched.
- **Research runs:** the readout goes by that tribe. The old prefix still counts for historical runs.
- **Research clan status:** phases and land agents of an epic below the swarm are no longer counted as researchers, even when their clan metadata is missing.
- **One bead ID, two shapes:** a task can move between a single worker, a swarm of the same name, and an older `research.` swarm.
  - A finished owner is listed and replaced. A running, waiting or held one means nothing launches.
  - Anything not proven to belong to exactly that bead blocks the launch, even with `--yes-to-all`.

**Beyond the plan**
- **Typed launches:** these start each member separately, so joining members would have missed the tribe. They now get it too.
- **Stricter cleanup:** when one shape replaces the other, cleanup stops if it would delete any turn it did not list. If a finished member has an unlisted retry elsewhere, clear that up before relaunching.
- **Pending gates:** a gate still waiting for your answer counts as running, so an unanswered plan approval blocks switching that task's shape.

**Tests and docs**
- Every row of the plan's table is tested, including real name reservations on partial reruns and an epic below the task that stays untouched.
- The rules are documented in `agent-clans.md` and `bead-work.md`.

**Proposed follow-up**
- Retrying an agent from the phone drops its launch bead, so canceling the bead would leave that agent running. That gap predates this work. Phone retries also drop the new tribe field. I noted this on the bead for the land agent.
