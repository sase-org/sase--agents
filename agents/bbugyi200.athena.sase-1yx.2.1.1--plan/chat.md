# Chat History - ace-run (sase-1yx.2.1.1--plan)

- **TIMESTAMP:** 2026-12-15 17:46:21 EST
- **MODEL:** claude/opus
- **AGENT:** sase-1yx.2.1.1--plan

**Plan:** /home/bryan/.sase/plans/202612/rearm_dead_epic_waiters.md


## Proposed Plan Preview

*Plan submitted for review.*

**Plan file:** `/home/bryan/.sase/plans/202612/rearm_dead_epic_waiters.md`

> - **PARENT:**
>   [202612/rails_reboot_and_gate_fixes.md](202612/rails_reboot_and_gate_fixes.md)
> # Rearm · relaunch epic waiters a reboot killed
> This child epic implements phase `sase-1yx.2.1.1` (`rearm`) of the rails epic
> `sase-1yx.2.1` (`plan:202612/rails_reboot_and_gate_fixes.md`), which serves the umbrella
> `sase-1yx`. Read the rails plan's "Rules every phase follows" before you start: they
> bind every worker here and are restated briefly below.
> Landing this child epic closes `sase-1yx.2.1.1` through the upward close cascade. No
> agent in this epic closes `sase-1yx.2.1`, `sase-1yx.2`, `sase-1yx`, or any other
> ancestor.

*See full plan file for details.*

## Prompt

#gh:gh_sase-org__sase
%id(1, clan=sase-1yx.2.1, bead=sase-1yx.2.1.1)
%model:@large
%auto
Can you complete the work for bead sase-1yx.2.1.1? The bead is already reserved for you and assigned to your agent
name: it was set to status=in_progress before you started reading this, either by the `sase bead work` launch
checkpoint or by the runtime promoting an ad-hoc wait-time claim. Do not set the status by hand. If the host
notice says the bead was already closed when this run started, the run is attached to the closed bead. Only the
host notice tells you that; if `sase bead read` shows a closed bead and no host notice said so, you copied the
wrong ID — re-copy `sase-1yx.2.1.1` from this prompt before concluding anything. Check
whether the earlier work landed before redoing anything. Only when the host notice said the bead was already
closed and the work is genuinely unfinished, run `sase bead open sase-1yx.2.1.1` first. Otherwise never run
`sase bead open` on your own bead: it demotes an `in_progress` bead back to `open`. To view a bead, run
`sase bead read sase-1yx.2.1.1 -r "<why you need this bead>"`. Read its
description and design file with `sase bead read sase-1yx.2.1.1 -r "Need the phase scope and design file"`, do the work, and close only this bead with
`sase bead close sase-1yx.2.1.1 --note "<what you verified>"`. Honor the epic's DECISIONS shown by
`sase bead read`; they are final, and only memory notes they authorize may be edited. Before closing, run
`sase bead epic-symbols sase-1yx.2.1.1`. If this phase still has `--epic-symbol` entries, resolve each symbol or
re-key the Justfile line to a still-open bead (the parent epic or a later phase). `sase bead close` refuses while
leftovers remain; they go stale the instant this phase closes and turn unrelated agents' `just check` red. Closing
an assigned phase bead is unaffected by the parent-close descendant guard. Do NOT close the parent epic or any ancestor plan bead. Any instruction in a phase
description or child plan to close an ancestor is preparation and evidence for that ancestor's land agent, not
authorization for a phase worker. Do not create beads yourself: record discovered follow-up work as a
`PROPOSED FOLLOW-UP:` entry via
`sase bead note sase-1yx.2.1.1 'PROPOSED FOLLOW-UP: <one-line summary — detail>'`; the epic's land agent triages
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

Bead `sase-1yx.2.1.1` (re-arm dead epic waiters after a reboot) has no earlier work and no notes. Next I'll load the planning skill and look through the code.

Still exploring: I've read the `epic_liveness` job and the durable recovery submission it uses. Next are the wait-check liveness code and sase-core's classifiers.

