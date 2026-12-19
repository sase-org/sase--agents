# Chat History - ace-run (sase-209.land--1)

- **TIMESTAMP:** 2026-12-18 18:45:28 EST
- **MODEL:** agy/gemini-4-neon-high
- **AGENT:** sase-209.land--1

# Monitor handoff

This agent delegated the remaining work to a monitor turn.
Monitor ID: p1yns1jkjen4
Inspect with: sase monitor show p1yns1jkjen4
Monitor turn: sase-209.land--mon-0
Directory: /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_25

Command:

```sh
just check
```

Reason:

Verify sase-209 landing fixes (including _begin_inflight_deferred_kill sync fallback) and epic-symbol cleanup before host completion


## Prompt

%queue(weight=1)
%macros_enabled:false
# Previous Continuation

This fork uses versioned continuation replay. Blocks are stable, parent-first projections of exact continuation nodes; any historical source without recoverable node provenance is represented as an opaque legacy boundary.

- **Projection version:** `1`
- **Ordered nodes:** `1`

## Continuation Block `block:v1:ff6e4515a8e45b3fc260bb82c4e21d83`

- **Node:** `agent-delta:20261218113452:a9472ee258afa1e7`
- **Kind:** `agent_delta`
- **Parents:** (none)
- **Content:** `local:continuation/records/agent_delta/agent-delta:20261218113452:a9472ee258afa1e7.json`
- **Checkpoint:** `local:continuation/checkpoints/monitor_handoff-c51f0fee80d440b0.json`

### User

**Protected user instruction.** Carry this request unless an explicit attributed update supersedes it.

%auto
#gh:gh_sase-org__sase
%id(land, clan=sase-209, bead=sase-209)
%model:@large
%w(sase-209.1,sase-209.2,sase-209.3, for_epic=false)
%w(bead=sase-209.1)
%w(bead=sase-209.2)
%w(bead=sase-209.3)
You are the land agent for epic bead sase-209: verify the epic is truly complete, integrate it with changes
that landed since it started, then close it out.

Do not run `just check-full` unless this prompt or the user explicitly tells you to. File-change verification is
`just check`. A `just check` pass with a `just check-full` failure is a test-infrastructure bug, not remaining
epic work.

1. Verify. Run `sase bead read sase-209 -r "Need the epic scope, children, and linked plan file"`, review the epic bead's own notes, then
   run `sase bead read <child-id> -r "Need the child scope and notes"` on every child and review every child note. Confirm each note was addressed, and confirm the work honored the epic's DECISIONS, and read the
   actual source code and the epic's commits (bead IDs appear in commit messages) to confirm the work previous
   agents reported complete really is. While reviewing child beads, collect every `PROPOSED FOLLOW-UP:` note entry.
   Also audit every `NO COMMIT (<kind>): <detail>` child note: confirm the phase truly needed no commit, and treat
   a `blocked`, `incomplete`, or `unexplained` one as unfinished epic work until you verify otherwise.

2. Integrate. Changes committed since this epic started could not integrate with this epic's feature while it was
   incomplete. Find them (e.g. `git log` since the first commit mentioning sase-209, excluding the epic's own
   commits; in a PR workflow also review commits on the base branch) and update anything that should now use what
   this epic added or that duplicates or conflicts with it. This integration is part of the epic's work.

3. Land. Unresolved issues caused by this epic remain epic work: plan and finish them before closing. For each
   genuinely distinct follow-up that is not caused by the epic, use `/sase_new_task` with details identifying the
   proposing bead; it will corroborate a duplicate, attach a causally related active-epic issue, or create a sized
   task as appropriate. Record every outcome, including why any proposal was declined, in your close note. Before
   closing, run `sase bead epic-symbols sase-209`. Every listed `--epic-symbol` entry is keyed to this epic
   or one of its phases and goes stale the instant that bead closes. For each entry, either resolve the symbol
   (wire it up, privatize it, add a non-test pragma, or delete it per the Symvision epic-whitelist policy) or,
   only when a still-open later bead still needs the exemption, re-key the Justfile line to that open bead. Do not
   leave that judgment for the next agent. `sase bead close` refuses while any of these entries remain. If `sase bead read sase-209` shows a linked `task` `parent_bead` with `close_requires_return` and `close_on_delegated_child`, record `sase bead return <parent-bead> -o done -s "<summary>" -v "<verify>" -e <evidence...>` (or `--no-evidence "<why>"` if non-artifact/non-commit) before closing `sase-209` so delegated parent close can roll up the task in the same step. Close the
   epic with `sase bead close sase-209 --note "<what you verified in steps 1-2>"`. After closing, run
   `just symvision` if available to confirm the whitelist is clean. Finally, set `status: done` in the frontmatter
   of the epic's plan file (the PLAN path shown by `sase bead read`). If the close is rejected because leftover
   `--epic-symbol` entries remain, finish that cleanup and close again. If the close is rejected because named
   phases were never completed: finish or reopen them, or record the outcome deliberately with
   `--force --reason ... --resolution canceled|superseded`. Never force merely to make the command succeed, and
   never use `--force` to advance a successful nested landing.

