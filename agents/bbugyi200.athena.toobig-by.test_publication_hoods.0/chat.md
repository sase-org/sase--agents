# Chat History - ace-run (toobig-by.test_publication_hoods.0)

- **TIMESTAMP:** 2026-12-22 08:34:13 EST
- **MODEL:** claude/opus
- **AGENT:** toobig-by.test_publication_hoods.0

## Prompt

%id:toobig-by.test_publication_hoods.0
%clan(toobig-by, tribe=chop, summary=[[[bold #D75FFF]◆ TOOBIG SPLIT · 1 OF 51 FILES[/bold #D75FFF]
[bold #87D7FF]MISSION[/bold #87D7FF]
[dim #D7D7FF]Decompose oversized Python modules into focused, reviewable units[/dim #D7D7FF]
[dim #D7D7FF]without changing behavior.[/dim #D7D7FF]

[bold #87D7FF]TARGETS[/bold #87D7FF]
[bold #FFAF5F]◆ 965  src/sase/ace/tui/modals/statistics_pane_rendering.py cooled[/bold #FFAF5F]
[bold #FFAF5F]◆ 884  tests/test_full_ci_shards.py cooled[/bold #FFAF5F]
[bold #FFAF5F]◆ 875  tests/test_plan_validate.py cooled[/bold #FFAF5F]
[bold #FFAF5F]◆ 857  tests/agents_sync/test_publication_hoods.py[/bold #FFAF5F]
[bold #FFAF5F]◆ 857  tests/test_updates_indicator.py[/bold #FFAF5F]
[#87D7FF]• 831  src/sase/sdd/evidence_resolution.py[/#87D7FF]
[#87D7FF]• 809  src/sase/core/bead_mutation_facade.py[/#87D7FF]
[#87D7FF]• 795  src/sase/finalizers/commit_expectation_settlement.py[/#87D7FF]
[#87D7FF]• 767  src/sase/snippet/mutation.py[/#87D7FF]
[#87D7FF]• 764  src/sase/workflows/commit/workflow_resume.py[/#87D7FF]
[dim #A8A8A8]…and 41 more[/dim #A8A8A8]

[dim #A8A8A8]2 scan roots · limits 1,000 / 850 / 700 · floor 700 · worst-first[/dim #A8A8A8]]])
%model:@medium
%auto
%queue(capacity=5)
#gh:gh_sase-org__sase Can you help me split the `tests/agents_sync/test_publication_hoods.py` file into multiple files? Use your best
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

Next I'll tidy the helper's spacing, check that every test body is AST-identical to the original apart from the three helper renames, and run the tests and the three lints one at a time.

The `sase-bob` checkout was missing, and symvision passes now that it's there. Next is the full check.

I split `tests/agents_sync/test_publication_hoods.py` (857 lines) into five test modules, a shared helper module and a small facade; the largest is 232 lines. All 17 tests still pass, and an AST comparison confirmed every test body is unchanged apart from three helper renames.

| File in `tests/agents_sync/` | Lines | Contents |
|---|---|---|
| `test_publication_hoods.py` | 56 | Facade that re-exports the public names; pytest doesn't collect it, so nothing runs twice |
| `test_publication_hoods_routing.py` | 118 | Hood routing, membership and requested-hood selection |
| `test_publication_hoods_legacy_split.py` | 132 | Splitting a legacy research snapshot into shards |
| `test_publication_hoods_migration_planning.py` | 232 | Planner migration and refusal cases |
| `test_publication_hoods_migration_cache.py` | 195 | Cache eviction and replanning after a failed apply |
| `test_publication_hoods_migration_transaction.py` | 207 | Commit-publication transactions |
| `_publication_hoods_helpers.py` | 64 | Shared constants and builders |

- **Helpers:** `_run`, `_snapshot_path` and `_write_snapshot_and_manifest` are each used by several modules. They are now public as `run_record`, `snapshot_path` and `write_snapshot_and_manifest` in the private helper module.
- **Private imports:** no `_`-prefixed name crosses between the new modules. Some still import `_run` and `_target` from the existing `publication_fixtures.py`, as the original file did.
- **Monkeypatch targets:** these all point at `sase` modules, so none needed retargeting.

**Checks:** `just _lint-mypy` and `just _lint-toobig` passed first time. `just _lint-symvision` failed at first because the linked `sase-bob` checkout was missing, and passed once I opened it. `sase tool run check` then passed in full.

The commit is declared, and the host will create it now that this turn is ending.
