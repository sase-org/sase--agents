# Chat History - ace-run (toobig-bl.test_host_completion.0)

- **TIMESTAMP:** 2026-12-22 02:19:57 EST
- **MODEL:** claude/opus
- **AGENT:** toobig-bl.test_host_completion.0

## Prompt

%id:toobig-bl.test_host_completion.0
%clan(toobig-bl, tribe=chop, summary=[[[bold #D75FFF]◆ TOOBIG SPLIT · 1 OF 62 FILES[/bold #D75FFF]
[bold #87D7FF]MISSION[/bold #87D7FF]
[dim #D7D7FF]Decompose oversized Python modules into focused, reviewable units[/dim #D7D7FF]
[dim #D7D7FF]without changing behavior.[/dim #D7D7FF]

[bold #87D7FF]TARGETS[/bold #87D7FF]
[bold #FFAF5F]◆ 965  src/sase/ace/tui/modals/statistics_pane_rendering.py cooled[/bold #FFAF5F]
[bold #FFAF5F]◆ 871  src/sase/bead/work_sase_block.py cooled[/bold #FFAF5F]
[bold #FFAF5F]◆ 865  src/sase/agents_sync/publication_planning.py cooled[/bold #FFAF5F]
[bold #FFAF5F]◆ 973  tests/test_host_completion.py[/bold #FFAF5F]
[bold #FFAF5F]◆ 964  tests/test_bead/test_task_image_import.py[/bold #FFAF5F]
[bold #FFAF5F]◆ 939  tests/agents_sync/test_inventory_scope.py[/bold #FFAF5F]
[bold #FFAF5F]◆ 933  tests/test_commit_expectation_acceptance.py[/bold #FFAF5F]
[bold #FFAF5F]◆ 928  tests/ace/tui/test_statistics_view_number_select.py[/bold #FFAF5F]
[bold #FFAF5F]◆ 923  tests/test_legend_e2e_integration.py[/bold #FFAF5F]
[bold #FFAF5F]◆ 901  tests/test_monitor_wait_dependency_live_receipt.py[/bold #FFAF5F]
[dim #A8A8A8]…and 52 more[/dim #A8A8A8]

[dim #A8A8A8]2 scan roots · limits 1,000 / 850 / 700 · floor 700 · worst-first[/dim #A8A8A8]]])
%model:@medium
%auto
%queue(capacity=5)
#gh:gh_sase-org__sase Can you help me split the `tests/test_host_completion.py` file into multiple files? Use your best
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

The `__test__ = False` facade is the established convention for split test modules (131 of them), so I'll use it. The test bodies move by exact line slice.

`mypy` and `toobig` pass. `symvision` fails only on pragmas in `src/` that this split doesn't touch, and those errors suggest a stale `sase-bob` checkout. I'll refresh it through the repo skill.

The checkout is missing outright; symvision just reports that as "does not reference symbol". I'll open it as you instructed.

All three lints pass. Now the full check.

I split `tests/test_host_completion.py` (973 lines) into four test modules plus a small shared helper, and the largest new file is 361 lines. All 25 original tests still run and pass, but `sase tool run check` exits 1 on four failures the split didn't cause.

| File | Lines | Contents |
|---|---|---|
| `tests/test_host_completion.py` | 51 | Facade that re-exports the public test names |
| `tests/test_host_completion_lookup.py` | 361 | Looking up a named agent: verdicts, waiting, pending gates, incomplete data |
| `tests/test_host_completion_research.py` | 254 | Research report and research clan lookups |
| `tests/test_host_completion_recovery.py` | 195 | Strand-recovery state |
| `tests/test_host_completion_live_project.py` | 182 | The real-binding test against a live process |
| `tests/_host_completion_fakes.py` | 16 | `snapshot`, the one helper several modules need |

- **Behavior:** every function is identical to the original, apart from `_snapshot` becoming `snapshot`. Helpers used by one module moved into it and kept their `_` names, and monkeypatch targets are unchanged.
- **Running the old file:** the facade sets `__test__ = False`, as the repo's other split test modules do. Running `pytest tests/test_host_completion.py` alone therefore collects nothing; use `tests/test_host_completion*.py`.

## Checks
`_lint-symvision`, `_lint-mypy` and `_lint-toobig` all pass; symvision needed the `sase-bob` checkout opened first. In `sase tool run check`, every lint stage passed and the test stage had 68,924 passes and 4 failures:

- **Three in `tests/core/test_disk_footprint_inventory.py`:** they fail the same way without my changes and pass once `XDG_CACHE_HOME` is unset. This is already filed as `sase-22r`; the check's own triage pointed to `sase-21i`, a related but different bug.
- **`test_finalizing_latch_suppresses_staged_pipe_then_continues_same_workspace`:** this matches the known flake `sase-1yy`, with the same "session member '0--0' already exists" error under full load. It passed when I reran it alone, with and without the split.

I left those four alone and filed nothing new. The commit is submitted and lands when this turn ends.