If steps 1-2 uncover remaining work, use your /sase_plan skill to plan it and complete the skill's tier-aware
validate/revalidate/propose loop. Plan only the remaining work. Prefer `tier: tale`: choose a tale whenever one
coding agent can finish the remaining work directly (`xsmall`, `small`, or `medium` per the SASE size guidance).
Author a child `epic` only when the remaining work genuinely needs multiple agents or phases, or is too large
(`large`/`xlarge`) for one agent to implement directly. A tale has no land agent of its own and nothing resumes
this landing after its coder finishes, so a lander-authored tale must finish the landing itself. The tale's
closeout must never wait for, or be ordered after, a step that needs this work's own commit (its SHA, push, or
CI result): closing the epic in the same turn as the final code is the normal landing. After proposing, finish
through `/sase_final` so this lander's integration edits commit before the host adopts the proposal. Before
proposing the tale, finish the step-3 follow-up triage yourself: for each genuinely distinct follow-up that is not caused by
the epic, use `/sase_new_task` with details identifying the proposing bead, and record every outcome, including why
any proposal was declined, with `sase bead note sase-209 "..."`. The tale's final step must be this epic's
closeout, written concretely so the coder needs no other context: resolve or re-key every
`sase bead epic-symbols sase-209` entry, then close the epic with
`sase bead close sase-209 --note "<verification>"`, run `just symvision`, and set `status: done` in the
epic's plan file (the PLAN path shown by `sase bead read`); when the epic has a `parent_bead`, handle that parent
as described in the final paragraph below, using the concrete parent ID. The step-3 rules still apply in the tale:
never use `--force` merely to make the close succeed, and never use `--force` to advance a successful nested
landing. For the child-epic path: Do not include this epic's close, symvision pass, or plan-file status update
as a child phase; the child epic's `parent_bead` link is the handoff that lets its land agent resume this
interrupted landing after the child lands.

After the current epic closes, inspect the linked `parent_bead` from `sase bead read sase-209 -r "Need the parent link"`. If there is
no parent bead, finish normally. If the parent is a phase bead, verify this child plan completed the work required
by that phase, close only that parent phase normally with `sase bead close <parent-bead> --note "<what you
verified>"`, and leave the containing epic to its already-waiting land agent. If the parent is a task bead,
check whether it was already closed automatically by delegated parent close or still remains open (for example,
when delegated rollup was withheld until its return is recorded or it did not set `close_on_delegated_child`): verify
this child plan completed the work required by that task, record `sase bead return <parent-bead> -o done -s "<summary>" -v "<verify>" -e <evidence...>`
if `close_requires_return` is true and no return is recorded yet, and close `<parent-bead>` normally with
`sase bead close <parent-bead> --note "<what you verified>"`. If the parent is a plan bead, review
the parent's previous landing note, all descendants and notes, linked plan file, and post-child drift; rerun
descendant and linked-plan readiness checks before closing it. When the parent plan is still complete, retire any leftover `--epic-symbol`
entries first (`sase bead epic-symbols <parent-bead>`), close it normally with
`sase bead close <parent-bead> --note "<what you rechecked>"`, confirm with `just
symvision`, mark its linked plan file done, and then repeat through directly parented plan ancestors
while each remains fully complete. Stop at the first incomplete or ambiguous parent, record a note on that parent describing the blocker,
and report it in your final response.

### Checkpoint

- **Kind:** `monitor_handoff`

### Assistant

