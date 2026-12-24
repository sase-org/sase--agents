# Chat History - ace-run (toobig-cr.test_prebuild.0)

- **TIMESTAMP:** 2026-12-24 03:18:56 EST
- **MODEL:** claude/opus
- **AGENT:** toobig-cr.test_prebuild.0

## Prompt

%id:toobig-cr.test_prebuild.0
%clan(toobig-cr, tribe=chop, summary=[[[bold #D75FFF]◆ TOOBIG SPLIT · 1 OF 31 FILES[/bold #D75FFF]
[bold #87D7FF]MISSION[/bold #87D7FF]
[dim #D7D7FF]Decompose oversized Python modules into focused, reviewable units[/dim #D7D7FF]
[dim #D7D7FF]without changing behavior.[/dim #D7D7FF]

[bold #87D7FF]TARGETS[/bold #87D7FF]
[#87D7FF]• 837  tests/test_stranded_collector.py cooled[/#87D7FF]
[#87D7FF]• 827  tests/dev_update/test_prebuild.py[/#87D7FF]
[#87D7FF]• 810  tests/agents_sync/test_git_sync.py[/#87D7FF]
[#87D7FF]• 803  tests/ace/tui/test_statistics_pane_loading.py[/#87D7FF]
[#87D7FF]• 802  tests/test_bead/test_cli_work_task.py[/#87D7FF]
[#87D7FF]• 778  tests/agents_sync/test_inventory_history.py[/#87D7FF]
[#87D7FF]• 778  tests/test_axe_chop_bead_task_triage_admission.py[/#87D7FF]
[#87D7FF]• 769  tests/test_exercise_release.py[/#87D7FF]
[#87D7FF]• 755  tests/ace/tui/visual/_ace_agents_png_snapshot_clan_fixtures.py[/#87D7FF]
[#87D7FF]• 744  tests/ace/tui/models/test_agent_tribe_summary.py[/#87D7FF]
[dim #A8A8A8]…and 21 more[/dim #A8A8A8]

[dim #A8A8A8]2 scan roots · limits 1,000 / 850 / 700 · floor 700 · worst-first[/dim #A8A8A8]]])
%model:@medium
%auto
%queue(capacity=5)
#gh:gh_sase-org__sase Can you help me split the `tests/dev_update/test_prebuild.py` file into multiple files? Use your best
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

All three lints pass with zero findings in the split files. Next is the full `check`. Alongside it I'll run the macro-terminology contract test, because its pin table names `test_prebuild.py`.

I split `tests/dev_update/test_prebuild.py` (827 lines) into three test files and one helper, all well under 500 lines. The three lints pass, but `sase tool run check` failed on three tests that have nothing to do with the split.

| File | Lines | Contents |
|---|---|---|
| `test_prebuild.py` | 151 | scheduling, mirror setup, writer-lock probe, LSP naming, command timeouts |
| `test_prebuild_consume.py` | 293 | installing a prebuilt set, mismatch and failure reasons, `consume` exit codes |
| `test_prebuild_produce.py` | 360 | producer lock, build priority, stamping and pruning, aborts when an update starts |
| `_prebuild_helpers.py` | 56 | `FakeRunner` and `COMMIT`, the only shared pieces |

- **Behavior:** the test code was moved unchanged, and the same 31 tests are collected and pass. Monkeypatch targets didn't need changing.
- **Imports:** `FakeRunner` and `COMMIT` can still be imported from `test_prebuild.py`, because the tests there use them. No `_`-prefixed name is imported across the new files; helpers needed by only one file moved into it.

**Checks**
- **Lints:** `_lint-symvision`, `_lint-mypy` and `_lint-toobig` all pass. The `sase-bob` checkout was missing, so I opened it first.
- **`sase tool run check`:** 70,107 tests passed and 3 failed, all in `tests/core/test_disk_footprint_inventory.py`.
- **Cause:** those tests measure this machine's real Git mirror cache when `XDG_CACHE_HOME` is set. All 15 tests in that file pass with the variable unset, and the file imports nothing from the split.
- **Tracking:** this is already open as `sase-22r`, where earlier agents reproduced it without this change. I added this run as another report and left the bug itself alone.

The check's automatic failure triage was unavailable because its database was locked, so that diagnosis comes from my own reruns. The commit is submitted and will be made when this turn ends.
