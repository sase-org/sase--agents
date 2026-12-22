# Chat History - ace-run (toobig-bm.test_task_image_import.0)

- **TIMESTAMP:** 2026-12-22 02:49:15 EST
- **MODEL:** claude/opus
- **AGENT:** toobig-bm.test_task_image_import.0

## Prompt

%id:toobig-bm.test_task_image_import.0
%clan(toobig-bm, tribe=chop, summary=[[[bold #D75FFF]◆ TOOBIG SPLIT · 1 OF 62 FILES[/bold #D75FFF]
[bold #87D7FF]MISSION[/bold #87D7FF]
[dim #D7D7FF]Decompose oversized Python modules into focused, reviewable units[/dim #D7D7FF]
[dim #D7D7FF]without changing behavior.[/dim #D7D7FF]

[bold #87D7FF]TARGETS[/bold #87D7FF]
[bold #FFAF5F]◆ 965  src/sase/ace/tui/modals/statistics_pane_rendering.py cooled[/bold #FFAF5F]
[bold #FFAF5F]◆ 871  src/sase/bead/work_sase_block.py cooled[/bold #FFAF5F]
[bold #FFAF5F]◆ 865  src/sase/agents_sync/publication_planning.py cooled[/bold #FFAF5F]
[bold #FFAF5F]◆ 973  tests/test_host_completion.py cooled[/bold #FFAF5F]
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
#gh:gh_sase-org__sase Can you help me split the `tests/test_bead/test_task_image_import.py` file into multiple files? Use your best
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

That file change is from my own script. The glob didn't expand inside the zsh variable, so the new modules haven't been formatted or linted yet. Rerunning with a real glob.

The checkout is missing altogether, which is the case you described. I'll open it and rerun the lint.

All three lints pass. Next is the full check.

Everything passes. Now the SASE final declaration, which has to be my last action.

I split `tests/test_bead/test_task_image_import.py` (964 lines) into four test modules and a shared helper module. The largest new file is 280 lines. All three lints and `sase tool run check` pass, and the commit is queued for the host to make when this turn ends.

| File in `tests/test_bead/` | Lines | Contents |
|---|---|---|
| `test_task_image_import.py` | 53 | Facade that re-exports the 16 public test names; pytest doesn't collect it |
| `test_task_image_import_routing.py` | 217 | Public and private routing, wrong-directory reads, extension fixes, name collisions |
| `test_task_image_import_refusals.py` | 219 | Policy, validation and store-misconfiguration refusals |
| `test_task_image_import_confirmation.py` | 96 | Remote confirmation of uploads |
| `test_task_image_import_agent.py` | 280 | Private-only imports started by agents |
| `_task_image_import_helpers.py` | 253 | Shared project setup, cache-isolation fixture and assertions |

- **Helpers:** the shared ones now have public names inside the private helper module. `_init_bare_remote` and `_GIT_TIMEOUT` are only used there, so they keep their underscore.
- **Other file changed:** `test_task_attachment_import.py` was importing `_private` names from the original module. It now imports the public names from the helper module.
- **Behavior:** every function is identical to the original apart from the helper renames. The same 87 tests are collected across the split files and `test_task_attachment_import.py`, and all pass.
- **Symvision:** it failed at first because the linked `sase-bob` checkout was missing. It passed once I opened the checkout as you described.