<!--sase:budget-span:open:kind=checkpoint;id=1;checkpoint_ref=local%3Acontinuation%2Fcheckpoints%2Fmonitor_handoff-c51f0fee80d440b0.json;covered=agent-delta%3A20261218113452%3Aa9472ee258afa1e7-->
Epic `sase-209` (Suppress stranded-bead notifications during `,x` kill-and-edit) has been verified, integrated, cleaned up, and handed off to a prepared-completion verification monitor (`n4qg1v`, intent `file:explicit:f387dea134fd5c5065a301b2`, ToolRun `ab89e8a968a25e8eb4f148ee6bb38462`) that will commit both repositories and close `sase-209` once `just check` passes. `sase-209` has no `parent_bead`.

### 1. Verification & Integration
- **Phases verified against [suppress_stranded_on_kill_and_edit.md](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_25/sase/repos/plans/202612/suppress_stranded_on_kill_and_edit.md) and both DECISIONS (`cancel_release = immediate`, `include_wait_relaunch = yes`)**:
  - `sase-209.1` (`sase-core` commit `941b4303`): additive `relaunch_in_flight` on `StrandedWorkBeadFactsWire` (v2) and `ZombiePlanOwnerFactsWire` (v1), `owned`/`relaunch` classification after `bead_owner`, and Rust + PyO3 tests.
  - `sase-209.2` (`sase` commit `83cb978037`): `sase-core-revision.txt` ratcheted to `941b4303`, durable per-operation hold store in [relaunch_hold.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_25/src/sase/bead/relaunch_hold.py), collector wiring, and cache fingerprint invalidation.
  - `sase-209.3` (`sase` commit `65fd0273c7`): TUI `,x`/`,X`/`w` relaunch hold lifecycle wiring and reference docs updates. No child `NO COMMIT` notes were present.
- **Post-epic drift audit**: Reviewed all commits landed since `sase-209` started in `sase` (13 commits) and `sase-core` (2 snippet commits); no conflicts or unintegrated stranded/zombie/relaunch paths.

### 2. Landing Fixes & Epic-Symbol Cleanup
- **Fixed `_pending_space_prefill` retirement in [_types.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_25/src/sase/ace/tui/actions/agent_workflow/_types.py)**: Restored the `_pending_space_prefill = None` cleanup block back to `invalidate_prompt_session` (which `sase-209.3` had accidentally split into `cancel_relaunch_hold_preparations`).
- **Fixed shared-operation bar replacement ordering in [_kill_last_launch.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_25/src/sase/ace/tui/actions/agent_workflow/_kill_last_launch.py)**: `_begin_inflight_deferred_kill` now unmounts any prior prompt bar sharing the same `RelaunchOperation` before restoring holds to `"editing"`, preventing `_mount_inflight_launch_prompt` from wiping newly restored holds.
- **Resolved all 12 `sase-209` `--epic-symbol` rows**: Removed all 12 rows from [Justfile](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_25/Justfile) (10 already have production TUI callers) and privatized internal-only `_RelaunchHoldRecord`/`_RelaunchHoldTarget` in [relaunch_hold.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_25/src/sase/bead/relaunch_hold.py).
- **Clarified docs in [bead-lifecycles.md](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_25/docs/reference/work-units/bead-lifecycles.md)**: Removed misleading "When enabled," wording for `w` wait-relaunch holds.
- **Added missing Phase 3 lifecycle tests in [test_relaunch_bead_hold_lifecycle.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_25/tests/ace/tui/test_relaunch_bead_hold_lifecycle.py)**: Added coverage for `_pending_space_prefill` retirement, running-agent `,x`, `w` wait-relaunch, in-flight `,X` replacing a shared bar, stash fallback release, `Ctrl+G` external editor suspend/cancel, and `on_unmount` cleanup.
- **Marked plan done**: Updated `status: done` in [suppress_stranded_on_kill_and_edit.md](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_25/sase/repos/plans/202612/suppress_stranded_on_kill_and_edit.md).

