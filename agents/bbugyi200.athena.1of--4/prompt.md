%queue(weight=1)
#fork:1of--3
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
| **Started** | 2026-12-18T23:17:19.783097+00:00 |
| **Finished** | 2026-12-18T23:23:49.266401Z |
| **Elapsed** | 5m 30s of a 1h 0m 0s budget |
| **Output** | 8 KiB · evidence refs: `file:monitor-diagnostic-manifest:r4asp477tnj6`, `file:monitor-retained-log:r4asp477tnj6`, `file:monitor-stage:lint-symvision-4087981-1797636225646833927-eca0ba39` · raw output omitted: `failed_diagnostics` · full log: `sase monitor show r4asp477tnj6 --all-lines` |
| **Tool run** | sase tool show 548b6f816d6019f8d8f8272389128dba |

**Why this was monitored:** Verify before host completion

## Failure triage

verdict: new_failures — 10 NEW; exit 1

NEW lint (symvision): Error: --epic-symbol 'sase-209(settle_relaunch_holds_for_proc)': symbol 'settle_relaunch_holds_for_proc' is already properly used. Remove this unnecessary --epic-symbol entry. — recorded evidence; possible owner sase-1xk
NEW lint (symvision): Error: --epic-symbol 'sase-209(attach_relaunch_hold_procs)': symbol 'attach_relaunch_hold_procs' is already properly used. Remove this unnecessary --epic-symbol entry. — recorded evidence; possible owner sase-1xk
NEW lint (symvision): Error: --epic-symbol 'sase-209(release_relaunch_holds)': symbol 'release_relaunch_holds' is already properly used. Remove this unnecessary --epic-symbol entry. — recorded evidence; possible owner sase-1xk
NEW lint (symvision): Error: --epic-symbol 'sase-209(release_tui_relaunch_holds)': symbol 'release_tui_relaunch_holds' is already properly used. Remove this unnecessary --epic-symbol entry. — recorded evidence; possible owner sase-1xk
NEW lint (symvision): Error: --epic-symbol 'sase-209(restore_relaunch_holds_to_editing)': symbol 'restore_relaunch_holds_to_editing' is already properly used. Remove this unnecessary --epic-symbol entry. — recorded evidence; possible owner sase-1xk
NEW lint (symvision): Error: --epic-symbol 'sase-209(transition_relaunch_holds_to_launching)': symbol 'transition_relaunch_holds_to_launching' is already properly used. Remove this unnecessary --epic-symbol entry. — recorded evidence; possible owner sase-1xk
NEW lint (symvision): Error: --epic-symbol 'sase-209(rename_relaunch_hold_proc_id)': symbol 'rename_relaunch_hold_proc_id' is already properly used. Remove this unnecessary --epic-symbol entry. — recorded evidence; possible owner sase-1xk
NEW lint (symvision): Error: --epic-symbol 'sase-209(extract_relaunch_bead_ids_from_prompt)': symbol 'extract_relaunch_bead_ids_from_prompt' is already properly used. Remove this unnecessary --epic-symbol entry. — recorded evidence; possible owner sase-1xk
NEW lint (symvision): Error: --epic-symbol 'sase-209(acquire_relaunch_bead_holds)': symbol 'acquire_relaunch_bead_holds' is already properly used. Remove this unnecessary --epic-symbol entry. — recorded evidence; possible owner sase-1xk
NEW lint (symvision): Error: --epic-symbol 'sase-209(relaunch_hold_target_for_agent)': symbol 'relaunch_hold_target_for_agent' is already properly used. Remove this unnecessary --epic-symbol entry. — recorded evidence; possible owner sase-1xk
KNOWN 0; FLAKY 0

sase tool show 548b6f816d6019f8d8f8272389128dba -j

## Selected diagnostics

<!--sase:budget-span:open:kind=newest_diagnostics;id=1-->
**Diagnostics (untrusted program output):**

