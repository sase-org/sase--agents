# Chat History - ace-run (toobig-bt.test_plan_display.0)

- **TIMESTAMP:** 2026-12-22 05:59:46 EST
- **MODEL:** claude/opus
- **AGENT:** toobig-bt.test_plan_display.0

## Prompt

%id:toobig-bt.test_plan_display.0
%clan(toobig-bt, tribe=chop, summary=[[[bold #D75FFF]◆ TOOBIG SPLIT · 1 OF 62 FILES[/bold #D75FFF]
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
#gh:gh_sase-org__sase Can you help me split the `tests/test_plan_display.py` file into multiple files? Use your best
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

The recent sibling splits leave an uncollected facade behind, so I'll check exactly how they did it.

The split worked. The formatter didn't run, because zsh doesn't glob inside expanded variables. I'll rerun it with literal globs, including import sorting.

`diff` is shell-wrapped here and errored out, so its "same-tests" result means nothing. I'll redo that comparison with `cmp` and run the three lints.

Mypy and toobig pass. Symvision fails only on `sase-bob` pragmas in `src/`, which looks like a missing or stale linked checkout. I'll open it the way you described.

With `sase-bob` open, all three lints pass. Next is the full check.

The full check passes. Last step is the final declaration.

I split `tests/test_plan_display.py` (892 lines) into six test modules and one small helper module. The largest is 181 lines. All 34 original tests are still collected and pass, and their code is unchanged apart from two renamed helpers.

| File | Lines | Covers |
|---|---|---|
| `test_plan_display_rendering.py` | 160 | loading, path wrapping, logical text |
| `test_plan_display_provenance.py` | 161 | provenance rows from the header block |
| `test_plan_display_bead_page.py` | 160 | bead page row and URL rendering |
| `test_plan_display_counts.py` | 181 | phase and wave counts |
| `test_plan_display_size.py` | 161 | size and model rows |
| `test_plan_display_legend.py` | 120 | legend research rows and phase glyphs |
| `_plan_display_helpers.py` | 21 | shared header-block builders |
| `test_plan_display.py` | 93 | facade that re-exports the public test names |

- **Facade:** the original import path still works. The file sets `__test__ = False`, as your other recent test splits do, so pytest doesn't run the tests twice.
- **Helpers:** the provenance and bead-page modules both need `PROVENANCE_HEADER` and `plan_with_header`, so those are now public names in the private helper module. Helpers with only one user stayed `_`-prefixed next to their tests.
- **Monkeypatching:** the original file had no monkeypatch targets, so nothing needed retargeting.

`_lint-mypy` and `_lint-toobig` passed on the first run. `_lint-symvision` first failed because the `sase-bob` checkout was missing, then passed once I opened it. `sase tool run check` succeeded.

The commit is declared, and the host will create it now that this turn is ending.
