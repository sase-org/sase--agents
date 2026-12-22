# Chat History - ace-run (toobig-bx.test_full_ci_shards.0)

- **TIMESTAMP:** 2026-12-22 07:57:22 EST
- **MODEL:** claude/opus
- **AGENT:** toobig-bx.test_full_ci_shards.0

## Prompt

%id:toobig-bx.test_full_ci_shards.0
%clan(toobig-bx, tribe=chop, summary=[[[bold #D75FFF]◆ TOOBIG SPLIT · 1 OF 51 FILES[/bold #D75FFF]
[bold #87D7FF]MISSION[/bold #87D7FF]
[dim #D7D7FF]Decompose oversized Python modules into focused, reviewable units[/dim #D7D7FF]
[dim #D7D7FF]without changing behavior.[/dim #D7D7FF]

[bold #87D7FF]TARGETS[/bold #87D7FF]
[bold #FFAF5F]◆ 965  src/sase/ace/tui/modals/statistics_pane_rendering.py cooled[/bold #FFAF5F]
[bold #FFAF5F]◆ 884  tests/test_full_ci_shards.py[/bold #FFAF5F]
[bold #FFAF5F]◆ 875  tests/test_plan_validate.py[/bold #FFAF5F]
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
#gh:gh_sase-org__sase Can you help me split the `tests/test_full_ci_shards.py` file into multiple files? Use your best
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

The four focused test modules and a shared helper module are generated. Next I'm turning the original file into a re-exporting facade, then checking that every test ID and body survived.

Mypy and toobig pass. Symvision is complaining about `sase-bob` references, which points to the linked checkout rather than this split, so I'll open that repo and rerun.

Opening the checkout refreshed it, and symvision now passes. The last check is the full `check` run.

Everything is green, so I'm submitting the final declaration.

I split `tests/test_full_ci_shards.py` (884 lines) into four focused test modules plus a shared helper module, and every file is now under 270 lines. All 65 original test IDs still collect and pass. An AST comparison found no differences beyond the helper and fixture renames.

| File | Lines | Contents |
|---|---|---|
| `tests/test_full_ci_shards.py` | 87 | Facade that re-exports the original public names; pytest doesn't collect it |
| `tests/_full_ci_shards_helpers.py` | 227 | `ShardSet`, the shared fixtures, constants and helpers |
| `tests/test_full_ci_shards_sessions.py` | 137 | Merging shard sessions |
| `tests/test_full_ci_shards_set.py` | 195 | Accepting only the complete, planned shard set |
| `tests/test_full_ci_shards_coverage.py` | 264 | Combining shard coverage |
| `tests/test_full_ci_shards_timings.py` | 122 | Publishing shard timings |

- **Helper names:** four helpers used by more than one module are now public in the private helper module: `make_session`, `make_repo`, `assert_invalid` and `edit_json`. Helpers with a single user stay `_`-prefixed next to their tests, and no `_private` name is imported between the new modules.
- **Fixtures:** the shared fixtures keep their pytest names (`tool`, `writer`, `repo`, `shards`), and the facade still exports them under those names. Monkeypatch targets didn't need to change.
- **Running the tests:** `pytest tests/test_full_ci_shards.py` on its own now runs nothing, as with your other recent splits. Use `tests/test_full_ci_shards_*.py` instead.

**Checks:** `_lint-mypy`, `_lint-toobig` and `sase tool run check` all pass. `_lint-symvision` failed at first on `sase-bob` references unrelated to this split, and passed after I opened that checkout with `sase repo open sase-bob`.

The changes aren't committed yet; the host will commit them now that this turn is ending.
