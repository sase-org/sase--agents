# Chat History - ace-run (toobig-dh.test_repo_clone_admission.0)

- **TIMESTAMP:** 2026-12-25 02:07:57 EST
- **MODEL:** agy/gemini-4-hydrogen-xhigh
- **AGENT:** toobig-dh.test_repo_clone_admission.0

## Prompt

%id:toobig-dh.test_repo_clone_admission.0
%clan(toobig-dh, tribe=chop, summary=[[[bold #D75FFF]◆ TOOBIG SPLIT · 1 OF 22 FILES[/bold #D75FFF]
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
#gh:gh_sase-org__sase Can you help me split the `tests/main/test_repo_clone_admission.py` file into multiple files? Use your best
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

Split [test_repo_clone_admission.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/tests/main/test_repo_clone_admission.py) into focused modules of at most 240 lines each while preserving pytest collection and the original public import path.

### Summary of Changes

- **[test_repo_clone_admission.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/tests/main/test_repo_clone_admission.py)** (47 lines): Facade module re-exporting `host` (aliased from `host_fixture`) and all 16 `test_*` functions via `__all__`, with no `_`-prefixed exports.
- **[_repo_clone_admission_helpers.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/tests/main/_repo_clone_admission_helpers.py)** (85 lines): Shared private helper module exposing public names `stats`, `host_fixture` (`@pytest.fixture(name="host")`), `invoke`, and `refusal` so no `_`-prefixed names are imported across modules.
- **[_test_repo_clone_admission_external.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/tests/main/_test_repo_clone_admission_external.py)** (219 lines): External repository admission, floor config errors, provider wait rechecks, dirty reuse, and contained-root validation (5 test functions).
- **[_test_repo_clone_admission_linked.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/tests/main/_test_repo_clone_admission_linked.py)** (225 lines): Configured linked repository GitHub redirects, host-preparation rechecks, private clone staging, on-demand `gc.auto`/`maintenance.auto` disabling, and origin floor checks (5 test functions).
- **[_test_repo_clone_admission_sidecars.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/tests/main/_test_repo_clone_admission_sidecars.py)** (240 lines): Sidecar/`research` admission checks, remote cutover preservation, dirty reuse, reference fallback rechecks, legacy `--ensure` refusal, and redirected inventory path refusal (6 test functions).

### Verification

- `just _lint-toobig`: passed (exit 0; `src/` clean and only 5 unrelated files in `tests/` exceed 700 lines).
- `just _lint-mypy`: passed (`Success: no issues found in 7208 source files`, `Success: no issues found in 112 source files`).
- `just _lint-symvision`: after opening the missing `sase-bob` checkout with `sase repo open sase-bob`, passed (exit 0: `All public/private classes/functions are used properly!`).
- `.venv/bin/pytest -n 4 tests/main/test_repo_clone_admission.py`: `32 passed in 7.34s` (and `.venv/bin/pytest -n 4` on the three `_test_repo_clone_admission_*.py` modules: `32 passed in 7.55s`).
- `sase tool run check` (run `33e5bace8753a08bd0e0a17d427cc80b`): exited 0 (`VERDICT pass`), passing all formatting, lint, validation, and `test (scoped)` (93 of 6479 test files) stages.
- `sase final submit -`: accepted final declaration for `commit`.
