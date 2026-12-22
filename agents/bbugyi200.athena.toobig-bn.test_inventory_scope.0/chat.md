# Chat History - ace-run (toobig-bn.test_inventory_scope.0)

- **TIMESTAMP:** 2026-12-22 03:15:59 EST
- **MODEL:** claude/opus
- **AGENT:** toobig-bn.test_inventory_scope.0

## Prompt

%id:toobig-bn.test_inventory_scope.0
%clan(toobig-bn, tribe=chop, summary=[[[bold #D75FFF]◆ TOOBIG SPLIT · 1 OF 62 FILES[/bold #D75FFF]
[bold #87D7FF]MISSION[/bold #87D7FF]
[dim #D7D7FF]Decompose oversized Python modules into focused, reviewable units[/dim #D7D7FF]
[dim #D7D7FF]without changing behavior.[/dim #D7D7FF]

[bold #87D7FF]TARGETS[/bold #87D7FF]
[bold #FFAF5F]◆ 965  src/sase/ace/tui/modals/statistics_pane_rendering.py cooled[/bold #FFAF5F]
[bold #FFAF5F]◆ 871  src/sase/bead/work_sase_block.py cooled[/bold #FFAF5F]
[bold #FFAF5F]◆ 865  src/sase/agents_sync/publication_planning.py cooled[/bold #FFAF5F]
[bold #FFAF5F]◆ 973  tests/test_host_completion.py cooled[/bold #FFAF5F]
[bold #FFAF5F]◆ 964  tests/test_bead/test_task_image_import.py cooled[/bold #FFAF5F]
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
#gh:gh_sase-org__sase Can you help me split the `tests/agents_sync/test_inventory_scope.py` file into multiple files? Use your best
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

Every difference is an intended rename or an import. Now I'll run the tests and the three lints.

The missing `sase-bob` checkout was the cause, and symvision passes now. Next is the full check.

Everything passes, so I'll finish with the final declaration.

I split `tests/agents_sync/test_inventory_scope.py` (939 lines) into four focused test modules and one helper module, none longer than 342 lines. All 13 original tests still run and pass, and their bodies are unchanged apart from the renamed helpers.

| File (in `tests/agents_sync/`) | Lines | Contents |
|---|---|---|
| `test_inventory_scope.py` | 47 | Facade that re-exports the 13 test names; pytest doesn't collect it, so nothing runs twice |
| `test_inventory_scope_selection.py` | 342 | Scoped inventory matches the full one, including empty and research-swarm cases |
| `test_inventory_scope_prefilter.py` | 279 | Indexed and dismissed records are filtered before loading |
| `test_inventory_scope_git_lookups.py` | 165 | Git lookups are limited and reused |
| `test_inventory_scope_publication.py` | 100 | Publishing asks only for the hoods it needs |
| `_inventory_scope_helpers.py` | 120 | Shared identity, SHAs, git probe and record builders, under public names |

- **Private names:** no `_private` name is imported from one new module into another. The session-lane log helper has a single user, so it stays private in the selection module.
- **Monkeypatching:** the tests patch the `sase.agents_sync` modules directly, so no targets needed changing.
- **Checks:** `_lint-symvision`, `_lint-mypy`, `_lint-toobig` and `sase tool run check` all pass. Symvision failed at first because the linked `sase-bob` checkout was missing; opening it fixed that with no code changes.

The commit is submitted, and the host will create it after this turn ends.
