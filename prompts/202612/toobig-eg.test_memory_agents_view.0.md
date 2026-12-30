- **AGENTS:**
  - [bbugyi200.athena.toobig-eg.test_memory_agents_view.0](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.toobig-eg.test_memory_agents_view.0/README.md)

%id:toobig-eg.test_memory_agents_view.0 %clan(toobig-eg, tribe=chop, summary=[[[bold
#D75FFF]◆ TOOBIG SPLIT · 1 OF 18 FILES[/bold #D75FFF] [bold #87D7FF]MISSION[/bold
#87D7FF] [dim #D7D7FF]Decompose oversized Python modules into focused, reviewable
units[/dim #D7D7FF] [dim #D7D7FF]without changing behavior.[/dim #D7D7FF]

[bold #87D7FF]TARGETS[/bold #87D7FF] [bold #FFAF5F]◆ 940
tests/memory/test_memory_agents_view.py[/bold #FFAF5F] [#87D7FF]• 765
src/sase/sdd/_artifact_link_event_store.py[/#87D7FF] [#87D7FF]• 745
src/sase/ace/tui/modals/approve_options_modal.py[/#87D7FF] [#87D7FF]• 735
src/sase/bead/cli_work_task.py[/#87D7FF] [#87D7FF]• 734
src/sase/memory/agents_view.py[/#87D7FF] [#87D7FF]• 725
src/sase/ace/tui/widgets/prompt_panel/_agent_wait_section.py[/#87D7FF] [#87D7FF]• 720
src/sase/ace/tui/modals/project_management_rendering.py[/#87D7FF] [#87D7FF]• 708
src/sase/main/_reboot_terminal.py[/#87D7FF] [#87D7FF]• 706
src/sase/bead/epic_launch.py[/#87D7FF] [#87D7FF]• 705
src/sase/ace/tui/memory_panel_catalog.py[/#87D7FF] [dim #A8A8A8]…and 8 more[/dim
#A8A8A8]

[dim #A8A8A8]2 scan roots · limits 1,000 / 850 / 700 · floor 700 · worst-first[/dim
#A8A8A8]]]) %model:@medium %auto %queue(capacity=20) #gh:gh_sase-org__sase Can you help
me split the `tests/memory/test_memory_agents_view.py` file into multiple files? Use
your best judgment, but keep every resulting file at 500 lines of code or fewer.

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
