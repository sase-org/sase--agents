# Chat History - ace-run (toobig-c7.sase_chop_epic_rearm.0)

- **TIMESTAMP:** 2026-12-22 16:31:58 EST
- **MODEL:** claude/opus
- **AGENT:** toobig-c7.sase_chop_epic_rearm.0

## Prompt

%id:toobig-c7.sase_chop_epic_rearm.0
%clan(toobig-c7, tribe=chop, summary=[[[bold #D75FFF]◆ TOOBIG SPLIT · 1 OF 42 FILES[/bold #D75FFF]
[bold #87D7FF]MISSION[/bold #87D7FF]
[dim #D7D7FF]Decompose oversized Python modules into focused, reviewable units[/dim #D7D7FF]
[dim #D7D7FF]without changing behavior.[/dim #D7D7FF]

[bold #87D7FF]TARGETS[/bold #87D7FF]
[bold #FFAF5F]◆ 965  src/sase/ace/tui/modals/statistics_pane_rendering.py cooled[/bold #FFAF5F]
[#87D7FF]• 752  src/sase/bead/attachments/task_import.py cooled[/#87D7FF]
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
#gh:gh_sase-org__sase Can you help me split the `src/sase/scripts/sase_chop_epic_rearm.py` file into multiple files? Use your best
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

The split is written. Next I'll check the moved bodies against the original AST, then format and run the lints one at a time.

The `sase-bob` checkout is missing, which is the case you described. I'll open it and rerun symvision.

`sase tool run check` passed every stage. Next I'll remove my scratch files and get the finalizer context.

I split `sase_chop_epic_rearm.py` (746 lines) into an entry point and four private modules, the largest of them 309 lines. All three lints and `sase tool run check` pass. The commit is declared, and the host makes it after this turn ends.

| File in `src/sase/scripts/` | Lines | Holds |
|---|---|---|
| `sase_chop_epic_rearm.py` | 198 | Entry point: the job registration, `main`, the pass sequence, locking and the summary |
| `_epic_rearm_evaluate.py` | 309 | Choosing which epics to evaluate, acting on each verdict, and crash and live-owner notices |
| `_epic_rearm_pass.py` | 176 | `PassCounts`, `RearmPass` and the `SETTLED_*` constants |
| `_epic_rearm_submit.py` | 96 | Submitting a re-arm, deferrals and the activation lookup |
| `_epic_rearm_outcomes.py` | 50 | The three helpers that both evaluation and submission use |

- **Behavior:** I compared every moved function, class and constant with the original by syntax tree. Only the renames differ, such as `_submit` to `submit_epic`.
- **Imports:** `CHOP_NAME`, `main` and the `SETTLED_*` constants still import from the original path. No `_`-prefixed name is imported between the new modules; helpers with a single user stayed private in that module.
- **Tests:** I pointed the monkeypatches in the shared test helper and two test files at the modules that now own those names. No test assertions changed.
- **Lint:** `_lint-symvision` failed at first because the `sase-bob` checkout was missing. It passed after I opened that checkout, and I changed nothing in it.
