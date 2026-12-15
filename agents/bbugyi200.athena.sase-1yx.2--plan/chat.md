# Chat History - ace-run (sase-1yx.2--plan)

- **TIMESTAMP:** 2026-12-15 16:01:20 EST
- **MODEL:** claude/opus
- **AGENT:** sase-1yx.2--plan

**Plan:** /home/bryan/.sase/plans/202612/rails_reboot_and_gate_fixes.md


## Proposed Plan Preview

*Plan submitted for review.*

**Plan file:** `/home/bryan/.sase/plans/202612/rails_reboot_and_gate_fixes.md`

> - **PARENT:** [202612/bob_loop_umbrella.md](202612/bob_loop_umbrella.md)
> # Rails · survive reboots and failed gates for a multi-week run
> This child epic implements phase `sase-1yx.2` (rails) of the umbrella epic `sase-1yx`
> (`plan:202612/bob_loop_umbrella.md`). The umbrella's `enforcement` phase builds on these
> fixes, and the umbrella will run unattended for weeks. That run must survive three
> things:
> - **A reboot.** Today it leaves every epic waiter dead.
> - **A failed gate command.** Today the failure is swallowed.
> - **A killed agent row.** Today the kill takes a live gate turn down with it.
> The phase also clears two install bugs that the umbrella's rollouts would otherwise hit.

*See full plan file for details.*

## Prompt

#gh:gh_sase-org__sase
%id(2, clan=sase-1yx, bead=sase-1yx.2)
%model:@large
%auto
Can you complete the work for bead sase-1yx.2? The bead is already reserved for you and assigned to your agent
name: it was set to status=in_progress before you started reading this, either by the `sase bead work` launch
checkpoint or by the runtime promoting an ad-hoc wait-time claim. Do not set the status by hand. If the host
notice says the bead was already closed when this run started, the run is attached to the closed bead. Only the
host notice tells you that; if `sase bead read` shows a closed bead and no host notice said so, you copied the
wrong ID — re-copy `sase-1yx.2` from this prompt before concluding anything. Check
whether the earlier work landed before redoing anything. Only when the host notice said the bead was already
closed and the work is genuinely unfinished, run `sase bead open sase-1yx.2` first. Otherwise never run
`sase bead open` on your own bead: it demotes an `in_progress` bead back to `open`. To view a bead, run
`sase bead read sase-1yx.2 -r "<why you need this bead>"`. Read its
description and design file with `sase bead read sase-1yx.2 -r "Need the phase scope and design file"`, do the work, and close only this bead with
`sase bead close sase-1yx.2 --note "<what you verified>"`. Honor the epic's DECISIONS shown by
`sase bead read`; they are final, and only memory notes they authorize may be edited. Before closing, run
`sase bead epic-symbols sase-1yx.2`. If this phase still has `--epic-symbol` entries, resolve each symbol or
re-key the Justfile line to a still-open bead (the parent epic or a later phase). `sase bead close` refuses while
leftovers remain; they go stale the instant this phase closes and turn unrelated agents' `just check` red. Closing
an assigned phase bead is unaffected by the parent-close descendant guard. Do NOT close the parent epic or any ancestor plan bead. Any instruction in a phase
description or child plan to close an ancestor is preparation and evidence for that ancestor's land agent, not
authorization for a phase worker. Do not create beads yourself: record discovered follow-up work as a
`PROPOSED FOLLOW-UP:` entry via
`sase bead note sase-1yx.2 'PROPOSED FOLLOW-UP: <one-line summary — detail>'`; the epic's land agent triages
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

I'm reading the rails phase scope and epic plan; next I'll check the bead's notes, the dev-store rename status, and then load the planning skill.

Exploring the code for each of the five rails bugs; I'll delegate the two deep ones (reboot re-arm, dev-f gate turns) to parallel explorers and check the smaller ones myself.

I have what I need for each bug. Writing the plan now: an epic with one phase per fix plus a final install-gate phase.

Validation passed. Tightening four phase descriptions so each starts with `<id>: ` as the format asks, then revalidating.

I haven't fixed any of the rails bugs yet. This turn I wrote and submitted the plan for them, and nothing starts until the plan is approved. The plan passed validation and is staged as a child epic under `sase-1yx.2`; with standard autonomy it should approve and launch by itself. `sase-1yx.2` stays in progress until that child epic lands, which closes it automatically. No files were committed this turn; that was intentional.

**The plan has eight phases:**
- **`rearm`** (large, plans first): a new scheduler job, modelled on the existing `epic_liveness` job. After a reboot, it relaunches the dead agents of each open epic once per boot, through the same retry-safe recovery path that job already uses. Each relaunch posts one notice, and agents keep their names. Safety rules:
  - It skips agents someone stopped or killed on purpose.
  - It skips crashes that happened since the reboot.
  - It skips anything older than the job's install, so abandoned epics aren't revived.
  - It skips any epic someone has already restarted by hand.
- **`lost-monitors`** (medium): every monitor lost to a reboot posts one notice saying how to resume it. A monitor that only runs `sleep <duration>` (the usual way to wait) finishes at its original deadline and launches its follow-up once.
- **`gate-failed-branch`** (medium, half of dev-f): when Bryan approves a gate but its command fails, the gate now runs its declared failed-branch follow-up. Today it parks the gate as `accepted_failed` and never settles it.
- **`gate-kill-guard`** (large, the other half of dev-f): killing an agent row by any route (CLI by name or session, TUI focused, marked, group or clan) no longer kills a live gate's decision run. Planning found three ways the gate row picks up live process IDs that those kill paths then reach.
- **`core-freshness`** (medium, dev-6): `install-venv` in an agent-opened sase checkout builds `sase_core_rs` from a sase-core at or past `sase-core-revision.txt`, or fails loudly. It no longer falls back silently to the older published wheel.
- **`plugin-sources`** (small, dev-e): `install-dev` keeps git, URL and path plugin sources instead of rewriting them as bare PyPI requirements. The cause is in `tools/_sase_install_plan.py`, `_resolve_dev_plugin`.
- **`bead-wait-docs`** (small): corrects the `bead=` wait docs, which wrongly say waits read only the agent's own project store.
- **`install-gate`** (small, runs after all the others): writes the `ROLLOUT MANIFEST` note on `sase-1yx.2`, closes its own phase, then stages one gate, "Install sase with the rails fixes". Approving it runs the install; its follow-up checks the installed build and posts one ✅.

The new re-arm job ships switched on. It only goes live when Bryan approves that install gate, and it has a config switch to turn it off.

Two constraints from the parent epic apply. The tailnet bead rename (`tailnet-34.2`) is still in progress, so I didn't open the dev beads (dev-6, dev-e, dev-f). The plan works from the parent epic's descriptions plus what planning found in the code. Phases that resolve one of those bugs record a `DEV-CLOSE` note on `sase-1yx.2` for the parent epic's land agent. No phase may edit SASE memory, kill an agent row, or install anything outside the gate.
