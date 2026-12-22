# Chat History - ace-run (toobig-c3.mutation.0)

- **TIMESTAMP:** 2026-12-22 11:40:32 EST
- **MODEL:** claude/opus
- **AGENT:** toobig-c3.mutation.0

## Prompt

%id:toobig-c3.mutation.0
%clan(toobig-c3, tribe=chop, summary=[[[bold #D75FFF]◆ TOOBIG SPLIT · 1 OF 45 FILES[/bold #D75FFF]
[bold #87D7FF]MISSION[/bold #87D7FF]
[dim #D7D7FF]Decompose oversized Python modules into focused, reviewable units[/dim #D7D7FF]
[dim #D7D7FF]without changing behavior.[/dim #D7D7FF]

[bold #87D7FF]TARGETS[/bold #87D7FF]
[bold #FFAF5F]◆ 965  src/sase/ace/tui/modals/statistics_pane_rendering.py cooled[/bold #FFAF5F]
[#87D7FF]• 795  src/sase/finalizers/commit_expectation_settlement.py cooled[/#87D7FF]
[#87D7FF]• 767  src/sase/snippet/mutation.py[/#87D7FF]
[#87D7FF]• 764  src/sase/workflows/commit/workflow_resume.py[/#87D7FF]
[#87D7FF]• 752  src/sase/bead/attachments/task_import.py[/#87D7FF]
[#87D7FF]• 746  src/sase/scripts/sase_chop_epic_rearm.py[/#87D7FF]
[#87D7FF]• 744  src/sase/main/parser_artifact.py[/#87D7FF]
[#87D7FF]• 738  src/sase/macro/sase_block.py[/#87D7FF]
[#87D7FF]• 733  src/sase/agents_sync/_publication_replay_recovery_apply.py[/#87D7FF]
[#87D7FF]• 731  src/sase/axe/run_agent_exec_plan_accept.py[/#87D7FF]
[dim #A8A8A8]…and 35 more[/dim #A8A8A8]

[dim #A8A8A8]2 scan roots · limits 1,000 / 850 / 700 · floor 700 · worst-first[/dim #A8A8A8]]])
%model:@medium
%auto
%queue(capacity=5)
#gh:gh_sase-org__sase Can you help me split the `src/sase/snippet/mutation.py` file into multiple files? Use your best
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

The only source lines that didn't carry over are import lines I regrouped. Next I'll add one-line docstrings to the helpers that are now shared, then format and run the lints and tests.

All checks pass. The last step is the final declaration.

I split `src/sase/snippet/mutation.py` (767 lines) into four private modules behind a small facade. The largest new file is 383 lines.

| File | Lines | Contents |
|---|---|---|
| `mutation.py` | 26 | Facade that re-exports the same nine public names as before |
| `_mutation_upsert.py` | 383 | `add_snippet`, `update_snippet` and their private helpers |
| `_mutation_delete.py` | 238 | `delete_snippet` and its two private helpers |
| `_mutation_move.py` | 112 | `move_snippet` |
| `_mutation_shared.py` | 89 | Error classes, `WritableSnippetScope`, and the four helpers used by more than one module |

- **Behavior:** all 21 functions and classes match the originals when compared as parsed code, apart from the helper renames and three added docstrings.
- **Renamed helpers:** the four shared helpers now have public names: `resolve_mutation_target`, `normalize_target_arg`, `restore_command` and `invalidate_after_write`. Helpers used by only one module keep their `_` prefix, and no `_`-prefixed name is imported across the new modules.
- **Tests:** two tests in `tests/test_snippet_mutation.py` patched functions on the old module, so I pointed them at the new modules that own those functions.

**Checks:** `_lint-mypy` and `_lint-toobig` passed. `_lint-symvision` first failed because the `sase-bob` checkout was missing, and passed once I opened it. `sase tool run check` then passed every stage, including the scoped tests.

The commit is declared, and the host will create it now that this turn is ending.
