- **AGENTS:**
  - [bbugyi200.athena.toobig-br.test_monitor_wait_dependency_live_receipt.0](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.toobig-br.test_monitor_wait_dependency_live_receipt.0/README.md)

%id:toobig-br.test_monitor_wait_dependency_live_receipt.0 %clan(toobig-br, tribe=chop,
summary=[[[bold #D75FFF]◆ TOOBIG SPLIT · 1 OF 62 FILES[/bold #D75FFF] [bold
#87D7FF]MISSION[/bold #87D7FF] [dim #D7D7FF]Decompose oversized Python modules into
focused, reviewable units[/dim #D7D7FF] [dim #D7D7FF]without changing behavior.[/dim
#D7D7FF]

[bold #87D7FF]TARGETS[/bold #87D7FF] [bold #FFAF5F]◆ 965
src/sase/ace/tui/modals/statistics_pane_rendering.py cooled[/bold #FFAF5F] [bold
#FFAF5F]◆ 871 src/sase/bead/work_sase_block.py cooled[/bold #FFAF5F] [bold #FFAF5F]◆ 865
src/sase/agents_sync/publication_planning.py cooled[/bold #FFAF5F] [bold #FFAF5F]◆ 973
tests/test_host_completion.py cooled[/bold #FFAF5F] [bold #FFAF5F]◆ 964
tests/test_bead/test_task_image_import.py cooled[/bold #FFAF5F] [bold #FFAF5F]◆ 939
tests/agents_sync/test_inventory_scope.py cooled[/bold #FFAF5F] [bold #FFAF5F]◆ 933
tests/test_commit_expectation_acceptance.py cooled[/bold #FFAF5F] [bold #FFAF5F]◆ 928
tests/ace/tui/test_statistics_view_number_select.py cooled[/bold #FFAF5F] [bold
#FFAF5F]◆ 923 tests/test_legend_e2e_integration.py cooled[/bold #FFAF5F] [bold #FFAF5F]◆
901 tests/test_monitor_wait_dependency_live_receipt.py[/bold #FFAF5F] [dim #A8A8A8]…and
52 more[/dim #A8A8A8]

[dim #A8A8A8]2 scan roots · limits 1,000 / 850 / 700 · floor 700 · worst-first[/dim
#A8A8A8]]]) %model:@medium %auto %queue(capacity=5) #gh:gh_sase-org__sase Can you help
me split the `tests/test_monitor_wait_dependency_live_receipt.py` file into multiple
files? Use your best judgment, but keep every resulting file at 500 lines of code or
fewer.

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
