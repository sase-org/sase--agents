# Chat History - ace-run (toobig-bq.test_legend_e2e_integration.0)

- **TIMESTAMP:** 2026-12-22 04:40:44 EST
- **MODEL:** claude/opus
- **AGENT:** toobig-bq.test_legend_e2e_integration.0

## Prompt

%id:toobig-bq.test_legend_e2e_integration.0
%clan(toobig-bq, tribe=chop, summary=[[[bold #D75FFF]◆ TOOBIG SPLIT · 1 OF 62 FILES[/bold #D75FFF]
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
[bold #FFAF5F]◆ 923  tests/test_legend_e2e_integration.py[/bold #FFAF5F]
[bold #FFAF5F]◆ 901  tests/test_monitor_wait_dependency_live_receipt.py[/bold #FFAF5F]
[dim #A8A8A8]…and 52 more[/dim #A8A8A8]

[dim #A8A8A8]2 scan roots · limits 1,000 / 850 / 700 · floor 700 · worst-first[/dim #A8A8A8]]])
%model:@medium
%auto
%queue(capacity=5)
#gh:gh_sase-org__sase Can you help me split the `tests/test_legend_e2e_integration.py` file into multiple files? Use your best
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

Every helper is used by a single test group, so none needs sharing. I'll slice the test bodies out verbatim and leave the original as a facade, matching the recent splits.

All 13 tests pass both before and after the split. Next are the three individual lints, plus an independent check that the bodies are unchanged.

The `sase-bob` checkout is simply missing, which is the case you described. `sase repo open` also needs a reason, so I'll supply one.

Symvision is clean with the checkout in place. Now the full check.

The check passed. I'll finish with the SASE final declaration.

I split `tests/test_legend_e2e_integration.py` (923 lines) into four focused test modules. The original file stays as a 53-line facade that re-exports the 13 public test names.

| Module | Lines | Covers |
|---|---|---|
| `test_legend_e2e_integration_review.py` | 275 | validation, proposal guardrails, gate spec, review modal, edit checks |
| `test_legend_e2e_integration_beads.py` | 269 | archive/launch, bead reads, canceled child epics, clan summary, decisions |
| `test_legend_e2e_integration_tier_parity.py` | 233 | escalation, associations and completions, display and status labels |
| `test_legend_e2e_integration_cli.py` | 175 | plan list, show, search and stats |

- **Behavior:** All test and helper bodies are identical to the originals, confirmed with a syntax-tree comparison. The same 13 tests pass before and after. The facade sets `__test__ = False`, so pytest doesn't collect them twice.
- **Helpers:** Every `_private` helper was used only by the review tests, so they all moved there with their names unchanged. No private name crosses modules, and no shared helper module was needed. No monkeypatch targets had to change.
- **Lints and check:** `_lint-mypy` and `_lint-toobig` passed the first time. `_lint-symvision` failed at first because the linked `sase-bob` checkout was missing, and it passed once I opened that repo. `sase tool run check` then passed.

The changes are declared for commit, and the host will commit them when this turn ends.
