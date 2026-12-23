- **AGENTS:**
  - [bbugyi200.athena.toobig-ci.agent_list_render_cache.0](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.toobig-ci.agent_list_render_cache.0/README.md)

%id:toobig-ci.agent_list_render_cache.0 %clan(toobig-ci, tribe=chop, summary=[[[bold
#D75FFF]◆ TOOBIG SPLIT · 1 OF 38 FILES[/bold #D75FFF] [bold #87D7FF]MISSION[/bold
#87D7FF] [dim #D7D7FF]Decompose oversized Python modules into focused, reviewable
units[/dim #D7D7FF] [dim #D7D7FF]without changing behavior.[/dim #D7D7FF]

[bold #87D7FF]TARGETS[/bold #87D7FF] [#87D7FF]• 719
…/core/wait_dependency_resolution/_index_candidate_queries.py cooled[/#87D7FF]
[#87D7FF]• 711 src/sase/ace/tui/models/_agent_clan.py cooled[/#87D7FF] [#87D7FF]• 709
src/sase/ace/tui/widgets/_agent_list_render_cache.py[/#87D7FF] [#87D7FF]• 709
src/sase/snippet/catalog.py[/#87D7FF] [#87D7FF]• 707
src/sase/main/_repo_init_sidecars.py[/#87D7FF] [#87D7FF]• 705
src/sase/scripts/_chop_wait_checks_terminal.py[/#87D7FF] [#87D7FF]• 701
src/sase/main/query_handler/_launch.py[/#87D7FF] [#87D7FF]• 843
tests/ace/tui/test_event_handlers_auto_refresh_debounce_tokens.py[/#87D7FF] [#87D7FF]•
841 tests/test_host_completion_gates.py[/#87D7FF] [#87D7FF]• 837
tests/test_stranded_collector.py[/#87D7FF] [dim #A8A8A8]…and 28 more[/dim #A8A8A8]

[dim #A8A8A8]2 scan roots · limits 1,000 / 850 / 700 · floor 700 · worst-first[/dim
#A8A8A8]]]) %model:@medium %auto %queue(capacity=5) #gh:gh_sase-org__sase Can you help
me split the `src/sase/ace/tui/widgets/_agent_list_render_cache.py` file into multiple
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