### 3. Follow-Up Triage & Local Verification
- `sase-209.2` `PROPOSED FOLLOW-UP` (`test_a_supervisor_killed_while_its_followup_starts_is_settled` load flake): Filed ready `large` flake task `sase-20e` via `/sase_new_task`.
- `sase-209.3` `PROPOSED FOLLOW-UP` (stale `sase-204.3` `Justfile` epic-symbol rows): Declined — already removed on `master` in commit `1a7b6da530`.
- Recorded full verification and follow-up outcomes as a note on `sase-209`.
- Local checks passed: `just _lint-symvision` (clean), `just fix`, `mypy` on all 4 edited Python files, and `49 passed` across [test_relaunch_bead_hold.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_25/tests/test_relaunch_bead_hold.py), [test_relaunch_bead_hold_lifecycle.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_25/tests/ace/tui/test_relaunch_bead_hold_lifecycle.py), and [test_kill_and_edit_last_launch_dispatch.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_25/tests/ace/tui/test_kill_and_edit_last_launch_dispatch.py). Full `just check` is staged via prepared-completion monitor `n4qg1v` (`bead_action: "close"` on `main`, `bead_action: "keep"` on `sdd:plans`).
<!--sase:budget-span:close:1-->

---

%macros_enabled:true
# New Query
%model:gemini-4-neon-high

%macros_enabled:false
# Monitored command finished

**Command:**

```text
just check
```

**Directory:**

```text
/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_25
```

| | |
| --- | --- |
| **Outcome** | FAILED — exit 1 |
| **Started** | 2026-12-18T23:07:04.736130+00:00 |
| **Finished** | 2026-12-18T23:33:44.163291Z |
| **Elapsed** | 25m 40s of a 1h 0m 0s budget |
| **Output** | 188 KiB · evidence refs: `file:monitor-diagnostic-manifest:n4qg1vxcypkr`, `file:monitor-retained-log:n4qg1vxcypkr`, `file:monitor-stage:lint-mypy-3644250-1797635357140858255-ea64721f`, `file:monitor-stage:test-scoped-199164-1797636820797848529-8949acab` · raw output omitted: `failed_diagnostics` · full log: `sase monitor show n4qg1vxcypkr --all-lines` |
| **Tool run** | sase tool show ab89e8a968a25e8eb4f148ee6bb38462 |

**Why this was monitored:** Verify sase-209 landing fixes and epic-symbol cleanup before host completion

## Failure triage

verdict: new_failures — 15 NEW, 4 KNOWN; exit 1

NEW test (scoped): FAILED tests/test_gate_finish_phase.py::test_bead_reuse_does_not_resolve - Ty... — recorded evidence; no owner
NEW test (scoped): FAILED tests/test_gate_finish_gaps_routes.py::test_bead_reuse_agent_caller_on_reviewer_memory_yes — recorded evidence; no owner
NEW test (scoped): FAILED tests/test_gate_finish_gaps_routes.py::test_bead_reuse_writes_no_sibling_from_reader_env — recorded evidence; no owner
NEW test (scoped): FAILED tests/test_gate_finish_gaps_routes.py::test_bead_work_caller_classification[env0-reviewer] — recorded evidence; no owner
NEW test (scoped): FAILED tests/test_gate_finish_phase.py::test_bead_reuse_partial_stamp_raises — recorded evidence; no owner
NEW test (scoped): FAILED tests/test_gate_finish_gaps_routes.py::test_bead_fresh_stamp_surfaces_resolver_errors — recorded evidence; no owner
NEW test (scoped): FAILED tests/ace/tui/test_kill_and_edit_proc_id_rekey.py::test_pending_placeholder_kill_survives_durable_proc_id_rekey — recorded evidence; no owner
NEW test (scoped): FAILED tests/test_gate_finish_phase.py::test_bead_reuse_invalid_attribution_raises — recorded evidence; no owner
NEW test (scoped): FAILED tests/ace/tui/test_kill_and_edit_inflight.py::test_waiting_row_takes_dismiss_path — recorded evidence; no owner
NEW test (scoped): FAILED tests/ace/tui/test_kill_and_edit_inflight.py::test_admission_complete_false_kills_returned_results_and_warns — recorded evidence; no owner
KNOWN 4; FLAKY 0

sase tool show ab89e8a968a25e8eb4f148ee6bb38462 -j

## Selected diagnostics

<!--sase:budget-span:open:kind=newest_diagnostics;id=1-->
**Diagnostics (untrusted program output):**

