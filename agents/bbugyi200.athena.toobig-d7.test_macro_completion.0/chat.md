# Chat History - ace-run (toobig-d7.test_macro_completion.0)

- **TIMESTAMP:** 2026-12-24 20:26:10 EST
- **MODEL:** muse/muse-spark-1.3-contributor
- **AGENT:** toobig-d7.test_macro_completion.0

## Prompt

%id:toobig-d7.test_macro_completion.0
%clan(toobig-d7, tribe=chop, summary=[[[bold #D75FFF]◆ TOOBIG SPLIT · 1 OF 22 FILES[/bold #D75FFF]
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
[#87D7FF]• 734  tests/ace/tui/widgets/test_macro_completion.py[/#87D7FF]
[#87D7FF]• 734  tests/gate_turn/test_settlement_followup.py[/#87D7FF]
[#87D7FF]• 729  tests/main/test_artifact_cli_resolve.py[/#87D7FF]
[dim #A8A8A8]…and 12 more[/dim #A8A8A8]

[dim #A8A8A8]2 scan roots · limits 1,000 / 850 / 700 · floor 700 · worst-first[/dim #A8A8A8]]])
%model:@medium
%auto
%queue(capacity=5)
#gh:gh_sase-org__sase Can you help me split the `tests/ace/tui/widgets/test_macro_completion.py` file into multiple files? Use your best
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

Split done and all gates pass.

What changed:
- [test_macro_completion.py](/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_13/tests/ace/tui/widgets/test_macro_completion.py) (81 lines) is now a facade re-exporting the 34 public `test_*` names with `__all__`, so the original import path keeps working. It imports no `_`-private names.
- New [helpers module](/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_13/tests/ace/tui/widgets/_test_macro_completion_helpers.py) (57 lines) holds the shared fixtures as public names (`macro_entry`, `input_hint`, `seed_entries`); each test module imports only those public names.
- New [candidates module](/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_13/tests/ace/tui/widgets/_test_macro_completion_candidates.py) (269 lines): token extraction and candidate/skill filtering unit tests.
- New [panels module](/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_13/tests/ace/tui/widgets/_test_macro_completion_panels.py) (120 lines): completion-panel rendering tests.
- New [acceptance module](/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_13/tests/ace/tui/widgets/_test_macro_completion_acceptance.py) (330 lines): single-candidate insertion, ctrl-t/enter, and snippet tests. Every file is under 500 lines.

Verification I actually ran:
- `pytest tests/ace/tui/widgets/test_macro_completion.py`: 34 passed.
- `just _lint-symvision`: first failed because the linked `sase-bob` checkout was missing; I opened it with `sase repo open sase-bob` and reran to pass ("All public/private classes/functions are used properly!").
- `just _lint-mypy`: no issues in 7208 source files.
- `just _lint-toobig`: pass; split files are all under the limit.
- `sase tool run check` (run `c1bc80ec87384a8ace2edcb99a151adb`): STATE succeeded, EXIT 0, TRIAGE VERDICT pass.

Declaration submitted: commit for the test-file split.
