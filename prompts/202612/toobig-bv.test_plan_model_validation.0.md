- **AGENTS:**
  - [bbugyi200.athena.toobig-bv.test_plan_model_validation.0](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.toobig-bv.test_plan_model_validation.0/README.md)

%id:toobig-bv.test_plan_model_validation.0 %clan(toobig-bv, tribe=chop, summary=[[[bold
#D75FFF]◆ TOOBIG SPLIT · 1 OF 53 FILES[/bold #D75FFF] [bold #87D7FF]MISSION[/bold
#87D7FF] [dim #D7D7FF]Decompose oversized Python modules into focused, reviewable
units[/dim #D7D7FF] [dim #D7D7FF]without changing behavior.[/dim #D7D7FF]

[bold #87D7FF]TARGETS[/bold #87D7FF] [bold #FFAF5F]◆ 965
src/sase/ace/tui/modals/statistics_pane_rendering.py cooled[/bold #FFAF5F] [bold
#FFAF5F]◆ 891 tests/agents_sync/test_git_sync_outbox/test_retry_retired.py cooled[/bold
#FFAF5F] [bold #FFAF5F]◆ 876 tests/test_plan_model_validation.py[/bold #FFAF5F] [bold
#FFAF5F]◆ 875 tests/test_plan_validate.py[/bold #FFAF5F] [bold #FFAF5F]◆ 860
tests/test_full_ci_shards.py[/bold #FFAF5F] [bold #FFAF5F]◆ 857
tests/agents_sync/test_publication_hoods.py[/bold #FFAF5F] [bold #FFAF5F]◆ 857
tests/test_updates_indicator.py[/bold #FFAF5F] [#87D7FF]• 831
src/sase/sdd/evidence_resolution.py[/#87D7FF] [#87D7FF]• 809
src/sase/core/bead_mutation_facade.py[/#87D7FF] [#87D7FF]• 795
src/sase/finalizers/commit_expectation_settlement.py[/#87D7FF] [dim #A8A8A8]…and 43
more[/dim #A8A8A8]

[dim #A8A8A8]2 scan roots · limits 1,000 / 850 / 700 · floor 700 · worst-first[/dim
#A8A8A8]]]) %model:@medium %auto %queue(capacity=5) #gh:gh_sase-org__sase Can you help
me split the `tests/test_plan_model_validation.py` file into multiple files? Use your
best judgment, but keep every resulting file at 500 lines of code or fewer.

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
