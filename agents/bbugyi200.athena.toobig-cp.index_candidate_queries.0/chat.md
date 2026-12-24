# Chat History - ace-run (toobig-cp.index_candidate_queries.0)

- **TIMESTAMP:** 2026-12-23 21:28:56 EST
- **MODEL:** claude/opus
- **AGENT:** toobig-cp.index_candidate_queries.0

## Prompt

%id:toobig-cp.index_candidate_queries.0
%clan(toobig-cp, tribe=chop, summary=[[[bold #D75FFF]◆ TOOBIG SPLIT · 1 OF 34 FILES[/bold #D75FFF]
[bold #87D7FF]MISSION[/bold #87D7FF]
[dim #D7D7FF]Decompose oversized Python modules into focused, reviewable units[/dim #D7D7FF]
[dim #D7D7FF]without changing behavior.[/dim #D7D7FF]

[bold #87D7FF]TARGETS[/bold #87D7FF]
[#87D7FF]• 719  src/sase/core/wait_dependency_resolution/_index_candidate_queries.py[/#87D7FF]
[#87D7FF]• 843  …/ace/tui/test_event_handlers_auto_refresh_debounce_tokens.py cooled[/#87D7FF]
[#87D7FF]• 841  tests/test_host_completion_gates.py[/#87D7FF]
[#87D7FF]• 837  tests/test_stranded_collector.py[/#87D7FF]
[#87D7FF]• 827  tests/dev_update/test_prebuild.py[/#87D7FF]
[#87D7FF]• 810  tests/agents_sync/test_git_sync.py[/#87D7FF]
[#87D7FF]• 803  tests/ace/tui/test_statistics_pane_loading.py[/#87D7FF]
[#87D7FF]• 802  tests/test_bead/test_cli_work_task.py[/#87D7FF]
[#87D7FF]• 778  tests/agents_sync/test_inventory_history.py[/#87D7FF]
[#87D7FF]• 778  tests/test_axe_chop_bead_task_triage_admission.py[/#87D7FF]
[dim #A8A8A8]…and 24 more[/dim #A8A8A8]

[dim #A8A8A8]2 scan roots · limits 1,000 / 850 / 700 · floor 700 · worst-first[/dim #A8A8A8]]])
%model:@medium
%auto
%queue(capacity=5)
#gh:gh_sase-org__sase Can you help me split the `src/sase/core/wait_dependency_resolution/_index_candidate_queries.py` file into multiple files? Use your best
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

I split `_index_candidate_queries.py` (719 lines) into four files, the largest 281 lines, with no behavior change. `sase tool run check` passes, and so do `_lint-symvision`, `_lint-mypy` and `_lint-toobig` when run individually.

| File in `src/sase/core/wait_dependency_resolution/` | Lines | What it holds |
|---|---|---|
| `_index_candidate_queries.py` | 241 | clan, session and workflow candidates, `is_resolved`, `hood_status` |
| `_index_blocker_queries.py` | 281 | members that block a wait or may still run, by name, hood or session root |
| `_index_tribe_queries.py` | 144 | stored tribe names and tribe candidates |
| `_index_hijack_queries.py` | 92 | following or parking waits on hijacked agents |

- **Import path:** `WaitDependencyCandidateQueries` is still defined in the original module and now inherits from the three new classes, so nothing that imports it had to change.
- **One rename:** two modules need `_member_is_pending`, so it is now `member_is_pending` in `_index_blocker_queries.py`. The other helpers are each used by one module, so they moved there and kept their `_` prefix.
- **Behavior:** apart from that rename, all 23 functions and methods match the originals. The 652 tests in files that reference this package also pass.
- **Tests:** none imported or patched the old module directly, so no test files changed.

`_lint-symvision` failed at first because the `sase-bob` checkout was missing; it passed once I opened it as you described.

The commit is declared, and the host will create it now that this turn is ending.
