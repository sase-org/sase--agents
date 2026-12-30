# Chat History - ace-run (sase-29d--code)

- **TIMESTAMP:** 2026-12-30 13:32:53 EST
- **MODEL:** agy/gemini-4-neon-xhigh
- **AGENT:** sase-29d--code

# Monitor handoff

This agent delegated the remaining work to a monitor turn.
Monitor ID: aha4znebp5wt
Inspect with: sase monitor show aha4znebp5wt
Monitor turn: sase-29d--mon
Directory: /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23

Command:

```sh
sase tool run check
```

Reason:

Verify queue multiplier head-block fix for sase-29d and sase-295 with sase tool run check

Next action:

Inspect the sase tool run check result. If any NEW/UNKNOWN failure is caused by our changes in src/sase/macro/queue_directive.py, src/sase/core/runner_slots/_admission_capacity_records.py, or the added tests, fix it and re-verify (do not run just check-full). Once verification passes (or only confirmed pre-existing KNOWN/FLAKY failures remain): (1) Close sase-295 with sase bead close sase-295 --note naming the covering tests: tests/test_runner_slots.py::test_edited_multiplier_marker_clears_stale_meta_integer_capacity, tests/test_run_agent_runner_slot_scan_capacity.py::test_every_reader_agrees_on_waiter_admission_limit[edited-3-to-0.5x], and tests/test_core_agent_scan_wire_queue.py::test_only_null_integer_capacity_lets_multiplier_through. (2) Record the return on sase-29d BEFORE closing it: sase bead return sase-29d -o done -s "Preserve queue capacity multipliers across null scan fields and read all capacity fields from one source (also fixes sase-295)" -v "With 20 of 32 units in use, queue a %q:0.5x agent and then a plain one; the plain one starts while the 0.5x agent stays parked at limit 16." -e plan:202612/queue_multiplier_head_block.md. (3) Close sase-29d with sase bead close sase-29d --note including verification results and the rollout note: agents already queued when this is installed keep the old admission code until relaunched (until then, a plain number such as %q:16 instead of 0.5x avoids the block). (4) Finish by submitting /sase_final with a commit decision and bead_action close for the main repo with message "fix(queue): keep multiplier capacity across scans and unify record source".


## Prompt

%model:@small
#gh:gh_sase-org__sase
@plan:202612/queue_multiplier_head_block.md

The above plan has been reviewed and approved. Implement it now.


## Response

Implemented the approved plan (`plan:202612/queue_multiplier_head_block.md`) for `sase-29d` (and overlapping `sase-295`):

### Changes

1. **Null means absent for queue capacity multipliers** — [queue_directive.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23/src/sase/macro/queue_directive.py#L383-L394)
   - Updated `resolve_authored_queue_capacity_multiplier` to suppress the multiplier only when `data.get("queue_capacity")` or `data.get("wait_runners")` is not `None`, documenting that `None` means absent while keeping `0` and invalid non-null values suppressing the multiplier.
   - Left `resolve_authored_queue_capacity` unchanged.

2. **Unified capacity record projection from one source** — [_admission_capacity_records.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23/src/sase/core/runner_slots/_admission_capacity_records.py#L71-L143)
   - Replaced the separate `_record_queue_capacity`, `_record_queue_capacity_multiplier`, and inline `queue_capacity_explicit` lookups with `_source_queue_capacity` and `_record_queue_capacity_state`.
   - For parked records (`slot_requested_at`), mirrors `marker_runner_condition_state` and `marker_queue_capacity_multiplier_state`: a valid explicit integer (including `0`) or valid multiplier in `waiting` wins; otherwise an authored budget in `agent_meta` wins (so empty or implicit-zero slot markers keep the launch budget); otherwise implicit defaults stay intact.
   - For records without a slot request, preserves waiting-over-meta precedence while taking all three fields from the same source. Within a single source, `queue_capacity` wins over `wait_runners` and any non-null integer field suppresses a multiplier.

### Tests Added (verified failing before each fix, passing after)

- [test_core_agent_scan_wire_queue.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23/tests/test_core_agent_scan_wire_queue.py#L95-L155): Parametrized null, zero, positive, and invalid (`"bad"`, `-1`, `False`) values across both `queue_capacity` and `wait_runners`, including scan-wire round-tripping.
- [test_run_agent_runner_slot_scan_capacity.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23/tests/test_run_agent_runner_slot_scan_capacity.py#L272-L561):
  - Real-scanner reproduction at limit 32 with a weight-20 running agent: parking a `0.5x` waiter keeps its limit at 16 and lets a plain waiter behind it start.
  - Reader-agreement checks across candidate vs. fresh real scan vs. isolated `SASE_HOME` disk cache read (with in-memory cache invalidated and rescan forbidden) at limit 32 for default (`32`), `3` (`3`), `0.5x` (`16`), `1.5x` (`48`), and `3` edited to `0.5x` (`16`).
  - Slot-marker fallback (empty / implicit zero -> `3`) and explicit zero (`1` for weight-1) across both canonical and legacy `wait_runners` spellings.
- [test_runner_slots.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23/tests/test_runner_slots.py#L386-L488):
  - `sase-295` regression asserting `capacity_record_from_scan` sends `queue_capacity=None`, `wait_runners=None`, `queue_capacity_multiplier=0.6`, and `queue_capacity_explicit=False` / `wait_runners_explicit=False` when a `0.6x` marker overrides stale explicit `3` in `agent_meta`.
  - Direct wire tests for legacy fallback, explicit zero, implicit defaults, and non-parked precedence.

### Verification & Handoff

- Passed locally: `just fmt`, `just lint-keep-sorted`, `ruff format --check`, `ruff check`, `just toobig`, `just _lint-symvision`, and all 243 tests across `tests/test_runner_slots*.py`, `tests/test_run_agent_runner_slot*.py`, `tests/test_queue_directive.py`, `tests/test_core_agent_scan_wire_queue.py`, `tests/test_queue_capacity_multiplier_edits.py`, `tests/test_capacity_snapshot_parity.py`, and `tests/test_capacity_gate_to_admission.py`.
- Staged verify monitor `aha4zn` (ToolRun `21d074c2f3d905d719d8b68499910d3c`, `--timeout 120m`) to run `sase tool run check` across the shared check-slot queue, carry the uncommitted changes via `/sase_final` (`submission_required: false`, `omitted_submission_default: carry`), and hand off to the follow-up agent to close `sase-295`, record the `sase-29d` return, close `sase-29d` with the rollout note, and submit `/sase_final` with `commit` + `bead_action: "close"`.
