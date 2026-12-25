# Chat History - ace-run (toobig-db.test_prompt_save_snippet_pane.0)

- **TIMESTAMP:** 2026-12-24 22:28:51 EST
- **MODEL:** muse/muse-spark-1.3-contributor
- **AGENT:** toobig-db.test_prompt_save_snippet_pane.0

## Prompt

%id:toobig-db.test_prompt_save_snippet_pane.0
%clan(toobig-db, tribe=chop, summary=[[[bold #D75FFF]◆ TOOBIG SPLIT · 1 OF 22 FILES[/bold #D75FFF]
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
#gh:gh_sase-org__sase Can you help me split the `tests/ace/tui/actions/test_prompt_save_snippet_pane.py` file into multiple files? Use your best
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

Split the 718-line `test_prompt_save_snippet_pane.py` into focused modules, all under 500 lines:

- [tests/ace/tui/actions/test_prompt_save_snippet_pane_saves.py](/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/tests/ace/tui/actions/test_prompt_save_snippet_pane_saves.py) (323 lines): new-snippet loop, confirmation save, failed write, no-change, on-disk reload, with local `_SnippetFlowApp`, `_empty_snippet_catalog`, and `_wait_snippet_tasks`.
- [tests/ace/tui/actions/test_prompt_save_snippet_pane_conflicts.py](/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/tests/ace/tui/actions/test_prompt_save_snippet_pane_conflicts.py) (394 lines): dirty cancel, launch with dirty pane, conflict retain, apply-failed retry, warning recompute, nested conflict reload, with local `_SubmitCaptureApp`.
- [tests/ace/tui/actions/_prompt_save_snippet_pane_helpers.py](/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/tests/ace/tui/actions/_prompt_save_snippet_pane_helpers.py) (66 lines): public `write_snippet_config`, `pane_target`, and `open_snippet_pane` shared by both splits.
- [tests/ace/tui/actions/test_prompt_save_snippet_pane.py](/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/tests/ace/tui/actions/test_prompt_save_snippet_pane.py) (39 lines): facade re-exporting all 11 public tests with `__test__ = False`.
- [tests/ace/tui/actions/_prompt_save_macro_helpers.py](/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/tests/ace/tui/actions/_prompt_save_macro_helpers.py): added public `SaveFlowApp` and `wait_save_tasks` aliases so splits never import `_`-prefixed names.

Production `_refresh_snippet_save_warning` and `write_snippet_sync` imports were left `_`-prefixed inside test functions.

Verification I observed:
- `just _lint-symvision` passed after opening `sase-bob` (`All public/private classes/functions are used properly!`).
- `just _lint-mypy` passed (`Success: no issues found in 7208 source files`).
- `just _lint-toobig` passed.
- Split pytest: `11 passed in 8.12s`.
- `sase tool run check` succeeded (`succeeded exit=0`), including scoped tests.
