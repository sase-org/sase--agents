# Chat History - ace-run (toobig-cq.test_stranded_collector.0)

- **TIMESTAMP:** 2026-12-24 00:02:14 EST
- **MODEL:** claude/opus
- **AGENT:** toobig-cq.test_stranded_collector.0

## Prompt

%id:toobig-cq.test_stranded_collector.0
%clan(toobig-cq, tribe=chop, summary=[[[bold #D75FFF]◆ TOOBIG SPLIT · 1 OF 34 FILES[/bold #D75FFF]
[bold #87D7FF]MISSION[/bold #87D7FF]
[dim #D7D7FF]Decompose oversized Python modules into focused, reviewable units[/dim #D7D7FF]
[dim #D7D7FF]without changing behavior.[/dim #D7D7FF]

[bold #87D7FF]TARGETS[/bold #87D7FF]
[#87D7FF]• 719  …/core/wait_dependency_resolution/_index_candidate_queries.py cooled[/#87D7FF]
[#87D7FF]• 843  …/ace/tui/test_event_handlers_auto_refresh_debounce_tokens.py cooled[/#87D7FF]
[#87D7FF]• 841  tests/test_host_completion_gates.py cooled[/#87D7FF]
[#87D7FF]• 837  tests/test_stranded_collector.py[/#87D7FF]
[#87D7FF]• 827  tests/dev_update/test_prebuild.py[/#87D7FF]
[#87D7FF]• 810  tests/agents_sync/test_git_sync.py[/#87D7FF]
[#87D7FF]• 803  tests/ace/tui/test_statistics_pane_loading.py[/#87D7FF]
[#87D7FF]• 802  tests/test_bead/test_cli_work_task.py[/#87D7FF]
[#87D7FF]• 778  tests/agents_sync/test_inventory_history.py[/#87D7FF]
[#87D7FF]• 778  tests/test_axe_chop_bead_task_triage_admission.py[/#87D7FF]
[dim #A8A8A8]…and 24 more[/dim #A8A8A8]

[dim #A8A8A8]2 scan roots · limits 1,000 / 850 / 700 · floor 700 · worst-first[/dim #A8A8A8]]])
%model:@medium
%auto
%queue(capacity=5)
#gh:gh_sase-org__sase Can you help me split the `tests/test_stranded_collector.py` file into multiple files? Use your best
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

The file splits along clear lines: declared actions and lifecycles, session and candidate collection, and monitor follow-up receipts. I'll check function boundaries and sizes before cutting.

The split is AST-identical and collects the same 30 tests, but there are failures in the run. I'll check whether the environment or the split is causing them.

The failures came from a stale virtualenv missing the Rust binding. After `just install-venv`, all 128 pass. Next, the lints you asked for, one at a time.

Mypy and toobig are clean. Symvision's errors are all in `src/` files I didn't touch, and they suggest the `sase-bob` checkout is stale. I'll refresh it through the repo skill and rerun.

The checkout wasn't stale, it was missing. With `sase-bob` opened, symvision passes, so all three lints are green. Last step is the full check.

`sase-22r` is linked as the same leak in the same test file, so it's probably the exact match.

Exact match: `sase-22r` already tracks this bug and the cause, a leaked `XDG_CACHE_HOME`. I'll confirm that cause here, then add a +1 instead of filing a duplicate.

I split `tests/test_stranded_collector.py` (837 lines) into three test modules, all well under 500 lines. `sase tool run check` still exits 1 because of three disk-footprint tests that also fail without my changes.

| File | Lines | Covers |
|---|---|---|
| `tests/test_stranded_collector.py` | 282 | session membership, bead candidates, fallbacks |
| `tests/test_stranded_collector_declared_actions.py` | 212 | declared bead actions and member lifecycles |
| `tests/test_stranded_collector_monitor_receipts.py` | 376 | monitor follow-up receipts and published receivers |

- **Shared helpers:** all three modules needed `_dir` and `_NOW`, so they are now `make_artifact_dir` and `NOW` in the existing `tests/_stranded_collector_helpers.py`. Helpers used by only one module stayed private in that module.
- **Behavior:** apart from those two renames, every test body is identical to the original. The same 30 tests are collected, and they all pass.
- **No facade:** nothing imports from the original module, and re-exporting tests would run them twice.

**Lints:** `_lint-symvision`, `_lint-mypy` and `_lint-toobig` all pass. Symvision first failed because the linked `sase-bob` checkout was missing, so I opened it and reran.

**Full check:** every lint stage passed, and the test stage had 70,030 passes and 3 failures, all in `tests/core/test_disk_footprint_inventory.py`. Those tests read the real git mirror cache through `XDG_CACHE_HOME`, and all 15 tests in that file pass with the variable unset. This bug is already tracked as `sase-22r`, so I added this run as evidence there instead of filing a new bead. The check's triage suggested `sase-21i`, but that is a separate leak.

The commit is declared and will be made by the host now that this turn is over.