```text
== lint (mypy) (failed exit 1) ==
[counts: output_bytes=1832, output_lines=12, retained_bytes=1832]
[validate_sase_core_rs_version] sase-core checkout is ahead of sase's compatibility window: source version 0.46.9 from /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_25/sase/repos/linked/sase-core/Cargo.toml does not satisfy `sase`'s `sase-core-rs==0.44.2` dependency in pyproject.toml. No action is needed: editable installs build from the checkout regardless, and `tools/ratchet_core_pin` moves the published pin on the release branch at release time.
[setup] Note: the sase-core checkout is ahead of the published sase-core-rs pin in pyproject.toml; dev installs build from /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_25/sase/repos/linked/sase-core regardless. This is normal — the release-branch reconciler ratchets the published pin at release time, so no action is needed here.
.venv/bin/python tools/setup_required_plugins
[setup] Installing required plugin sase-github>=0.2.5.
[setup] Installing required plugin sase-research-artifacts>=0.2.0.
.venv/bin/mypy
src/sase/artifact_links/derive/_plan_research.py:34: error: Incompatible types in assignment (expression has type "tuple[str, ...]", variable has type "tuple[str]")  [assignment]
src/sase/bead/plan_archive_doctor.py:457: error: Incompatible return value type (got "str", expected "Literal['tale', 'epic', 'legend']")  [return-value]
src/sase/bead/_cli_work_from_plan_transaction.py:88: error: Argument "tier" to "archive_plan_file" has incompatible type "str"; expected "Literal['tale', 'epic', 'legend']"  [arg-type]
src/sase/scripts/sase_clan_summary_epic.py:346: error: Incompatible types in assignment (expression has type "tuple[tuple[str, tuple[Issue, ...]], ...]", variable has type "tuple[()]")  [assignment]
Found 4 errors in 4 files (checked 6948 source files)
error: recipe `_lint-mypy` failed on line 386 with exit code 1
== test (scoped) (failed exit 1) ==
[counts: output_bytes=152956, output_lines=1889, retained_bytes=152956]
[validate_sase_core_rs_version] sase-core checkout is ahead of sase's compatibility window: source version 0.46.9 from /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_25/sase/repos/linked/sase-core/Cargo.toml does not satisfy `sase`'s `sase-core-rs==0.44.2` dependency in pyproject.toml. No action is needed: editable installs build from the checkout regardless, and `tools/ratchet_core_pin` moves the published pin on the release branch at release time.
[setup] Note: the sase-core checkout is ahead of the published sase-core-rs pin in pyproject.toml; dev installs build from /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_25/sase/repos/linked/sase-core regardless. This is normal — the release-branch reconciler ratchets the published pin at release time, so no action is needed here.
.venv/bin/python tools/setup_required_plugins
[setup] Installing required plugin sase-github>=0.2.5.
[setup] Installing required plugin sase-research-artifacts>=0.2.0.

┌───────────────────────────────────────────────────────┐
│                RUNNING: just test-scoped              │
└───────────────────────────────────────────────────────┘

---------- Running diff-scoped pytest selection... ----------
test selection escalated to the full suite (rules: justfile); 6221 test files in scope
coverage contexts: not consulted — the run escalates to the full suite, so ground truth had nothing to add
escalating to the governed full test lane (rules: justfile)
============================= test session starts ==============================
platform linux -- Python 3.14.7, pytest-9.1.1, pluggy-1.6.0
rootdir: /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_25
configfile: pyproject.toml
testpaths: tests
plugins: hypothesis-6.168.0, cov-7.1.0, asyncio-1.4.0, inline-snapshot-0.35.4, xdist-3.8.0, mock-3.15.1
asyncio: mode=Mode.AUTO, debug=False, asyncio_default_fixture_loop_scope=None, asyncio_default_test_loop_scope=function
created: 14/14 workers
14 workers [67545 items]

........................................................................ [  0%]
........................................................................ [  0%]
........................................................................ [  0%]
........................................................................ [  0%]
........................................................................ [  0%]
........................................................................ [  0%]
........................................................................ [  0%]
........................................................................ [  0%]
........................................................................ [  0%]
........................................................................ [  1%]
........................................................................ [  1%]
........................................................................ [  1%]
........................................................................ [  1%]
........................................................................ [  1%]
........................................................................ [  1%]
........................................................................ [  1%]
........................................................................ [  1%]
........................................................................ [  1%]
........................................................................ [  2%]
........................................................................ [  2%]
........................................................................ [  2%]
........................................................................ [  2%]
........................................................................ [  2%]
........................................................................ [  2%]
........................................................................ [  2%]
........................................................................ [  2%]
........................................................................ [  2%]
........................................................................ [  2%]
........................................................................ [  3%]
........................................................................ [  3%]
........................................................................ [  3%]
........................................................................ [  3%]
....................................................s................... [  3%]
........................................................................ [  3%]
........................................................................ [  3%]
........................................................................ [  3%]
........................................................................ [  3%]
........................................................................ [  4%]
........................................................................ [  4%]
........................................................................ [  4%]
........................................................................ [  4%]
........................................................................ [  4%]
........................................................................ [  4%]
........................................................................ [  4%]
........................................................................ [  4%]
........................................................................ [  4%]
........................................................................ [  5%]
........................................................................ [  5%]
........................................................................ 

```

