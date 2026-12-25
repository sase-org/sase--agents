# Chat History - ace-run (toobig-d9.test_artifact_cli_resolve.0)

- **TIMESTAMP:** 2026-12-24 21:23:46 EST
- **MODEL:** agy/gemini-4-hydrogen-xhigh
- **AGENT:** toobig-d9.test_artifact_cli_resolve.0

## Prompt

%id:toobig-d9.test_artifact_cli_resolve.0
%clan(toobig-d9, tribe=chop, summary=[[[bold #D75FFF]◆ TOOBIG SPLIT · 1 OF 22 FILES[/bold #D75FFF]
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
[#87D7FF]• 729  tests/main/test_artifact_cli_resolve.py[/#87D7FF]
[dim #A8A8A8]…and 12 more[/dim #A8A8A8]

[dim #A8A8A8]2 scan roots · limits 1,000 / 850 / 700 · floor 700 · worst-first[/dim #A8A8A8]]])
%model:@medium
%auto
%queue(capacity=5)
#gh:gh_sase-org__sase Can you help me split the `tests/main/test_artifact_cli_resolve.py` file into multiple files? Use your best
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

Split [test_artifact_cli_resolve.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/tests/main/test_artifact_cli_resolve.py) into focused modules under 500 lines each while preserving behavior, test collection, and the public import path.

### Changes

- **[test_artifact_cli_resolve.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/tests/main/test_artifact_cli_resolve.py)** (49 lines): Facade re-exporting all 18 public `test_resolve_*` functions via `__all__` (no `_`-prefixed names re-exported).
- **[_artifact_cli_resolve_helpers.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/tests/main/_artifact_cli_resolve_helpers.py)** (143 lines): Shared builders and fixtures exported under public names (`Project`, `git`, `git_runner`, `make_resolver`, `remote_and_clone`, `sidecar_store`), wrapping `sase.sdd.evidence_resolution._EvidenceResolver`.
- **[_test_artifact_cli_resolve_documents.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/tests/main/_test_artifact_cli_resolve_documents.py)** (160 lines): Document resolution, fetch deduplication, and remote branch tests, plus the single-module private helper `_clone_without_origin_head`.
- **[_test_artifact_cli_resolve_cross_project.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/tests/main/_test_artifact_cli_resolve_cross_project.py)** (217 lines): Cross-project discovery, project prefix matching, and ambiguity tests.
- **[_test_artifact_cli_resolve_commits_and_cli.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/tests/main/_test_artifact_cli_resolve_commits_and_cli.py)** (268 lines): Commit resolution, reference classification, timeout/budget error handling, bead resolution, and CLI parser/JSON dispatch tests.

### Verification

- `sase repo open sase-bob -r "Required by _lint-symvision external-repo-path check"` — opened `sase/repos/linked/sase-bob` after initial `just _lint-symvision` failed on stale `sase-bob` URI pragmas.
- `just _lint-symvision` — passed (`All public/private classes/functions are used properly!`).
- `just _lint-mypy` — passed (`Success: no issues found in 7208 source files`, `Success: no issues found in 112 source files`).
- `just _lint-toobig` — passed (0; `tests/main/test_artifact_cli_resolve.py` no longer exceeds the 700-line info threshold).
- `.venv/bin/toobig tests/main 500 450 400 --include '*artifact_cli_resolve*'` — passed (`All files are within the info limit of 400`).
- `.venv/bin/pytest tests/main/test_artifact_cli_resolve.py` — `18 passed in 4.24s`.
- `sase tool run check` (run `557dd281be5cb340d23fc0e52d279e94`) — passed (`EXIT 0`, all lint/format/validation stages and `test (scoped)` over 93 selected files succeeded).
- `sase final submit -` — accepted `commit` declaration for the modified/new files.
