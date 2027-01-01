- **AGENTS:**
  - [bbugyi200.athena.toobig-el.cli_work_task.0](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.toobig-el.cli_work_task.0/README.md)

%id:toobig-el.cli_work_task.0 %clan(toobig-el, tribe=chop, summary=[[[bold #D75FFF]◆
TOOBIG SPLIT · 1 OF 23 FILES[/bold #D75FFF] [bold #87D7FF]MISSION[/bold #87D7FF] [dim
#D7D7FF]Decompose oversized Python modules into focused, reviewable units[/dim #D7D7FF]
[dim #D7D7FF]without changing behavior.[/dim #D7D7FF]

[bold #87D7FF]TARGETS[/bold #87D7FF] [bold #FFAF5F]◆ 892
src/sase/bead/cli_work_task.py[/bold #FFAF5F] [#87D7FF]• 782
src/sase/ace/tui/modals/approve_options_modal.py[/#87D7FF] [#87D7FF]• 765
src/sase/sdd/_artifact_link_event_store.py cooled[/#87D7FF] [#87D7FF]• 734
src/sase/memory/agents_view.py cooled[/#87D7FF] [#87D7FF]• 720
src/sase/ace/tui/modals/project_management_rendering.py cooled[/#87D7FF] [#87D7FF]• 709
src/sase/bead/epic_launch.py cooled[/#87D7FF] [#87D7FF]• 708
src/sase/main/_reboot_terminal.py cooled[/#87D7FF] [#87D7FF]• 705
src/sase/ace/tui/memory_panel_catalog.py cooled[/#87D7FF] [#87D7FF]• 705
src/sase/sdd/_artifact_link_outbox_io.py cooled[/#87D7FF] [#87D7FF]• 819
tests/ace/tui/visual/test_ace_png_snapshots_agents.py[/#87D7FF] [dim #A8A8A8]…and 13
more[/dim #A8A8A8]

[dim #A8A8A8]2 scan roots · limits 1,000 / 850 / 700 · floor 700 · worst-first[/dim
#A8A8A8]]]) %model:@medium %auto %queue(capacity=20) #gh:gh_sase-org__sase Can you help
me split the `src/sase/bead/cli_work_task.py` file into multiple files? Use your best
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
