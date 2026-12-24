# Chat History - ace-run (toobig-cn.test_event_handlers_auto_refresh_debounce_tokens.0)

- **TIMESTAMP:** 2026-12-23 20:30:52 EST
- **MODEL:** claude/opus
- **AGENT:** toobig-cn.test_event_handlers_auto_refresh_debounce_tokens.0

## Prompt

%id:toobig-cn.test_event_handlers_auto_refresh_debounce_tokens.0
%clan(toobig-cn, tribe=chop, summary=[[[bold #D75FFF]◆ TOOBIG SPLIT · 1 OF 34 FILES[/bold #D75FFF]
[bold #87D7FF]MISSION[/bold #87D7FF]
[dim #D7D7FF]Decompose oversized Python modules into focused, reviewable units[/dim #D7D7FF]
[dim #D7D7FF]without changing behavior.[/dim #D7D7FF]

[bold #87D7FF]TARGETS[/bold #87D7FF]
[#87D7FF]• 719  …/core/wait_dependency_resolution/_index_candidate_queries.py cooled[/#87D7FF]
[#87D7FF]• 843  tests/ace/tui/test_event_handlers_auto_refresh_debounce_tokens.py[/#87D7FF]
[#87D7FF]• 841  tests/test_host_completion_gates.py[/#87D7FF]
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
#gh:gh_sase-org__sase Can you help me split the `tests/ace/tui/test_event_handlers_auto_refresh_debounce_tokens.py` file into multiple files? Use your best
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

All 40 tests pass both before and after the split. Next I'll check that the test bodies are unchanged and run the three lints one at a time.

The checkout is missing, which is the case you described. I'll open it and rerun the lint.

Symvision passes with the checkout in place, so all three lints are green. Next is the full check.

The check failed on 3 disk-footprint tests, which look unrelated. "NEW" means I should treat them as mine until I have evidence otherwise, so I'll reproduce them alone and then on a clean tree.

`sase-21i` covers a different leak (`CARGO_TARGET_DIR`). Its linked `sase-22r` covers the same file and looks like the match, so I'll read that one.

This is an exact duplicate of `sase-22r`. I'll confirm the `XDG_CACHE_HOME` cause here before adding a +1, and check whether the failure made `check` skip any later stage.

The cause is confirmed: with `XDG_CACHE_HOME` unset, all 15 tests in that file pass. The failing stage was the last one, so nothing else was skipped. I'll add the +1 and then clean up.

It holds only the three scratch files I created, so I'll remove them by name.

I split the 843-line test file into four modules, the largest at 333 lines. `sase tool run check` still exits 1 because of three disk-footprint tests that also fail without my changes.

| File in `tests/ace/tui/` | Covers | Lines |
|---|---|---|
| `test_event_handlers_auto_refresh_debounce_tokens.py` (original path) | debounce and surface-token gating | 232 |
| `test_event_handlers_auto_refresh_trace.py` | tick and watcher trace output | 151 |
| `test_event_handlers_auto_refresh_axe_drift.py` | AXE token drift | 166 |
| `test_event_handlers_auto_refresh_agents_drift.py` | Agents index and pulse drift | 333 |

- **Shared helper:** three of the modules need `_seed_kinded`, so it is now `seed_kinded_surface_tokens` in the existing `_event_handlers_dirty_flags_helpers.py` (393 lines). None of the four modules import from each other. They still import `_FakeApp` and similar names from that helpers file, as the other tests in the folder do.
- **Behavior:** all 38 test functions are identical to the originals apart from that rename, and the same 40 test cases pass.
- **Lints:** `_lint-symvision`, `_lint-mypy` and `_lint-toobig` all pass. Symvision first needed the missing `sase-bob` checkout, which I opened as you described.

**Check failure:** every lint stage passed, and the test stage had 69,981 passes and 3 failures, all in `tests/core/test_disk_footprint_inventory.py`. Those tests measure the real git mirror cache whenever `XDG_CACHE_HOME` is set, as it is on this machine. With it unset, all 15 tests in that file pass.

This is already tracked as `sase-22r`, so I added this run there as evidence and left the bug alone. The check's triage output suggests `sase-21i` instead, but that is a separate `CARGO_TARGET_DIR` problem.

The split is submitted for commit, which happens automatically after this turn ends.
