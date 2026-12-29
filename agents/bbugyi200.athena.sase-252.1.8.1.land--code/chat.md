# Chat History - ace-run (sase-252.1.8.1.land--code)

- **TIMESTAMP:** 2026-12-28 23:50:05 EST
- **MODEL:** agy/gemini-4-neon-xhigh
- **AGENT:** sase-252.1.8.1.land--code

## Linked Chats

- 1. --plan — `~/.sase/chats/202612/gh_sase_org__sase-ace_run-sase_252_1_8_1_land__plan-261228_080018.md`
- **2. --code** — `~/.sase/chats/202612/gh_sase_org__sase-ace_run-sase_252_1_8_1_land__code-261228_080018.md`

## Prompt

%model:@medium
#gh:gh_sase-org__sase
@plan:202612/reboot_waits_for_host_work.md

The above plan has been reviewed and approved. Implement it now.


## Response

Implemented [reboot_waits_for_host_work.md](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/sase/repos/plans/202612/reboot_waits_for_host_work.md), verified all changes, closed `sase-252.1.8.1` and `sase-252.1.8`, updated the epic plan status, and submitted the `/sase_final` commit declaration for both `sase` and `plans`.

### Changes

1. **Settling monitors count as finishing work (live inventory only)**
   - [records.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/src/sase/reboot/records.py): Added `TurnRecords.is_settling_command` for monitors in a non-`lost` terminal `monitor_state` without `stopped_at` or `done.json`, reading `process_identity` from `monitor_supervisor_identity` while leaving `is_command` and `has_other_owner` unchanged for post-boot scans.
   - [inventory.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/src/sase/reboot/inventory.py): Retained current-boot settling monitors in `_live_groups` and matched their `monitor_id` against `active_monitors` so preview/wait no longer fail with `"Cannot match a watched command to its turn."`.
   - [_facts_reader.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/src/sase/reboot/_facts_reader.py): Described live settling monitors (`self._live_procs is not None`) as started agent turns in `turn_phase="finalizing"` with supervisor liveness so `sase-core` returns `finish_first` when alive (and skips dead supervisors), while post-boot recovery (`self._live_procs is None`) continues to leave abandoned settling monitors as `needs_you` without restarting them.

2. **Wait up to 30 seconds for finished runners to exit before ordering**
   - [_operation_watch.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/src/sase/reboot/_operation_watch.py): Tracked `(pid, process_identity)` for working/finishing turns (`pause` / `finish_first`); when a turn vanishes from inventory while that exact process is still alive and has not returned with a newer turn, `Watch.leaving()` tracks it for up to 30 seconds.
   - [operation.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/src/sase/reboot/operation.py): Delayed a core-approved `ready_to_order` in `_Operation._next` (covering both the main loop and `_order`'s final look) into a `Stage.WAITING` wait showing the leaving turn names, preserving cancel/helper-loss/launch-hold checks and proceeding without prompting after 30 seconds.

3. **Docs and tests**
   - [reboot-recovery.md](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/docs/reference/automation/reboot-recovery.md): Documented that finishing work includes a watched check that is committing and that SASE gives finished agents up to 30 seconds to exit.
   - [test_reboot_preview.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/tests/test_reboot_preview.py): Added preview tests for settling monitors (`completed`, `failed`, `timeout`, read-only), dead/settled monitors, and unmatched procs.
   - [test_reboot_operation.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/tests/test_reboot_operation.py): Added tests for leaving-runner exit wait, 30s timeout without prompting (interactive and non-interactive), cancel and helper loss during the wait, process reuse on a subsequent turn, and post-boot `needs_you` handling of an abandoned settling monitor.
   - [test_reboot_command_e2e.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/tests/fakey/test_reboot_command_e2e.py), [_reboot_command_harness.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/tests/fakey/_reboot_command_harness.py), [_reboot_harness.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/tests/fakey/_reboot_harness.py), [_bead_change_harness.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/tests/fakey/_bead_change_harness.py): Extended `test_a_commit_ends_before_the_reboot` to assert the finisher's PID exited and its `user-agent` completion notice is stored before the order, and added `test_a_monitor_commit_ends_before_the_reboot` using a prepared completion held in `pre-push`.

### Verification

- `just fix`: clean.
- `sase tool run check` (ToolRun `07c2474026f0a68a1ffcd408997dc44a`):
  - All 21 formatting, lint, docs, validation, and Symvision stages passed.
  - `test (scoped)`: 72,957 passed, 26 skipped, 43 failed; all 43 failures reproduced the known ambient `GIT_EDITOR=false` `git rebase --continue` bug (`sase-200`) and passed **43/43** when re-run with `GIT_EDITOR=true`.
- Targeted suites:
  - `tests/test_reboot_*.py` + `tests/test_axe_chop_reboot_recovery.py`: **728 passed**.
  - `tests/fakey/test_reboot_*.py`: **36 passed** (35/36 under default env, plus `test_everybody_comes_back_in_their_place[shutdown]` passed with `GIT_EDITOR=true`).
  - `tests/ace/tui/test_agents_bead_note_e2e.py`: **2 passed**.
- No `sudo`, real reboot, or real agent pause was run.

### Closing & Finalization

- Verified `sase bead epic-symbols sase-252.1.8.1` and `sase bead epic-symbols sase-252.1.8` are empty.
- Closed `sase-252.1.8.1` (without `--force`) with full verification note (which also closed parent phase bead `sase-252.1.8`, onto which a Phase `reboot` verification note was appended).
- Ran `just symvision` after closing: `All public/private classes/functions are used properly!`.
- Updated `status: done` in [planned_reboot.md](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/sase/repos/plans/202612/planned_reboot.md) and verified `just validate-committed-plans` passed with 0 errors.
- Confirmed `sase-252.1` and `sase-252` remain open.
- Submitted `/sase_final` commit declarations for `main` (`bead_action: "close"`) and `sdd:plans` (`bead_action: "keep"`).
