# Chat History - ace-run (toobig-df.test_directive_edit.0)

- **TIMESTAMP:** 2026-12-25 01:09:51 EST
- **MODEL:** muse/muse-spark-1.3-contributor
- **AGENT:** toobig-df.test_directive_edit.0

## Prompt

%id:toobig-df.test_directive_edit.0
%clan(toobig-df, tribe=chop, summary=[[[bold #D75FFF]◆ TOOBIG SPLIT · 1 OF 22 FILES[/bold #D75FFF]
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
#gh:gh_sase-org__sase Can you help me split the `tests/test_directive_edit.py` file into multiple files? Use your best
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

Split `tests/test_directive_edit.py` (708 lines) into focused modules, all under 500 lines:

- [tests/test_directive_edit.py](/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/tests/test_directive_edit.py): 129-line facade, re-exports 56 public tests, `__test__ = False`.
- [tests/test_directive_edit_identity.py](/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/tests/test_directive_edit_identity.py): 486 lines, model/id/clan/summary plus generic region tests; keeps `_TASK_SCRIPT`/`_SCRIPT_ARG` private locally.
- [tests/test_directive_edit_wait.py](/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/tests/test_directive_edit_wait.py): 299 lines, auto/wait/queue tests.
- [tests/_macro_terminology_string_pairs_b_early.py](/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/tests/_macro_terminology_string_pairs_b_early.py): added 4 allowlist rows for the new identity path.

I ran `just _lint-symvision` (needed `sase repo open sase-bob` first, then passed), `just _lint-mypy` (passed), `just _lint-toobig` (passed, old 708-line entry gone), targeted pytest (71 passed), and `sase tool run check` (succeeded).
