# Chat History - ace-run (toobig-dd.mobile_notifications_bridge_actions.0)

- **TIMESTAMP:** 2026-12-24 23:55:29 EST
- **MODEL:** agy/gemini-4-hydrogen-xhigh
- **AGENT:** toobig-dd.mobile_notifications_bridge_actions.0

## Prompt

%id:toobig-dd.mobile_notifications_bridge_actions.0
%clan(toobig-dd, tribe=chop, summary=[[[bold #D75FFF]◆ TOOBIG SPLIT · 1 OF 22 FILES[/bold #D75FFF]
[bold #87D7FF]MISSION[/bold #87D7FF]
[dim #D7D7FF]Decompose oversized Python modules into focused, reviewable units[/dim #D7D7FF]
[dim #D7D7FF]without changing behavior.[/dim #D7D7FF]

[bold #87D7FF]TARGETS[/bold #87D7FF]
[#87D7FF]• 769  tests/test_bead_stop_runners.py cooled[/#87D7FF]
[#87D7FF]• 744  tests/test_plan_approve_cli.py cooled[/#87D7FF]
[#87D7FF]• 743  tests/test_agent_gate_kill_guard.py cooled[/#87D7FF]
[#87D7FF]• 742  tests/ace/tui/test_prompt_input_collection_launch.py cooled[/#87D7FF]
[#87D7FF]• 741  tests/test_reasoning_effort_metadata_persistence.py cooled[/#87D7FF]
[#87D7FF]• 738  tests/axe/test_session_member_successor_names.py cooled[/#87D7FF]
[#87D7FF]• 736  tests/test_release_metrics.py cooled[/#87D7FF]
[#87D7FF]• 734  tests/ace/tui/widgets/test_macro_completion.py cooled[/#87D7FF]
[#87D7FF]• 734  tests/gate_turn/test_settlement_followup.py cooled[/#87D7FF]
[#87D7FF]• 729  tests/main/test_artifact_cli_resolve.py cooled[/#87D7FF]
[dim #A8A8A8]…and 12 more[/dim #A8A8A8]

[dim #A8A8A8]2 scan roots · limits 1,000 / 850 / 700 · floor 700 · worst-first[/dim #A8A8A8]]])
%model:@medium
%auto
%queue(capacity=5)
#gh:gh_sase-org__sase Can you help me split the `tests/mobile_notifications_bridge_actions.py` file into multiple files? Use your best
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

Split [mobile_notifications_bridge_actions.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/tests/mobile_notifications_bridge_actions.py) (previously 717 lines) into a facade plus three cohesive modules, each under 500 lines:

- [mobile_notifications_bridge_actions.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/tests/mobile_notifications_bridge_actions.py) (41 lines) — facade preserving the `tests.mobile_notifications_bridge_actions` public import path and re-exporting all 12 public `test_*` functions via `__all__` (without re-exporting `_`-prefixed helpers).
- [_mobile_notifications_bridge_actions_questions.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/tests/_mobile_notifications_bridge_actions_questions.py) (227 lines) — `execute_mobile_question_action` tests (`test_execute_mobile_question_action_uses_neutral_gate_executor`, `test_execute_mobile_question_action_rejects_stale_identity_before_answer`, `test_execute_mobile_question_action_uses_notification_and_question_file_hash`, and `test_execute_mobile_question_action_rejects_changed_legacy_question_file`).
- [_mobile_notifications_bridge_actions_guards.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/tests/_mobile_notifications_bridge_actions_guards.py) (244 lines) — gate identity, `requires_tty`, and `action_state` refusal tests (`test_execute_mobile_gate_action_rejects_mismatched_gate_id_before_execution`, `test_execute_mobile_gate_action_rejects_rehashed_stale_version_before_execution`, `test_execute_mobile_gate_action_refuses_requires_tty_option`, and `test_execute_mobile_gate_action_rejects_handled_or_stale_notification`) alongside the private `_echo_command` helper used only in this module.
- [_mobile_notifications_bridge_actions_gates.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/tests/_mobile_notifications_bridge_actions_gates.py) (276 lines) — gate execution, note delivery, `task_triage`, and `bead_snooze` tests (`test_execute_mobile_gate_action_uses_selected_options_unchanged`, `test_execute_mobile_gate_action_delivers_the_note_to_declaring_options`, `test_execute_mobile_task_triage_reports_registered_action_kind`, and `test_execute_mobile_bead_snooze_returns_the_woken_task_to_triage`).

Each split module imports `notification_snapshot` (public) from the already-private [tests/_mobile_notifications_bridge_fixtures.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/tests/_mobile_notifications_bridge_fixtures.py) module, and [test_mobile_notifications_bridge.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/tests/test_mobile_notifications_bridge.py) continues to work unchanged with its existing imports from `tests.mobile_notifications_bridge_actions`.

### Verification

- `sase repo open sase-bob`: opened the missing linked checkout at `sase/repos/linked/sase-bob` after an initial `just _lint-symvision` run failed on `sase-bob.git` pragma references.
- `just _lint-symvision`: passed (`All public/private classes/functions are used properly!`).
- `just _lint-mypy`: passed (`Success: no issues found in 7208 source files`, `Success: no issues found in 112 source files`).
- `just _lint-toobig`: passed (`src` all within 700; none of the split files exceed the 700-line info threshold in `tests`).
- `.venv/bin/pytest tests/test_mobile_notifications_bridge.py tests/mobile_notifications_bridge_actions.py tests/_mobile_notifications_bridge_actions_*.py -v`: 47 passed.
- `sase tool run check` (run `ec675c4cab7c8c2cdde865f290b2cd8c`): exited 0 (`pass`, all lint/validation stages and scoped tests succeeded).
- `sase final submit`: accepted the `commit` declaration for `main`.
