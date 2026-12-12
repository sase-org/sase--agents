# Chat History - ace-run (sase-1xe.6--plan)

- **TIMESTAMP:** 2026-12-12 17:16:49 EST
- **MODEL:** claude/opus
- **AGENT:** sase-1xe.6--plan

## Linked Chats

- **1. --plan** — `~/.sase/chats/202612/gh_sase_org__sase-ace_run-sase_1xe_6__plan-261212_101107.md`
- 2. --code — `~/.sase/chats/202612/gh_sase_org__sase-ace_run-sase_1xe_6__code-261212_101107.md`

**Plan:** /home/bryan/.sase/plans/202612/monitor_recovery.md


## Proposed Plan Preview

*Plan submitted for review.*

**Plan file:** `/home/bryan/.sase/plans/202612/monitor_recovery.md`

> - **PARENT:**
>   [202612/ready_bug_beads_sequential_fix.md](202612/ready_bug_beads_sequential_fix.md)
> - **BEAD:** sase-1xe.6
> # Plan: Dead Monitors Always Settle Exactly Once
> Implements phase bead `sase-1xe.6` of `plan:202612/ready_bug_beads_sequential_fix.md`.
> It fixes `sase-1ub` and `sase-1so`.
> ## The two defects
> Both come from `should_reconcile_dead_supervisor` in `src/sase/monitor/reconcile.py`,
> which only accepts a record that is `running` and has a PID.
> - **sase-1ub.** `finish_monitor` writes the final state first, launches the follow-up

*See full plan file for details.*

## Prompt

%auto
#gh:gh_sase-org__sase
%id(6, clan=sase-1xe, bead=sase-1xe.6)
%model:@large
%w(sase-1xe.5, for_epic=false)
%w(bead=sase-1xe.5)
Can you complete the work for bead sase-1xe.6? The bead is already reserved for you and assigned to your agent
name: it was set to status=in_progress before you started reading this, either by the `sase bead work` launch
checkpoint or by the runtime promoting an ad-hoc wait-time claim. Do not set the status by hand. If the host
notice says the bead was already closed when this run started, the run is attached to the closed bead. Only the
host notice tells you that; if `sase bead read` shows a closed bead and no host notice said so, you copied the
wrong ID — re-copy `sase-1xe.6` from this prompt before concluding anything. Check
whether the earlier work landed before redoing anything. Only when the host notice said the bead was already
closed and the work is genuinely unfinished, run `sase bead open sase-1xe.6` first. Otherwise never run
`sase bead open` on your own bead: it demotes an `in_progress` bead back to `open`. To view a bead, run
`sase bead read sase-1xe.6 -r "<why you need this bead>"`. Read its
description and design file with `sase bead read sase-1xe.6 -r "Need the phase scope and design file"`, do the work, and close only this bead with
`sase bead close sase-1xe.6 --note "<what you verified>"`. Honor the epic's DECISIONS shown by
`sase bead read`; they are final, and only memory notes they authorize may be edited. Before closing, run
`sase bead epic-symbols sase-1xe.6`. If this phase still has `--epic-symbol` entries, resolve each symbol or
re-key the Justfile line to a still-open bead (the parent epic or a later phase). `sase bead close` refuses while
leftovers remain; they go stale the instant this phase closes and turn unrelated agents' `just check` red. Closing
an assigned phase bead is unaffected by the parent-close descendant guard. Do NOT close the parent epic or any ancestor plan bead. Any instruction in a phase
description or child plan to close an ancestor is preparation and evidence for that ancestor's land agent, not
authorization for a phase worker. Do not create beads yourself: record discovered follow-up work as a
`PROPOSED FOLLOW-UP:` entry via
`sase bead note sase-1xe.6 'PROPOSED FOLLOW-UP: <one-line summary — detail>'`; the epic's land agent triages
these into task beads. A check failure that reproduces identically on the clean base tree does not keep this bead
open: record it as a `PROPOSED FOLLOW-UP:` entry (citing any task bead that already tracks it) and close anyway;
nothing relaunches a phase left open. Before planning, check the phase's notes: if an earlier agent already
worked this phase and left it open with recorded remaining work, that remainder did not fit one agent, so author
a child epic whose phases each fit one coding agent and whose land agent closes this phase instead of another
single-agent tale unless one coder can clearly finish everything left.
Think this through thoroughly and create a plan using your `/sase_plan` skill. Choose and author the appropriate
tier, validate and revalidate until it passes, then submit it with `sase plan propose` (as the skill instructs)
before making any file changes.


## Response

I've got what I need. The work fits one coder, so I'm writing it as a tale.

The plan validates with no warnings, so I'm submitting it.

I've planned the work for `sase-1xe.6` and staged the plan for your approval. It's a medium tale, meaning one coder can finish it. I haven't changed any source files, and the bead stays in progress until the coder is done.

**What the plan fixes**
- **`sase-1ub`:** a monitor whose supervisor dies partway through settling gets finished. It keeps its recorded state and exit code, and launches at most one follow-up.
- **`sase-1so`:** a running monitor that never reported a PID settles as `lost`. Its old follow-up isn't launched, and its workspace claim isn't released.

**What I found in the code and athena's live monitors**
- **The epic's example needs more than the planned fix.** The background sweep never sees `gvw2ee77qc5a`, which ranks about 11,000th in a query limited to 1,000 rows. The plan also makes `sase monitor list` settle the records it loads, so the lander should run that after install.
- **A missing `done.json` doesn't mean unfinished.** Over 3,000 settled monitors have no such file, so the fix uses a different signal for an interrupted settlement.
- **Follow-ups can be reported as launched when they never started.** This happens if the supervisor dies just before starting one, and it affects today's monitors too. The plan marks these as not launched and shows how to resume them.
- **A reboot during launch could still start an old follow-up.** The plan includes a small fix for that in the proc code.

**Trade-off to check:** if the supervisor dies in the few seconds while a follow-up is starting and SASE can't prove it started, the plan blocks that follow-up and asks for a manual resume. This rules out duplicates, but occasionally you'll have to resume one by hand.

No sase-core change is needed. The sweep's 1,000-row limit is left alone and will be recorded as a proposed follow-up.
