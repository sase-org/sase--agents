# Chat History - ace-run (toobig-el.cli_work_task.0)

- **TIMESTAMP:** 2026-12-31 23:53:26 EST
- **MODEL:** claude/opus
- **AGENT:** toobig-el.cli_work_task.0

## Prompt

%id:toobig-el.cli_work_task.0
%clan(toobig-el, tribe=chop, summary=[[[bold #D75FFF]◆ TOOBIG SPLIT · 1 OF 23 FILES[/bold #D75FFF]
[bold #87D7FF]MISSION[/bold #87D7FF]
[dim #D7D7FF]Decompose oversized Python modules into focused, reviewable units[/dim #D7D7FF]
[dim #D7D7FF]without changing behavior.[/dim #D7D7FF]

[bold #87D7FF]TARGETS[/bold #87D7FF]
[bold #FFAF5F]◆ 892  src/sase/bead/cli_work_task.py[/bold #FFAF5F]
[#87D7FF]• 782  src/sase/ace/tui/modals/approve_options_modal.py[/#87D7FF]
[#87D7FF]• 765  src/sase/sdd/_artifact_link_event_store.py cooled[/#87D7FF]
[#87D7FF]• 734  src/sase/memory/agents_view.py cooled[/#87D7FF]
[#87D7FF]• 720  src/sase/ace/tui/modals/project_management_rendering.py cooled[/#87D7FF]
[#87D7FF]• 709  src/sase/bead/epic_launch.py cooled[/#87D7FF]
[#87D7FF]• 708  src/sase/main/_reboot_terminal.py cooled[/#87D7FF]
[#87D7FF]• 705  src/sase/ace/tui/memory_panel_catalog.py cooled[/#87D7FF]
[#87D7FF]• 705  src/sase/sdd/_artifact_link_outbox_io.py cooled[/#87D7FF]
[#87D7FF]• 819  tests/ace/tui/visual/test_ace_png_snapshots_agents.py[/#87D7FF]
[dim #A8A8A8]…and 13 more[/dim #A8A8A8]

[dim #A8A8A8]2 scan roots · limits 1,000 / 850 / 700 · floor 700 · worst-first[/dim #A8A8A8]]])
%model:@medium
%auto
%queue(capacity=20)
#gh:gh_sase-org__sase Can you help me split the `src/sase/bead/cli_work_task.py` file into multiple files? Use your best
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

Worker capacity is granted. That formatting failure was only zsh not splitting the file list.

I split `cli_work_task.py` (895 lines) into four files, all under 500 lines. `sase tool run check` passes.

| File | Lines | What it holds |
|---|---|---|
| `cli_work_task.py` | 479 | `launch_task_bead_work`: checks the bead, previews and confirms, then cleans up earlier agents |
| `_cli_work_task_launch.py` | 383 | Claims the bead, publishes the checkpoint, starts the agents, and rolls back on failure |
| `_cli_work_task_prompt.py` | 218 | Finds the macro, checkout and swarm, and renders the prompt |
| `_cli_work_task_types.py` | 61 | `TaskWorkResult`, `TaskBeadWorkError`, `TaskLaunchState` and the shared `not_started` helper |

- **Imports:** the original public names still import from `sase.bead.cli_work_task`. No `_`-prefixed name is imported between the new modules.
- **Function breakup:** `launch_task_bead_work` was about 635 lines on its own, so I had to break up the function as well as move helpers. The order of steps, the messages and the rollback points are meant to be unchanged.
- **Tests:** I pointed the monkeypatches at whichever module now uses each helper. The assertions didn't change.

**Lints and tests**
- **`_lint-symvision`:** passes, after I opened the missing `sase-bob` checkout.
- **`_lint-mypy`:** passes.
- **`_lint-toobig`:** still exits with an error because `tests/ace/tui/widgets/test_agent_queue_field.py` is 1,012 lines, over the 1,000 limit. It was already that long and the split didn't touch it, so I left it alone. None of the files I changed are flagged.
- **Bead tests:** 4,440 passed and 4 were skipped.

The commit is declared, and the host will make it now that this turn is ending.
