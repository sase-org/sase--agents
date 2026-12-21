- **AGENTS:**
  - [bbugyi200.athena.toobig-bh.prompt_bar_save_macro_snippets.0](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.toobig-bh.prompt_bar_save_macro_snippets.0/README.md)

%id:toobig-bh.prompt_bar_save_macro_snippets.0 %clan(toobig-bh, tribe=chop,
summary=[[[bold #D75FFF]◆ TOOBIG SPLIT · 61 FILES[/bold #D75FFF] [bold
#87D7FF]MISSION[/bold #87D7FF] [dim #D7D7FF]Decompose oversized Python modules into
focused, reviewable units[/dim #D7D7FF] [dim #D7D7FF]without changing behavior.[/dim
#D7D7FF]

[bold #87D7FF]TARGETS[/bold #87D7FF] [bold #FFAF5F]◆ 965
src/sase/ace/tui/modals/statistics_pane_rendering.py[/bold #FFAF5F] [bold #FFAF5F]◆ 964
tests/test_bead/test_task_image_import.py[/bold #FFAF5F] [bold #FFAF5F]◆ 939
tests/agents_sync/test_inventory_scope.py[/bold #FFAF5F] [bold #FFAF5F]◆ 933
tests/test_commit_expectation_acceptance.py[/bold #FFAF5F] [bold #FFAF5F]◆ 929
…/ace/tui/actions/agent_workflow/_prompt_bar_save_macro_snippets.py[/bold #FFAF5F] [bold
#FFAF5F]◆ 928 tests/ace/tui/test_statistics_view_number_select.py[/bold #FFAF5F] [bold
#FFAF5F]◆ 923 tests/test_legend_e2e_integration.py[/bold #FFAF5F] [bold #FFAF5F]◆ 918
src/sase/core/snipstop_facade.py[/bold #FFAF5F] [bold #FFAF5F]◆ 901
tests/test_monitor_wait_dependency_live_receipt.py[/bold #FFAF5F] [bold #FFAF5F]◆ 900
tests/agents_sync/test_snapshot_size_guards.py[/bold #FFAF5F] [dim #A8A8A8]…and 51
more[/dim #A8A8A8]

[dim #A8A8A8]2 scan roots · limits 1,000 / 850 / 700 lines · sequential queue[/dim
#A8A8A8]]]) %model:@medium %auto %queue(capacity=5) #gh:gh_sase-org__sase Can you help
me split the
`src/sase/ace/tui/actions/agent_workflow/_prompt_bar_save_macro_snippets.py` file into
multiple files? Use your best judgment, but keep every resulting file at 500 lines of
code or fewer.

Preserve behavior and the original module's public import path. A facade may re-export
public names, but never `_private` names. Never import a `_`-prefixed name across the
new modules. If more than one new module needs a helper, give it a public name inside an
already-private (`_`-prefixed) module; move a helper used by only one other module into
that module instead. Keep test monkeypatch targets working, or retarget the tests.

Before finishing, run `just _lint-symvision`, `just _lint-mypy`, and `just _lint-toobig`
individually. Fix every issue in a file the split touched, even if an earlier
`just check` stage is already red. Then run `sase tool run check`.
