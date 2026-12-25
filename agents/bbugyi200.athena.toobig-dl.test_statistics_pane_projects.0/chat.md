# Chat History - ace-run (toobig-dl.test_statistics_pane_projects.0)

- **TIMESTAMP:** 2026-12-25 04:11:00 EST
- **MODEL:** agy/gemini-4-hydrogen-xhigh
- **AGENT:** toobig-dl.test_statistics_pane_projects.0

## Prompt

%id:toobig-dl.test_statistics_pane_projects.0
%clan(toobig-dl, tribe=chop, summary=[[[bold #D75FFF]◆ TOOBIG SPLIT · 1 OF 22 FILES[/bold #D75FFF]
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
#gh:gh_sase-org__sase Can you help me split the `tests/ace/tui/test_statistics_pane_projects.py` file into multiple files? Use your best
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

Split [test_statistics_pane_projects.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/tests/ace/tui/test_statistics_pane_projects.py) into three focused test modules under 500 lines while keeping the original module as a non-collected public import facade:

### Split Layout
- [test_statistics_pane_projects.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/tests/ace/tui/test_statistics_pane_projects.py) (61 lines) — sets `__test__ = False` and re-exports all 19 public `test_*` functions via `__all__` (no `_`-prefixed names exported).
- [test_statistics_pane_projects_grouping.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/tests/ace/tui/test_statistics_pane_projects_grouping.py) (203 lines) — 8 tests covering single/multi-project scope & grouping cycles, zero-run empty-state handling, `merge_project_code_stats`, compact/stacked render parity, and by-language rendering.
- [test_statistics_pane_projects_workers.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/tests/ace/tui/test_statistics_pane_projects_workers.py) (246 lines) — 6 tests covering two-phase Code worker blocking, stale-generation ignoring, Code/primary error retention, the `_load_project_code_stats` visual seam (referenced as `sp._load_project_code_stats` on the owning module rather than imported across modules), and ref-conflict deferral with the single-module `_with_ref_commit` helper kept local.
- [test_statistics_pane_projects_revalidation.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/tests/ace/tui/test_statistics_pane_projects_revalidation.py) (280 lines) — 5 tests covering `_selection_identity` across resolved bounds, bounds-moved refresh error retention, revalidation ticks without loading/codeless repaints, and explicit user range changes.

All shared test helpers from [_statistics_pane_helpers.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/tests/ace/tui/_statistics_pane_helpers.py) are imported by their public names (`open_statistics`, `patch_center`, `render_plain`, `result as build_result`, `wait_statistics_settled`), and monkeypatch targets remain intact.

### Verification
- Opened the missing linked checkout with `sase repo open sase-bob` after the initial `just _lint-symvision` run reported unresolved external pragma references in `sase-bob`.
- `just _lint-toobig` — passed (exit 0; split files are 61, 203, 246, and 280 lines).
- `just _lint-mypy` — passed (exit 0; 7208 source files and 112 extensionless tools).
- `just _lint-symvision` — passed (exit 0; `All public/private classes/functions are used properly!`).
- `.venv/bin/pytest -v` on the four `test_statistics_pane_projects*.py` files — `19 passed in 11.94s`.
- `sase tool run check` (`f3660c1f8a23cc9ee123d08d82e6aa92`) — passed (exit 0; all lint/validation stages green and `test (scoped)` succeeded across 96 selected test files).
- Submitted the SASE finalizer commit declaration via `sase final submit -`.
