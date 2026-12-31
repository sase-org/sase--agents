# Chat History - ace-run (sase-26h.1.13--plan)

- **TIMESTAMP:** 2026-12-31 07:47:11 EST
- **MODEL:** agy/gemini-4-neon-xhigh
- **AGENT:** sase-26h.1.13--plan

# Monitor handoff

This agent delegated the remaining work to a monitor turn.
Monitor ID: 6arc667cmy6t
Inspect with: sase monitor show 6arc667cmy6t
Monitor turn: sase-26h.1.13--mon
Directory: /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_18

Command:

```sh
just check
```

Reason:

Verify before host completion for sase-26h.1.13


## Prompt

%auto
#gh:gh_sase-org__sase
%id(13, clan=sase-26h.1, bead=sase-26h.1.13)
%model:@small
%w(sase-26h.1.11, for_epic=false)
%w(bead=sase-26h.1.11)
Can you complete the work for bead sase-26h.1.13? The bead is already reserved for you and assigned to your agent
name: it was set to status=in_progress before you started reading this, either by the `sase bead work` launch
checkpoint or by the runtime promoting an ad-hoc wait-time claim. Do not set the status by hand. If the host
notice says the bead was already closed when this run started, the run is attached to the closed bead. Only the
host notice tells you that; if `sase bead read` shows a closed bead and no host notice said so, you copied the
wrong ID — re-copy `sase-26h.1.13` from this prompt before concluding anything. Check
whether the earlier work landed before redoing anything. Only when the host notice said the bead was already
closed and the work is genuinely unfinished, run `sase bead open sase-26h.1.13` first. Otherwise never run
`sase bead open` on your own bead: it demotes an `in_progress` bead back to `open`. To view a bead, run
`sase bead read sase-26h.1.13 -r "<why you need this bead>"`. Read its
description and design file with `sase bead read sase-26h.1.13 -r "Need the phase scope and design file"`, do the work, and close only this bead with
`sase bead close sase-26h.1.13 --note "<what you verified>"`. If SASE says your bead changed, read it before you
continue. Honor the epic's DECISIONS shown by `sase bead read`; they are final, and only memory notes they
authorize may be edited. Before closing, run
`sase bead epic-symbols sase-26h.1.13`. If this phase still has `--epic-symbol` entries, resolve each symbol or
re-key the Justfile line to a still-open bead (the parent epic or a later phase). `sase bead close` refuses while
leftovers remain; they go stale the instant this phase closes and turn unrelated agents' `just check` red. Closing
an assigned phase bead is unaffected by the parent-close descendant guard. Do NOT close the parent epic or any ancestor plan bead. Any instruction in a phase
description or child plan to close an ancestor is preparation and evidence for that ancestor's land agent, not
authorization for a phase worker. Do not create beads yourself: record discovered follow-up work as a
`PROPOSED FOLLOW-UP:` entry via
`sase bead note sase-26h.1.13 'PROPOSED FOLLOW-UP: <one-line summary — detail>'`; the epic's land agent triages
these into task beads. A check failure that reproduces identically on the clean base tree does not keep this bead
open: record it as a `PROPOSED FOLLOW-UP:` entry (citing any task bead that already tracks it) and close anyway;
nothing relaunches a phase left open. Before planning, check the phase's notes: if an earlier agent already
worked this phase and left it open with recorded remaining work, that remainder did not fit one agent, so author
a child epic whose phases each fit one coding agent and whose land agent closes this phase instead of another
single-agent tale unless one coder can clearly finish everything left.

## Response

Implemented phase `require` (`sase-26h.1.13`) to refuse scheduled job agent launches (`proposed_launches`) when a job names no standing task, behind the `scheduled_agents_require_standing_task` sunset flag, and staged prepared host-completion verification (`just check`).

