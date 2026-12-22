# Chat History - ace-run (toobig-bk.publication_planning.0)

- **TIMESTAMP:** 2026-12-22 01:22:15 EST
- **MODEL:** claude/opus
- **AGENT:** toobig-bk.publication_planning.0

## Prompt

%id:toobig-bk.publication_planning.0
%clan(toobig-bk, tribe=chop, summary=[[[bold #D75FFF]◆ TOOBIG SPLIT · 1 OF 62 FILES[/bold #D75FFF]
[bold #87D7FF]MISSION[/bold #87D7FF]
[dim #D7D7FF]Decompose oversized Python modules into focused, reviewable units[/dim #D7D7FF]
[dim #D7D7FF]without changing behavior.[/dim #D7D7FF]

[bold #87D7FF]TARGETS[/bold #87D7FF]
[bold #FFAF5F]◆ 965  src/sase/ace/tui/modals/statistics_pane_rendering.py cooled[/bold #FFAF5F]
[bold #FFAF5F]◆ 871  src/sase/bead/work_sase_block.py cooled[/bold #FFAF5F]
[bold #FFAF5F]◆ 865  src/sase/agents_sync/publication_planning.py[/bold #FFAF5F]
[bold #FFAF5F]◆ 973  tests/test_host_completion.py[/bold #FFAF5F]
[bold #FFAF5F]◆ 964  tests/test_bead/test_task_image_import.py[/bold #FFAF5F]
[bold #FFAF5F]◆ 939  tests/agents_sync/test_inventory_scope.py[/bold #FFAF5F]
[bold #FFAF5F]◆ 933  tests/test_commit_expectation_acceptance.py[/bold #FFAF5F]
[bold #FFAF5F]◆ 928  tests/ace/tui/test_statistics_view_number_select.py[/bold #FFAF5F]
[bold #FFAF5F]◆ 923  tests/test_legend_e2e_integration.py[/bold #FFAF5F]
[bold #FFAF5F]◆ 901  tests/test_monitor_wait_dependency_live_receipt.py[/bold #FFAF5F]
[dim #A8A8A8]…and 52 more[/dim #A8A8A8]

[dim #A8A8A8]2 scan roots · limits 1,000 / 850 / 700 · floor 700 · worst-first[/dim #A8A8A8]]])
%model:@medium
%auto
%queue(capacity=5)
#gh:gh_sase-org__sase Can you help me split the `src/sase/agents_sync/publication_planning.py` file into multiple files? Use your best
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

Every file is under 500 lines. Next I'll point the tests that reached into module internals at the modules that now own them.

The check passed on every stage, including the full test suite. I'll remove my scratch files, confirm the final tree, and load the turn-closing skill.

I split `publication_planning.py` (865 lines) into four private modules behind a small facade, and the largest file is now 466 lines. All three lints and `sase tool run check` pass; the check ran the full test suite.

| File (in `src/sase/agents_sync/`) | Lines | Contents |
|---|---|---|
| `publication_planning.py` | 19 | Facade that re-exports the five public names other code imports |
| `_publication_planning_cache.py` | 82 | The cache shared across plans in one transaction, with its enable, invalidate and accessor functions |
| `_publication_planning_support.py` | 188 | Manifest guards, error wrapping and change counting used by both planners |
| `_publication_planning_full.py` | 212 | `plan_hoods` |
| `_publication_planning_targeted.py` | 466 | `plan_targeted_hoods` and the three helpers only it uses, still `_`-prefixed |

- **Behavior:** I compared all 22 definitions with the originals, and they are identical apart from dropping the leading `_` on names now shared between modules. No module imports a `_`-prefixed name from another.
- **Cache accessors:** `targeted_cache_for`, `targeted_roster_cache_for` and `CachedSnapshot` are public even though only the targeted planner uses them. Moving the cache into that module would have pushed it past 500 lines, and keeping them private would have meant a `_private` import.
- **Tests:** three test files used the old module's internals, so I pointed them at the modules that now own those names. Their assertions are unchanged.
- **Symvision:** it first failed because the `sase-bob` checkout was missing, and passed once I opened it as you described.

The host will commit the change now that this turn is ending.
