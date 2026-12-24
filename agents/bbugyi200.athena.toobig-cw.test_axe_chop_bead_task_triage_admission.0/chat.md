# Chat History - ace-run (toobig-cw.test_axe_chop_bead_task_triage_admission.0)

- **TIMESTAMP:** 2026-12-24 08:28:49 EST
- **MODEL:** claude/opus
- **AGENT:** toobig-cw.test_axe_chop_bead_task_triage_admission.0

## Prompt

%id:toobig-cw.test_axe_chop_bead_task_triage_admission.0
%clan(toobig-cw, tribe=chop, summary=[[[bold #D75FFF]◆ TOOBIG SPLIT · 1 OF 31 FILES[/bold #D75FFF]
[bold #87D7FF]MISSION[/bold #87D7FF]
[dim #D7D7FF]Decompose oversized Python modules into focused, reviewable units[/dim #D7D7FF]
[dim #D7D7FF]without changing behavior.[/dim #D7D7FF]

[bold #87D7FF]TARGETS[/bold #87D7FF]
[#87D7FF]• 837  tests/test_stranded_collector.py cooled[/#87D7FF]
[#87D7FF]• 827  tests/dev_update/test_prebuild.py cooled[/#87D7FF]
[#87D7FF]• 810  tests/agents_sync/test_git_sync.py cooled[/#87D7FF]
[#87D7FF]• 803  tests/ace/tui/test_statistics_pane_loading.py cooled[/#87D7FF]
[#87D7FF]• 802  tests/test_bead/test_cli_work_task.py cooled[/#87D7FF]
[#87D7FF]• 778  tests/agents_sync/test_inventory_history.py cooled[/#87D7FF]
[#87D7FF]• 778  tests/test_axe_chop_bead_task_triage_admission.py[/#87D7FF]
[#87D7FF]• 769  tests/test_exercise_release.py[/#87D7FF]
[#87D7FF]• 755  tests/ace/tui/visual/_ace_agents_png_snapshot_clan_fixtures.py[/#87D7FF]
[#87D7FF]• 744  tests/ace/tui/models/test_agent_tribe_summary.py[/#87D7FF]
[dim #A8A8A8]…and 21 more[/dim #A8A8A8]

[dim #A8A8A8]2 scan roots · limits 1,000 / 850 / 700 · floor 700 · worst-first[/dim #A8A8A8]]])
%model:@medium
%auto
%queue(capacity=5)
#gh:gh_sase-org__sase Can you help me split the `tests/test_axe_chop_bead_task_triage_admission.py` file into multiple files? Use your best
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

All three lints pass on current upstream. Now the full check.

`sase tool run check` passes, so I'm submitting the final declaration.

I split `tests/test_axe_chop_bead_task_triage_admission.py` (778 lines) into three test modules, all well under 500 lines. The same 31 tests are collected, and their code is identical apart from the helper renames.

| File | Lines | Covers |
|---|---|---|
| `test_axe_chop_bead_task_triage_admission.py` | 325 | flag on/off, holds, daily and tick caps |
| `test_axe_chop_bead_task_triage_admission_submit.py` | 222 | lost, crashed or blocked submits |
| `test_axe_chop_bead_task_triage_admission_proof.py` | 267 | launch proofs, and how reservations and grants settle |

- **Helper renames:** the shared helpers in `_axe_chop_bead_task_triage_admission_helpers.py` now have public names, such as `open_task`, `add_grant` and `agent_record`. The `_run` helper moved there as `run_tick`. The existing `_pass` and `_resume` test modules import the same helpers, so I updated their names too.
- **Dropped import:** the three modules no longer import the `_default_task_triage_min_plus_ones` fixture. It set the same zero bar that `patch_project` already sets, and the one test that skips `patch_project` never runs the tick.

**Checks:** `_lint-symvision`, `_lint-mypy`, `_lint-toobig` and `sase tool run check` all pass.

**Symvision:** it failed at first for two reasons unrelated to the split:
- The `sase-bob` checkout was missing, so I opened it.
- The `Justfile` had two outdated entries that upstream had already removed. I fast-forwarded this workspace by one commit (`a1c6dd9a2e`) to pick that up.

The commit is declared, and SASE will create it when this turn ends.
