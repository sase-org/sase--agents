# Chat History - ace-run (toobig-d5.test_session_member_successor_names.0)

- **TIMESTAMP:** 2026-12-24 19:23:16 EST
- **MODEL:** agy/gemini-4-hydrogen-xhigh
- **AGENT:** toobig-d5.test_session_member_successor_names.0

## Prompt

%id:toobig-d5.test_session_member_successor_names.0
%clan(toobig-d5, tribe=chop, summary=[[[bold #D75FFF]◆ TOOBIG SPLIT · 1 OF 22 FILES[/bold #D75FFF]
[bold #87D7FF]MISSION[/bold #87D7FF]
[dim #D7D7FF]Decompose oversized Python modules into focused, reviewable units[/dim #D7D7FF]
[dim #D7D7FF]without changing behavior.[/dim #D7D7FF]

[bold #87D7FF]TARGETS[/bold #87D7FF]
[#87D7FF]• 769  tests/test_bead_stop_runners.py cooled[/#87D7FF]
[#87D7FF]• 744  tests/test_plan_approve_cli.py cooled[/#87D7FF]
[#87D7FF]• 743  tests/test_agent_gate_kill_guard.py cooled[/#87D7FF]
[#87D7FF]• 742  tests/ace/tui/test_prompt_input_collection_launch.py cooled[/#87D7FF]
[#87D7FF]• 741  tests/test_reasoning_effort_metadata_persistence.py cooled[/#87D7FF]
[#87D7FF]• 738  tests/axe/test_session_member_successor_names.py[/#87D7FF]
[#87D7FF]• 736  tests/test_release_metrics.py[/#87D7FF]
[#87D7FF]• 734  tests/ace/tui/widgets/test_macro_completion.py[/#87D7FF]
[#87D7FF]• 734  tests/gate_turn/test_settlement_followup.py[/#87D7FF]
[#87D7FF]• 729  tests/main/test_artifact_cli_resolve.py[/#87D7FF]
[dim #A8A8A8]…and 12 more[/dim #A8A8A8]

[dim #A8A8A8]2 scan roots · limits 1,000 / 850 / 700 · floor 700 · worst-first[/dim #A8A8A8]]])
%model:@medium
%auto
%queue(capacity=5)
#gh:gh_sase-org__sase Can you help me split the `tests/axe/test_session_member_successor_names.py` file into multiple files? Use your best
judgment, but keep every resulting file at 500 lines of code or fewer.

Preserve behavior and the original module's public import path. A facade may re-export
public names, but never `_private` names. Never import a `_`-prefixed name across the
new modules. If more than one new module needs a helper, give it a public name inside an
already-private (`_`-prefixed) module; move a helper used by only one other module into
that module instead. Keep test monkeypatch targets working, or retarget the tests. When
a helper is used by only one production module, keep its name `_`-prefixed even if tests
use it: update those tests to exercise the behavior through the owning module or
retarget their import/monkeypatch instead of preserving a public alias for the test.

Before finishing, run `just _lint-symvision`, `just _lint-mypy`, and `just _lint-toobig`
individually. If `_lint-symvision` reports that the linked `sase-bob` checkout is
missing, open it with `sase repo open sase-bob` and rerun the lint. Fix every issue in a
file the split touched, even if an earlier `just check` stage is already red. Then run
`sase tool run check`.

## Response

Split [test_session_member_successor_names.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_13/tests/axe/test_session_member_successor_names.py) (previously 738 lines) into focused modules under `tests/axe/`, each 500 lines or fewer:

- **Uncollected facade (63 lines):** [test_session_member_successor_names.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_13/tests/axe/test_session_member_successor_names.py) sets `__test__ = False` and re-exports all 17 public `test_*` functions in `__all__` (preserving the original public import path with no `_`-prefixed re-exports).
- **Shared private helper module (123 lines):** [_session_member_successor_names_helpers.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_13/tests/axe/_session_member_successor_names_helpers.py) exports public shared helpers/constants (`PROJECT`, `ROOT_TS`, `MEMBER_TS`, `make_exec_ctx`, `make_loop_state`, `member_ctx_and_state`) and keeps single-module helpers (`_session_records`, `_patch_resolver_snapshot`) private inside it.
- **Exec name helpers and absent-parent hints (151 lines):** [test_session_member_successor_names_resolution.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_13/tests/axe/test_session_member_successor_names_resolution.py) (`test_exec_names_follow_the_loop_session`, `test_exec_turn_name_uses_the_current_role_once_the_loop_moved_on`, `test_exec_names_without_an_agent_name_are_none`, `test_absent_parent_that_is_a_member_names_its_session`, `test_absent_parent_without_a_member_record_keeps_the_plain_error`).
- **Staged pipe naming and preview numbering (116 lines):** [test_session_member_successor_names_pipe.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_13/tests/axe/test_session_member_successor_names_pipe.py) keeps `_prepare_pipe` private in-module alongside `test_member_named_pipe_attaches_to_its_session_root`, `test_previewed_name_lost_before_adoption_is_numbered`, and `test_member_unnamed_pipe_allocates_the_next_session_number`.
- **Successors, promotion, final done name, and adoption check (154 lines):** [test_session_member_successor_names_successors.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_13/tests/axe/test_session_member_successor_names_successors.py) (`test_member_staged_successor_identity_composes_on_the_session`, `test_member_inprocess_successor_promotes_with_the_session_name`, `test_promoting_a_member_with_its_session_name_is_a_no_op`, `test_member_final_done_name_composes_on_the_session`, `test_in_process_member_check_composes_on_the_session`).
- **Plan gate and follow-up rebuild (102 lines):** [test_session_member_successor_names_plan_gate.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_13/tests/axe/test_session_member_successor_names_plan_gate.py) (`test_member_planner_plan_gate_records_its_real_name`, `test_root_planner_plan_gate_keeps_the_planner_suffix`, `test_plan_gate_followup_rebuilds_the_member_planner_name`).
- **Execution loop delivery clearing and monitor staging (201 lines):** [test_session_member_successor_names_delivery.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_13/tests/axe/test_session_member_successor_names_delivery.py) (`test_inprocess_successor_of_suffixed_followup_clears_delivery_and_stages`).

### Verification

- Opened `sase-bob` with `sase repo open sase-bob` after `_lint-symvision` initially reported missing symbol references in `sase-bob`.
- `just _lint-toobig`: passed (`0`; all 7 resulting files are 63–201 lines).
- `just _lint-mypy`: passed (`0`; 7208 source files and 112 extensionless tools).
- `just _lint-symvision`: passed (`0`; `All public/private classes/functions are used properly!`).
- `.venv/bin/pytest tests/axe/test_session_member_successor_names*.py -q`: `23 passed in 4.63s` (and `.venv/bin/pytest tests/axe/ -q`: `227 passed in 58.01s`).
- `sase tool run check` (run `ff90580e9f4da0d5f10ec08a3e3fee69`): `STATE: succeeded`, `EXIT: 0`, `VERDICT: pass` across all 21 stages including `test (scoped)` (98 selected files).
- Submitted SASE final declaration (`commit` for `repo-012491b49a18`).
