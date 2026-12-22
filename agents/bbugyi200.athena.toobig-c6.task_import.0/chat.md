# Chat History - ace-run (toobig-c6.task_import.0)

- **TIMESTAMP:** 2026-12-22 15:48:30 EST
- **MODEL:** claude/opus
- **AGENT:** toobig-c6.task_import.0

## Prompt

%id:toobig-c6.task_import.0
%clan(toobig-c6, tribe=chop, summary=[[[bold #D75FFF]◆ TOOBIG SPLIT · 1 OF 42 FILES[/bold #D75FFF]
[bold #87D7FF]MISSION[/bold #87D7FF]
[dim #D7D7FF]Decompose oversized Python modules into focused, reviewable units[/dim #D7D7FF]
[dim #D7D7FF]without changing behavior.[/dim #D7D7FF]

[bold #87D7FF]TARGETS[/bold #87D7FF]
[bold #FFAF5F]◆ 965  src/sase/ace/tui/modals/statistics_pane_rendering.py cooled[/bold #FFAF5F]
[#87D7FF]• 752  src/sase/bead/attachments/task_import.py[/#87D7FF]
[#87D7FF]• 746  src/sase/scripts/sase_chop_epic_rearm.py[/#87D7FF]
[#87D7FF]• 744  src/sase/main/parser_artifact.py[/#87D7FF]
[#87D7FF]• 738  src/sase/macro/sase_block.py[/#87D7FF]
[#87D7FF]• 733  src/sase/agents_sync/_publication_replay_recovery_apply.py[/#87D7FF]
[#87D7FF]• 731  src/sase/axe/run_agent_exec_plan_accept.py[/#87D7FF]
[#87D7FF]• 722  src/sase/main/repo_handler_common.py[/#87D7FF]
[#87D7FF]• 719  src/sase/core/wait_dependency_resolution/_index_candidate_queries.py[/#87D7FF]
[#87D7FF]• 714  src/sase/bead/_sync_git.py[/#87D7FF]
[dim #A8A8A8]…and 32 more[/dim #A8A8A8]

[dim #A8A8A8]2 scan roots · limits 1,000 / 850 / 700 · floor 700 · worst-first[/dim #A8A8A8]]])
%model:@medium
%auto
%queue(capacity=5)
#gh:gh_sase-org__sase Can you help me split the `src/sase/bead/attachments/task_import.py` file into multiple files? Use your best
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

The dependency picture is clear, so I'll check outside consumers (the linked `sase-bob` repo) and the lint config before cutting.

All 26 definitions are AST-identical to the original (modulo renames), with no private names crossing modules. Now the three lints and the affected tests, each as its own process, all at once.

All three lints pass and all 87 affected tests pass. `sase tool run check` is the last gate. Before starting it, I'll see if it has a supported way to run faster, since it must stay one recorded run.

Everything is green. I'll clean up my own scratch files and submit the final declaration.

I split `task_import.py` (752 lines) into six private modules plus a facade, and the largest resulting file is 214 lines. All the checks you asked for pass, and the commit is declared, so the host will create it after this turn.

| File in `src/sase/bead/attachments/` | Lines | Contents |
|---|---|---|
| `task_import.py` | 67 | Facade that re-exports the same 23 public names |
| `_task_import_models.py` | 45 | Source provenance and staged-attachment records |
| `_task_import_policy.py` | 130 | Audience policy decisions and recorded audience metadata |
| `_task_import_staging.py` | 186 | Temporary staging, content checks and local store ingest |
| `_task_import_placement.py` | 111 | Upload tier placement and the prepared result |
| `_task_import_mirror.py` | 133 | Mirror imports for hosts and agents |
| `_task_import_image.py` | 214 | Image-only imports |

- **Behavior:** a syntax-tree comparison showed all 26 original definitions are unchanged apart from helper renames.
- **Helper names:** helpers used by more than one module lost their `_` prefix. Two got clearer names, `resolve_effective_caller` and `resolve_source_path`, because the plain names clashed with local variables or fields. Single-module helpers stay private, and no `_private` name is imported between the new modules.
- **Tests:** three monkeypatch targets now point at the modules that own those names: `scan_cas_object` in two test files and `decide_audience` in one.

**Checks**
- `_lint-symvision`, `_lint-mypy` and `_lint-toobig` each pass when run individually.
- `sase tool run check` passes.
- The 87 task-import tests pass.
- `sase-bob` imports this module, so I also ran its two relevant test files against the split; all 141 tests pass.

`_task_import_stores.py`, next to these files, is still 617 lines. It came from an earlier split and I didn't touch it.
