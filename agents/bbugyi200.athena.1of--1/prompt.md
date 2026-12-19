%queue(weight=1)
#fork:1of--code
%model:grok-4.6@xhigh

%macros_enabled:false
# Monitored command finished

**Command:**

```text
just check
```

**Directory:**

```text
/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_18
```

| | |
| --- | --- |
| **Outcome** | FAILED — exit 1 |
| **Started** | 2026-12-18T20:58:29.237475+00:00 |
| **Finished** | 2026-12-18T21:07:22.492914Z |
| **Elapsed** | 7m 37s of a 1h 0m 0s budget |
| **Output** | 8 KiB · evidence refs: `file:monitor-diagnostic-manifest:3d6jzvm3vmy7`, `file:monitor-retained-log:3d6jzvm3vmy7`, `file:monitor-stage:lint-symvision-428714-1797628035488526555-eca0ba39` · raw output omitted: `failed_diagnostics` · full log: `sase monitor show 3d6jzvm3vmy7 --all-lines` |
| **Tool run** | sase tool show d2a0bfc440fdd711c2d39017e8ce2f41 |

**Why this was monitored:** Verify before host completion

## Failure triage

verdict: new_failures — 4 NEW; exit 1

NEW lint (symvision): _is_remote in src/sase/bead/_stranded_facts_members.py — recorded evidence; no owner
NEW lint (symvision): _is_remote in src/sase/bead/epic_rearm.py — recorded evidence; no owner
NEW lint (symvision): _record_matches_assignee in src/sase/bead/_stranded_facts_snapshot.py — recorded evidence; no owner
NEW lint (symvision): _is_remote in src/sase/agent/auto_restart/inputs.py — recorded evidence; no owner
KNOWN 0; FLAKY 0

sase tool show d2a0bfc440fdd711c2d39017e8ce2f41 -j

## Selected diagnostics

<!--sase:budget-span:open:kind=newest_diagnostics;id=1-->
**Diagnostics (untrusted program output):**

```text
== lint (symvision) (failed exit 1) ==
[counts: output_bytes=2618, output_lines=12, retained_bytes=2618]
[validate_sase_core_rs_version] sase-core checkout is ahead of sase's compatibility window: source version 0.46.9 from /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_18/sase/repos/linked/sase-core/Cargo.toml does not satisfy `sase`'s `sase-core-rs==0.44.2` dependency in pyproject.toml. No action is needed: editable installs build from the checkout regardless, and `tools/ratchet_core_pin` moves the published pin on the release branch at release time.
[setup] Note: the sase-core checkout is ahead of the published sase-core-rs pin in pyproject.toml; dev installs build from /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_18/sase/repos/linked/sase-core regardless. This is normal — the release-branch reconciler ratchets the published pin at release time, so no action is needed here.
.venv/bin/python tools/setup_required_plugins
[setup] Installing required plugin sase-github>=0.2.5.
[setup] Installing required plugin sase-research-artifacts>=0.2.0.
SASE_SYMVISION_BEAD_STATUS_ONLY=1 BD_COMMAND=tools/sase_bead .venv/bin/symvision src/sase --exclude-decorator gate_command_entrypoint --exclude-decorator builtin_chop --epic-symbol "sase-1yx.8.1(ResearchClanStatus)" --epic-symbol "sase-1yx.8.1(ResearchReportRecord)" --epic-symbol "sase-1yx.8.1(lookup_research_clan)" --epic-symbol "sase-1yx.8.1(lookup_research_report)" --epic-symbol "sase-204.3(TaleFollowupModelRoute)" --epic-symbol "sase-204.3(validated_tale_followup_model_route)" --epic-symbol "sase-203.4(usage_stats_envelope)" --epic-symbol "sase-209.3(RelaunchHoldRecord)" --epic-symbol "sase-209.3(RelaunchHoldTarget)" --epic-symbol "sase-209.3(acquire_relaunch_bead_holds)" --epic-symbol "sase-209.3(attach_relaunch_hold_procs)" --epic-symbol "sase-209.3(extract_relaunch_bead_ids_from_prompt)" --epic-symbol "sase-209.3(relaunch_hold_target_for_agent)" --epic-symbol "sase-209.3(release_relaunch_holds)" --epic-symbol "sase-209.3(release_tui_relaunch_holds)" --epic-symbol "sase-209.3(rename_relaunch_hold_proc_id)" --epic-symbol "sase-209.3(restore_relaunch_holds_to_editing)" --epic-symbol "sase-209.3(settle_relaunch_holds_for_proc)" --epic-symbol "sase-209.3(transition_relaunch_holds_to_launching)" 
Error: Private functions/classes should not be imported. Make these public if they need to be imported by non-test files!:
  _is_remote in src/sase/bead/epic_rearm.py
  _is_remote in src/sase/bead/_stranded_facts_members.py
  _is_remote in src/sase/agent/auto_restart/inputs.py
  _record_matches_assignee in src/sase/bead/_stranded_facts_snapshot.py
error: recipe `_lint-symvision` failed on line 664 with exit code 1

```

<!--sase:budget-span:close:1-->

## Your next action

Inspect the monitor result, repair any failed or timed-out verification, and finish the original task.
%macros_enabled:true