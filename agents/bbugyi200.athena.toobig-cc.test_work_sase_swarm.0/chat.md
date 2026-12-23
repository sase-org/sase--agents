# Chat History - ace-run (toobig-cc.test_work_sase_swarm.0)

- **TIMESTAMP:** 2026-12-22 19:08:27 EST
- **MODEL:** claude/opus
- **AGENT:** toobig-cc.test_work_sase_swarm.0

## Prompt

%id:toobig-cc.test_work_sase_swarm.0
%clan(toobig-cc, tribe=chop, summary=[[[bold #D75FFF]◆ TOOBIG SPLIT · 1 OF 40 FILES[/bold #D75FFF]
[bold #87D7FF]MISSION[/bold #87D7FF]
[dim #D7D7FF]Decompose oversized Python modules into focused, reviewable units[/dim #D7D7FF]
[dim #D7D7FF]without changing behavior.[/dim #D7D7FF]

[bold #87D7FF]TARGETS[/bold #87D7FF]
[bold #FFAF5F]◆ 875  tests/test_bead/test_work_sase_swarm.py[/bold #FFAF5F]
[#87D7FF]• 722  src/sase/main/repo_handler_common.py[/#87D7FF]
[#87D7FF]• 719  src/sase/core/wait_dependency_resolution/_index_candidate_queries.py[/#87D7FF]
[#87D7FF]• 714  src/sase/bead/_sync_git.py[/#87D7FF]
[#87D7FF]• 713  src/sase/llm_provider/usage/_facade.py[/#87D7FF]
[#87D7FF]• 711  src/sase/ace/tui/models/_agent_clan.py[/#87D7FF]
[#87D7FF]• 709  src/sase/ace/tui/widgets/_agent_list_render_cache.py[/#87D7FF]
[#87D7FF]• 709  src/sase/snippet/catalog.py[/#87D7FF]
[#87D7FF]• 707  src/sase/main/_repo_init_sidecars.py[/#87D7FF]
[#87D7FF]• 705  src/sase/scripts/_chop_wait_checks_terminal.py[/#87D7FF]
[dim #A8A8A8]…and 30 more[/dim #A8A8A8]

[dim #A8A8A8]2 scan roots · limits 1,000 / 850 / 700 · floor 700 · worst-first[/dim #A8A8A8]]])
%model:@medium
%auto
%queue(capacity=5)
#gh:gh_sase-org__sase Can you help me split the `tests/test_bead/test_work_sase_swarm.py` file into multiple files? Use your best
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

Mypy and toobig pass, and the test IDs match. Symvision fails on references to the linked `sase-bob` checkout, so I'm refreshing that and rerunning.

All three lints pass now. The missing `sase-bob` checkout was the only cause. Running the full check.

Full check passes. Submitting the final declaration.

I split `tests/test_bead/test_work_sase_swarm.py` (875 lines) into three test files and one shared helper, all under 500 lines. The same 61 tests are collected and pass, both together and with each file run on its own.

| File | Lines | Contents |
|---|---|---|
| `test_work_sase_swarm.py` | 385 | Compiling swarm blocks, and rejecting conflicting or malformed ones (49 tests) |
| `test_work_sase_swarm_cli.py` | 144 | CLI dry run, partial relaunch, rollback and refusal (3 tests) |
| `test_work_sase_swarm_planner.py` | 220 | Swarms whose planner owns the task bead (9 tests) |
| `_work_sase_swarm_helpers.py` | 200 | Swarm template, builders and fixtures used by more than one of the files above |

- **Naming:** helpers shared across files now have public names, such as `swarm_macro`, `swarm_task` and `compile_swarm`. Helpers used in only one file stay `_`-prefixed there, and no `_` name is imported across the new files.
- **Fixtures:** `install_swarm` and `swarm_cli` keep their names in the tests. Each file imports them from the helper with a `# noqa: F401`, as other tests in the repo do.
- **Monkeypatch targets:** these are unchanged.

`_lint-symvision`, `_lint-mypy`, `_lint-toobig` and `sase tool run check` all pass. Symvision failed at first because the linked `sase-bob` checkout was missing, and passed once I opened it.

The commit is declared, and the host will create it now that this turn is ending.
