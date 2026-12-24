# Chat History - ace-run (toobig-cm.launch.0)

- **TIMESTAMP:** 2026-12-23 19:39:10 EST
- **MODEL:** claude/opus
- **AGENT:** toobig-cm.launch.0

## Prompt

%id:toobig-cm.launch.0
%clan(toobig-cm, tribe=chop, summary=[[[bold #D75FFF]◆ TOOBIG SPLIT · 1 OF 36 FILES[/bold #D75FFF]
[bold #87D7FF]MISSION[/bold #87D7FF]
[dim #D7D7FF]Decompose oversized Python modules into focused, reviewable units[/dim #D7D7FF]
[dim #D7D7FF]without changing behavior.[/dim #D7D7FF]

[bold #87D7FF]TARGETS[/bold #87D7FF]
[#87D7FF]• 719  …/core/wait_dependency_resolution/_index_candidate_queries.py cooled[/#87D7FF]
[#87D7FF]• 705  src/sase/scripts/_chop_wait_checks_terminal.py cooled[/#87D7FF]
[#87D7FF]• 701  src/sase/main/query_handler/_launch.py[/#87D7FF]
[#87D7FF]• 843  tests/ace/tui/test_event_handlers_auto_refresh_debounce_tokens.py[/#87D7FF]
[#87D7FF]• 841  tests/test_host_completion_gates.py[/#87D7FF]
[#87D7FF]• 837  tests/test_stranded_collector.py[/#87D7FF]
[#87D7FF]• 827  tests/dev_update/test_prebuild.py[/#87D7FF]
[#87D7FF]• 810  tests/agents_sync/test_git_sync.py[/#87D7FF]
[#87D7FF]• 803  tests/ace/tui/test_statistics_pane_loading.py[/#87D7FF]
[#87D7FF]• 802  tests/test_bead/test_cli_work_task.py[/#87D7FF]
[dim #A8A8A8]…and 26 more[/dim #A8A8A8]

[dim #A8A8A8]2 scan roots · limits 1,000 / 850 / 700 · floor 700 · worst-first[/dim #A8A8A8]]])
%model:@medium
%auto
%queue(capacity=5)
#gh:gh_sase-org__sase Can you help me split the `src/sase/main/query_handler/_launch.py` file into multiple files? Use your best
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

Most of the bulk is `_launch_query` itself, so I'll leave that body alone and move the cohesive groups around it into sibling private modules.

Every file is now under 500 lines. Next I'll prove the moved bodies match the originals, then set up the venv, format, and run the affected tests and lints.

All 501 related tests pass, and mypy and toobig are clean. The symvision errors are all about the missing `sase-bob` checkout, so I'll open it and rerun that lint.

Symvision passes now that the checkout is open. The full check typically takes about 32 minutes, so I'll look for a supported way to run it in parallel before starting it.

The check will escalate to the full suite because the core build changed. I'll check how the worker setting is governed, so I only go as wide as the host allows.

The full check passed in about 10.5 minutes with every stage green. I'll remove my temporary scripts and submit the final declaration.

I split `_launch.py` (701 lines) into six files. The largest is now 459 lines, and `sase tool run check` passes, including the full test suite. I've submitted the commit declaration, and the host will commit once this turn ends.

All files are in `src/sase/main/query_handler/`:

| File | Lines | What it holds |
|---|---|---|
| `_launch.py` | 459 | the launch flow: `launch_query`, the code-swap lock handoff, and the main launch body |
| `_launch_history.py` | 85 | what prompt history records for a launch (origin and text) |
| `_launch_vcs_mru.py` | 78 | recording recently used VCS macros |
| `_launch_direct_typed.py` | 75 | the direct typed launch path (`%if` / `%proc`) |
| `_launch_hold_confirm.py` | 47 | the broad `%hold` confirmation prompt |
| `_launch_results.py` | 11 | reporting failed launches |

- **Behavior:** I compared the code before and after. Apart from renamed helpers, every moved function is identical. The only edit to the main launch body is that two history-origin calls became one, `sase_run_history_origin`, so both underlying helpers could stay private.
- **Imports:** `_launch` still exports `launch_query`, `MONITOR_ID_ENV` and `TOOL_RUN_ID_ENV`. No `_`-prefixed name is imported across the new modules. Six helpers lost their underscore because another module now uses them.
- **Tests:** existing monkeypatch targets on `_launch` still work. Four test files now import helpers from the modules that own them.
- **Lints:** `_lint-symvision`, `_lint-mypy` and `_lint-toobig` each pass on their own. Symvision first failed because the `sase-bob` checkout was missing, and passed once I opened it.

Most of `_launch.py` is still the roughly 330-line `_launch_query` function. I left it whole because breaking it up would mean restructuring the logic, not just moving code.