Exploring sase-core's zombie-plan and stranded-work classifiers to decide where the re-arm classification should live.

Checking how `sase bead work --yes-to-all` classifies a slot whose waiter died in a reboot. If it treats that slot as live, re-arming would do nothing.

Report mode can reuse the existing `sase axe job run <job> -n` dry-run path, so no new CLI flag is needed. Next I'll check the notification upsert API and how other jobs build agent-jump notices.

Checking a live agent's metadata to see what `cl_name` and the identity fields hold for epic agents.

Next I'm checking how user kills are marked (`stopped_at` and kill markers). That decides whether same-boot crashes can be told apart from deliberate kills.

Exploration is almost done. Last check: the wait-check test helpers the plan names as the model for the repro test.

I'm checking one more thing: what `bead work`'s REMOVE cleanup does to a dead owner's markers. It decides whether stale waiters linger after a re-arm.

`agent_auto_restart` covers update-skew failures only, so it doesn't overlap. Last detail: which field on Agent rows holds the SASE agent name, for the land-agent jump.

Agent rows expose `agent_name`, so the land-agent jump needs only a small presentation-side match. Last check: the per-job off switch that the install gate's rollback will name.

Claim publication has no zombie coupling, so a `rearm:<boot_id>` token can reuse it. Last thing: whether a test ties the default-routine docs to the config. That decides which phase owns the doc row.

Exploration is done. Writing the plan now: a four-phase child epic (sase-core classifier, launch submission plus guard, scheduler job, crash notices).

The validator caps decision labels and `why` at 100 characters. Shortening them.

Validation passes. Proposing the plan.

The proposal is staged. Finishing the turn through `/sase_final`.

I didn't implement anything this turn. Bead `sase-1yx.2.1.1` was too large for one agent, so I wrote a plan that splits it into a four-phase child epic and submitted it. The proposal is staged, and the new epic's agents do the work after your turn ends. Its one decision was auto-approved at the default I picked. Nothing was edited, so no commit was needed, and the bead stays in progress until the child epic lands.

**What I found:**
- **Nothing recovers a waiter killed by a reboot.** The wait-check job only counts dead waiters. A waiter from a previous boot always reads as dead because its recorded process identity carries the old boot ID.
- **`epic_liveness` can't catch these epics.** Its zombie check treats any agent with a waiting marker as live, so a rebooted epic reads as "owned", never "zombie".
- **`sase bead work <epic> --yes-to-all` already relaunches dead waiters under their original names**, so the new job can simply submit that command. Epic launches in a project already run one at a time under a lock, which stops the new job and `epic_liveness` from both launching the same epic.
- **User kills can be told apart from crashes:** a kill leaves `stopped_at`, a kill-intent marker, or a removed waiting marker. So the plan includes the optional crash notices.
- **Report mode needs no new command:** `sase axe job run epic_rearm -n` already runs a job without side effects. The off switch is the standard `enabled: false` override.

**The four phases, in order:**
1. **core-reducer** (medium): the eligibility rules as a pure function in sase-core, exposed to Python, with the pin moved.
2. **rearm-submit** (medium): collects each epic's facts and submits one durable relaunch per epic per boot through the existing recovery-claim mechanism. `bead work` re-checks eligibility before it cleans up or launches anything.
3. **rearm-job** (medium): the new scheduler job. Its first pass only records a cutoff time; later passes re-arm at most three epics per pass. It posts one notice per re-arm, per epic skipped because an agent is already live, and per failure, and it updates the docs.
4. **crash-notices** (small): one notice per waiter that died in the current boot without a kill. Re-arm notices open the land agent by name.

**The decision:** the rails plan says a waiter qualifies only if its runner started after the job is installed. Read that way, this umbrella's own waiters, which started before the install, would never be re-armed after a reboot. The default (`observed`) also counts waiters the job saw alive after the cutoff. The alternative (`started`) follows the rails plan literally and leaves those epics uncovered.

When the child epic lands, its land agent records the landed commit SHAs, test names, off switch and report command on `sase-1yx.2.1.1`; the later `install-gate` phase reads them from there.
