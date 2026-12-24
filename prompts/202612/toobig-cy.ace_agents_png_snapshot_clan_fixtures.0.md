- **AGENTS:**
  - [bbugyi200.athena.toobig-cy.ace_agents_png_snapshot_clan_fixtures.0](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.toobig-cy.ace_agents_png_snapshot_clan_fixtures.0/README.md)

%id:toobig-cy.ace_agents_png_snapshot_clan_fixtures.0 %clan(toobig-cy, tribe=chop,
summary=[[[bold #D75FFF]◆ TOOBIG SPLIT · 1 OF 24 FILES[/bold #D75FFF] [bold
#87D7FF]MISSION[/bold #87D7FF] [dim #D7D7FF]Decompose oversized Python modules into
focused, reviewable units[/dim #D7D7FF] [dim #D7D7FF]without changing behavior.[/dim
#D7D7FF]

[bold #87D7FF]TARGETS[/bold #87D7FF] [#87D7FF]• 769 tests/test_exercise_release.py
cooled[/#87D7FF] [#87D7FF]• 755
tests/ace/tui/visual/_ace_agents_png_snapshot_clan_fixtures.py[/#87D7FF] [#87D7FF]• 744
tests/ace/tui/models/test_agent_tribe_summary.py[/#87D7FF] [#87D7FF]• 744
tests/test_plan_approve_cli.py[/#87D7FF] [#87D7FF]• 743
tests/test_agent_gate_kill_guard.py[/#87D7FF] [#87D7FF]• 742
tests/ace/tui/test_prompt_input_collection_launch.py[/#87D7FF] [#87D7FF]• 741
tests/test_reasoning_effort_metadata_persistence.py[/#87D7FF] [#87D7FF]• 738
tests/axe/test_session_member_successor_names.py[/#87D7FF] [#87D7FF]• 736
tests/test_release_metrics.py[/#87D7FF] [#87D7FF]• 734
tests/ace/tui/widgets/test_macro_completion.py[/#87D7FF] [dim #A8A8A8]…and 14 more[/dim
#A8A8A8]

[dim #A8A8A8]2 scan roots · limits 1,000 / 850 / 700 · floor 700 · worst-first[/dim
#A8A8A8]]]) %model:@medium %auto %queue(capacity=5) #gh:gh_sase-org__sase Can you help
me split the `tests/ace/tui/visual/_ace_agents_png_snapshot_clan_fixtures.py` file into
multiple files? Use your best judgment, but keep every resulting file at 500 lines of
code or fewer.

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