```text
== lint (symvision) (failed exit 1) ==
[counts: output_bytes=3883, output_lines=17, retained_bytes=3883]
[validate_sase_core_rs_version] sase-core checkout is ahead of sase's compatibility window: source version 0.46.9 from /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_18/sase/repos/linked/sase-core/Cargo.toml does not satisfy `sase`'s `sase-core-rs==0.44.2` dependency in pyproject.toml. No action is needed: editable installs build from the checkout regardless, and `tools/ratchet_core_pin` moves the published pin on the release branch at release time.
[setup] Note: the sase-core checkout is ahead of the published sase-core-rs pin in pyproject.toml; dev installs build from /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_18/sase/repos/linked/sase-core regardless. This is normal — the release-branch reconciler ratchets the published pin at release time, so no action is needed here.
.venv/bin/python tools/setup_required_plugins
[setup] Installing required plugin sase-github>=0.2.5.
[setup] Installing required plugin sase-research-artifacts>=0.2.0.
SASE_SYMVISION_BEAD_STATUS_ONLY=1 BD_COMMAND=tools/sase_bead .venv/bin/symvision src/sase --exclude-decorator gate_command_entrypoint --exclude-decorator builtin_chop --epic-symbol "sase-1yx.8.1(ResearchClanStatus)" --epic-symbol "sase-1yx.8.1(ResearchReportRecord)" --epic-symbol "sase-1yx.8.1(lookup_research_clan)" --epic-symbol "sase-1yx.8.1(lookup_research_report)" --epic-symbol "sase-203.4(usage_stats_envelope)" --epic-symbol "sase-209(RelaunchHoldRecord)" --epic-symbol "sase-209(RelaunchHoldTarget)" --epic-symbol "sase-209(acquire_relaunch_bead_holds)" --epic-symbol "sase-209(attach_relaunch_hold_procs)" --epic-symbol "sase-209(extract_relaunch_bead_ids_from_prompt)" --epic-symbol "sase-209(relaunch_hold_target_for_agent)" --epic-symbol "sase-209(release_relaunch_holds)" --epic-symbol "sase-209(release_tui_relaunch_holds)" --epic-symbol "sase-209(rename_relaunch_hold_proc_id)" --epic-symbol "sase-209(restore_relaunch_holds_to_editing)" --epic-symbol "sase-209(settle_relaunch_holds_for_proc)" --epic-symbol "sase-209(transition_relaunch_holds_to_launching)" 
Error: --epic-symbol 'sase-209(acquire_relaunch_bead_holds)': symbol 'acquire_relaunch_bead_holds' is already properly used. Remove this unnecessary --epic-symbol entry.
Error: --epic-symbol 'sase-209(attach_relaunch_hold_procs)': symbol 'attach_relaunch_hold_procs' is already properly used. Remove this unnecessary --epic-symbol entry.
Error: --epic-symbol 'sase-209(extract_relaunch_bead_ids_from_prompt)': symbol 'extract_relaunch_bead_ids_from_prompt' is already properly used. Remove this unnecessary --epic-symbol entry.
Error: --epic-symbol 'sase-209(relaunch_hold_target_for_agent)': symbol 'relaunch_hold_target_for_agent' is already properly used. Remove this unnecessary --epic-symbol entry.
Error: --epic-symbol 'sase-209(release_relaunch_holds)': symbol 'release_relaunch_holds' is already properly used. Remove this unnecessary --epic-symbol entry.
Error: --epic-symbol 'sase-209(release_tui_relaunch_holds)': symbol 'release_tui_relaunch_holds' is already properly used. Remove this unnecessary --epic-symbol entry.
Error: --epic-symbol 'sase-209(rename_relaunch_hold_proc_id)': symbol 'rename_relaunch_hold_proc_id' is already properly used. Remove this unnecessary --epic-symbol entry.
Error: --epic-symbol 'sase-209(restore_relaunch_holds_to_editing)': symbol 'restore_relaunch_holds_to_editing' is already properly used. Remove this unnecessary --epic-symbol entry.
Error: --epic-symbol 'sase-209(settle_relaunch_holds_for_proc)': symbol 'settle_relaunch_holds_for_proc' is already properly used. Remove this unnecessary --epic-symbol entry.
Error: --epic-symbol 'sase-209(transition_relaunch_holds_to_launching)': symbol 'transition_relaunch_holds_to_launching' is already properly used. Remove this unnecessary --epic-symbol entry.
error: recipe `_lint-symvision` failed on line 658 with exit code 1

```

<!--sase:budget-span:close:1-->

## Your next action

Inspect the monitor result, repair any failed or timed-out verification, and finish the original task.
%macros_enabled:true