### What changed
1. **Verified live scheduled jobs across all three machines**:
   - Checked `chezmoi` (`origin/master` `74e9f8dd`: `sase.yml`, `sase_athena.yml`, `sase_apollo.yml`, `sase_hypnos.yml`), live `~/.config/sase/` on athena, [default_config.yml](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_18/src/sase/default_config.yml), `sase-bob`, `sase-telegram`, `bugyi-chops`, and `sase axe job doctor`.
   - Only `run_every/toobig_split` (`standing: file-size`), `run_every/release_watch[bob-cli]` (`standing: release`, `runs.review: each`), and `refresh_docs/refresh_docs` (`standing: docs`) emit `proposed_launches`; all three already name a standing task with `runs.observe` unset. Zero enabled jobs on athena, apollo, or hypnos would be refused.

2. **Sunset feature flag & schema**:
   - Created sunset flag `scheduled_agents_require_standing_task` via `sase flag new` (flag bead `sase-29v`, `remove_by: 2027-03-31 / 0.22.0`).
   - Registered it in [registry.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_18/src/sase/feature_flags/registry.py) and synced [sase.schema.json](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_18/src/sase/config/sase.schema.json) via `tools/sync_feature_flags_schema --write`.

3. **Runtime refusal, one-time notice, and doctor check**:
   - [chop_runner_script_result.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_18/src/sase/axe/chop_runner_script_result.py): When `source == "scheduled"`, `chop.standing is None`, and `scheduled_agents_require_standing_task` is On (default), scheduled `proposed_launches` launch nothing, release reserved `once_per` keys, record `action_failed` with an error naming both fix steps (`standing: <key>` and `sase standing new`), and notify once per configured job. When Off, launches proceed with the prior warning. Non-scheduled runs (`sase axe job run`, TUI manual), no-proposal ticks, dry runs, observe mode, mentors, hooks, Bob dispatch, and recovery agents are unchanged.
   - [standing_notices.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_18/src/sase/axe/standing_notices.py): Added `tell_missing_standing_task`, deduplicated once per configured job (`standing:no-standing-task:<routine>/<job>`).
   - [chop_doctor.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_18/src/sase/axe/chop_doctor.py): Updated `_standing_task_checks` and `_launched_on_schedule` for both flag states (including refused scheduled `action_failed` runs with proposals).

4. **Docs & glossary**:
   - Updated [standing-tasks.md](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_18/docs/reference/work-units/standing-tasks.md), [scheduler-jobs.md](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_18/docs/reference/automation/scheduler-jobs.md), [scheduler.md](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_18/docs/reference/automation/scheduler.md), [scheduler-configuration.md](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_18/docs/reference/automation/scheduler-configuration.md), [scheduler-behavior.md](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_18/docs/reference/config/scheduler-behavior.md), and [schedule-recurring-work.md](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_18/docs/guides/schedule-recurring-work.md), plus regenerated [integrations.md](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_18/docs/reference/config/integrations.md), [index.md](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_18/docs/reference/config/index.md), and [glossary.md](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_18/docs/reference/glossary.md).
   - Added the final sentence to [standing-task.md](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_18/sase/memory/glossary/standing-task.md) (authorized by `glossary_entries = yes`) and ran `sase memory init`.

5. **Tests & verification**:
   - Added both-states, one-time notification (across ticks, dismissals, and `for_each` instances), `once_per` release, non-scheduled (`oneshot`/`manual`), no-proposal, dry-run, and doctor tests in [test_axe_standing_launch.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_18/tests/test_axe_standing_launch.py) and [test_axe_standing_config.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_18/tests/test_axe_standing_config.py).
   - Verified targeted pytest suite, `just fix`, `ruff`, `mypy`, `tools/check_feature_flags`, `tools/check_docs`, `just docs-check`, `just _lint-symvision`, `just validate`, and zero `--epic-symbol` entries for `sase-26h.1.13`.
   - Recorded corroboration `PROPOSED FOLLOW-UP:` notes on `sase-26h.1.13` for known issues `sase-1up` and `sase-200`, and staged prepared host-completion monitor `6arc66` (`file:explicit:87b1447f2511f078627815eb`, tool run `bffeaa4dc7dbe0a332e9d8ce4d3f91e0`) to run `just check` and commit/close `sase-26h.1.13` on green.