<!--sase:budget-span:close:1-->

## Your next action

Inspect the monitor result, repair any failed or timed-out verification, and finish the original task.
%macros_enabled:true

## Response

Repaired the in-flight deferred-kill failure caught by monitor `n4qg1v` (`ToolRun ab89e8a968a25e8eb4f148ee6bb38462`), recorded the unrelated `sase-208.5` failures on `sase-208`, and staged a new prepared-completion verification monitor (`p1yns1`, intent `file:explicit:f409893daf45f2ff64bd93bf`, `accept: "no-new"`, `ToolRun 8fd5be942f3907d55eae706e504aa7d2`) to commit both repositories and close `sase-209`.

### 1. Root Cause & Fix (7 failures caused by `sase-209.3`)
- In [_kill_last_launch.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_25/src/sase/ace/tui/actions/agent_workflow/_kill_last_launch.py#L279-L293), `_begin_inflight_deferred_kill` spawned a raw daemon `threading.Thread` when `run_worker` was absent or raised, causing a race in synchronous mixin unit tests where `record.state` remained `KILL_PREPARING` after `_kill_and_edit_last_launch()` returned.
- Updated `_begin_inflight_deferred_kill` to run `prepare_holds()` synchronously when `run_worker` is not callable or raises (matching `_entry_relaunch.py`, `_launch_hold_guard.py`, and `_launch_submission.py`), while keeping off-thread worker execution whenever `run_worker` is present.

### 2. Unrelated Pre-Existing Failures on `05b857bc8c` (`sase-208.5`)
- **4 `lint (mypy)` errors**: Already `KNOWN` from `sase-208.5` (`05b857bc8c`).
- **9 `test_gate_finish_*` failures** (`tests/test_gate_finish_gaps_exec.py`, `tests/test_gate_finish_gaps_routes.py`, `tests/test_gate_finish_phase.py`): Caused by `sase-208.5` (`05b857bc8c`) adding a required keyword-only `tier` parameter to `_stamp_bead_work_decisions()` and `_reuse_stamped_bead_work_answers()` in `src/sase/bead/cli_work_from_plan.py`, and independently reproduced in workspace 23 (`ToolRun 91d47ad8e0199458b326c88fbee9c538`). Ran `/sase_new_task` and attached a `DISCOVERED ISSUE:` note on active epic `sase-208`.

### 3. Local Verification & Prepared Completion
- **Tests**: `153 passed` across `tests/ace/tui/test_kill_and_edit*.py`, `tests/ace/tui/test_relaunch*.py`, and `tests/test_relaunch_bead_hold.py` plus `48 passed` across `tests/ace/tui/test_agent_jump_clan_members.py`, `tests/ace/tui/test_agent_tab_cross_nav_entry_points.py`, `tests/ace/tui/test_launch_proc_handle_rekey.py`, and `tests/ace/tui/test_pending_launch.py` (**201/201 passed**).
- **Lint & formatting**: `just fix`, `ruff check`, `mypy` on all 4 edited Python files, and `just _lint-symvision` all passed cleanly.
- **Handoff**: Recorded the recovery summary on `sase-209`, sealed intent `file:explicit:f409893daf45f2ff64bd93bf` (`accept: "no-new"`, `bead_action: "close"` on `main`, `bead_action: "keep"` on `sdd:plans`), and staged `sase monitor start -p verify -f file:explicit:f409893daf45f2ff64bd93bf --timeout 60m -- just check` (`p1yns1`). Confirmed via `sase final context -f json` (`submission_required: false`, `omitted_submission_default: "prepared_completion"`).
