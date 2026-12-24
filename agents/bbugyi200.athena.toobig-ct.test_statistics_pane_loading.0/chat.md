# Chat History - ace-run (toobig-ct.test_statistics_pane_loading.0)

- **TIMESTAMP:** 2026-12-24 06:22:22 EST
- **MODEL:** claude/opus
- **AGENT:** toobig-ct.test_statistics_pane_loading.0

## Prompt

%id:toobig-ct.test_statistics_pane_loading.0
%clan(toobig-ct, tribe=chop, summary=[[[bold #D75FFF]◆ TOOBIG SPLIT · 1 OF 31 FILES[/bold #D75FFF]
[bold #87D7FF]MISSION[/bold #87D7FF]
[dim #D7D7FF]Decompose oversized Python modules into focused, reviewable units[/dim #D7D7FF]
[dim #D7D7FF]without changing behavior.[/dim #D7D7FF]

[bold #87D7FF]TARGETS[/bold #87D7FF]
[#87D7FF]• 837  tests/test_stranded_collector.py cooled[/#87D7FF]
[#87D7FF]• 827  tests/dev_update/test_prebuild.py cooled[/#87D7FF]
[#87D7FF]• 810  tests/agents_sync/test_git_sync.py cooled[/#87D7FF]
[#87D7FF]• 803  tests/ace/tui/test_statistics_pane_loading.py[/#87D7FF]
[#87D7FF]• 802  tests/test_bead/test_cli_work_task.py[/#87D7FF]
[#87D7FF]• 778  tests/agents_sync/test_inventory_history.py[/#87D7FF]
[#87D7FF]• 778  tests/test_axe_chop_bead_task_triage_admission.py[/#87D7FF]
[#87D7FF]• 769  tests/test_exercise_release.py[/#87D7FF]
[#87D7FF]• 755  tests/ace/tui/visual/_ace_agents_png_snapshot_clan_fixtures.py[/#87D7FF]
[#87D7FF]• 744  tests/ace/tui/models/test_agent_tribe_summary.py[/#87D7FF]
[dim #A8A8A8]…and 21 more[/dim #A8A8A8]

[dim #A8A8A8]2 scan roots · limits 1,000 / 850 / 700 · floor 700 · worst-first[/dim #A8A8A8]]])
%model:@medium
%auto
%queue(capacity=5)
#gh:gh_sase-org__sase Can you help me split the `tests/ace/tui/test_statistics_pane_loading.py` file into multiple files? Use your best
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

The `sase-bob` checkout is missing, which is the case you described. I'll open it and rerun the lint.

Symvision passes now, so all three lints are clean. Next is the full check.

The full check passes. One last check: whether the new filenames affect the shard-timing drift guard. Then I'll submit the declaration.

I split `tests/ace/tui/test_statistics_pane_loading.py` (803 lines) into three files, each well under 500 lines. All 15 tests still pass, and I confirmed each test's code is the same as before.

| File | Lines | Covers |
|---|---|---|
| `test_statistics_pane_loading.py` | 334 | tab activation, refresh and auto-refresh soak, loader queries, revalidation |
| `test_statistics_pane_loading_races.py` | 363 | loads still in flight when the view, range or tab changes |
| `test_statistics_pane_loading_stale_results.py` | 136 | discarding stale results, and paint checks for mismatched ranges |

- **Helpers:** the only local helper, `_stub_paint_surfaces`, was used by just two paint tests, so it moved with them and keeps its private name. No new module imports from another, so no facade was needed.
- **Monkeypatch targets:** these are unchanged.
- **Lints:** `_lint-mypy` and `_lint-toobig` passed the first time. `_lint-symvision` failed at first because the `sase-bob` checkout was missing; it passed once I opened that repo.
- **Full check:** `sase tool run check` passed.

`tests/shard_timings.json` still has only the old combined 17.2s entry for the original file. I didn't edit it, and the shard-timing tests pass as is.

The commit is declared and will be made automatically now that this turn is ending.
