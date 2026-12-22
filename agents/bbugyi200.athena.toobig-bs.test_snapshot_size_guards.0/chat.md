# Chat History - ace-run (toobig-bs.test_snapshot_size_guards.0)

- **TIMESTAMP:** 2026-12-22 05:33:34 EST
- **MODEL:** claude/opus
- **AGENT:** toobig-bs.test_snapshot_size_guards.0

## Prompt

%id:toobig-bs.test_snapshot_size_guards.0
%clan(toobig-bs, tribe=chop, summary=[[[bold #D75FFF]◆ TOOBIG SPLIT · 1 OF 62 FILES[/bold #D75FFF]
[bold #87D7FF]MISSION[/bold #87D7FF]
[dim #D7D7FF]Decompose oversized Python modules into focused, reviewable units[/dim #D7D7FF]
[dim #D7D7FF]without changing behavior.[/dim #D7D7FF]

[bold #87D7FF]TARGETS[/bold #87D7FF]
[bold #FFAF5F]◆ 965  src/sase/ace/tui/modals/statistics_pane_rendering.py cooled[/bold #FFAF5F]
[bold #FFAF5F]◆ 871  src/sase/bead/work_sase_block.py cooled[/bold #FFAF5F]
[bold #FFAF5F]◆ 865  src/sase/agents_sync/publication_planning.py cooled[/bold #FFAF5F]
[bold #FFAF5F]◆ 973  tests/test_host_completion.py cooled[/bold #FFAF5F]
[bold #FFAF5F]◆ 964  tests/test_bead/test_task_image_import.py cooled[/bold #FFAF5F]
[bold #FFAF5F]◆ 939  tests/agents_sync/test_inventory_scope.py cooled[/bold #FFAF5F]
[bold #FFAF5F]◆ 933  tests/test_commit_expectation_acceptance.py cooled[/bold #FFAF5F]
[bold #FFAF5F]◆ 928  tests/ace/tui/test_statistics_view_number_select.py cooled[/bold #FFAF5F]
[bold #FFAF5F]◆ 923  tests/test_legend_e2e_integration.py cooled[/bold #FFAF5F]
[bold #FFAF5F]◆ 901  tests/test_monitor_wait_dependency_live_receipt.py cooled[/bold #FFAF5F]
[dim #A8A8A8]…and 52 more[/dim #A8A8A8]

[dim #A8A8A8]2 scan roots · limits 1,000 / 850 / 700 · floor 700 · worst-first[/dim #A8A8A8]]])
%model:@medium
%auto
%queue(capacity=5)
#gh:gh_sase-org__sase Can you help me split the `tests/agents_sync/test_snapshot_size_guards.py` file into multiple files? Use your best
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

The split is done and all 10 tests pass, as do mypy and toobig. Symvision is failing because the linked `sase-bob` checkout is missing, so I'm opening it now and rerunning that lint.

The open command needs a reason flag, so I'm retrying with one.

Symvision passes now, so all three lints are clean. Next is the full `check` run.

I split `tests/agents_sync/test_snapshot_size_guards.py` (900 lines) into four test modules and one shared helper module. The largest resulting file is 281 lines. All 10 tests still pass, and the function bodies are unchanged apart from two renamed helpers.

| File in `tests/agents_sync/` | Lines | Contents |
|---|---|---|
| `test_snapshot_size_guards.py` | 44 | Facade that keeps the original import path and re-exports only public names; pytest does not collect it |
| `_snapshot_size_guard_helpers.py` | 38 | `OWNER`, `PROJECT`, `write_manifest`, `pad_json_bytes` |
| `test_snapshot_size_guards_migration.py` | 206 | Migration of oversized legacy snapshots |
| `test_snapshot_size_guards_read_cap.py` | 261 | 16 MiB read cap and timeout propagation |
| `test_snapshot_size_guards_cache.py` | 211 | Read cap on warm caches and stale-cache checks |
| `test_snapshot_size_guards_write_guard.py` | 281 | 4 MiB write guard in the planners and repairs |

- **Helpers:** `_write_manifest` and `_pad_json_bytes` are used by more than one new module, so they now have public names in the private helper module. Every other helper kept its `_` prefix and moved next to the only tests that use it.
- **Existing private imports:** the new modules still import `_target`, `_run` and similar from `publication_fixtures.py`, as the original did. I left that file alone because it isn't part of the split.
- **Checks:** `_lint-symvision`, `_lint-mypy` and `_lint-toobig` all pass, and so does `sase tool run check`. Symvision failed at first because the `sase-bob` checkout was missing, and passed once I opened it.

The commit is declared, and the host will create it now that this turn is ending.
