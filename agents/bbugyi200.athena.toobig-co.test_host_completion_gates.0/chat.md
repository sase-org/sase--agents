# Chat History - ace-run (toobig-co.test_host_completion_gates.0)

- **TIMESTAMP:** 2026-12-23 21:02:19 EST
- **MODEL:** claude/opus
- **AGENT:** toobig-co.test_host_completion_gates.0

## Prompt

%id:toobig-co.test_host_completion_gates.0
%clan(toobig-co, tribe=chop, summary=[[[bold #D75FFF]◆ TOOBIG SPLIT · 1 OF 34 FILES[/bold #D75FFF]
[bold #87D7FF]MISSION[/bold #87D7FF]
[dim #D7D7FF]Decompose oversized Python modules into focused, reviewable units[/dim #D7D7FF]
[dim #D7D7FF]without changing behavior.[/dim #D7D7FF]

[bold #87D7FF]TARGETS[/bold #87D7FF]
[#87D7FF]• 719  …/core/wait_dependency_resolution/_index_candidate_queries.py cooled[/#87D7FF]
[#87D7FF]• 843  …/ace/tui/test_event_handlers_auto_refresh_debounce_tokens.py cooled[/#87D7FF]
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
#gh:gh_sase-org__sase Can you help me split the `tests/test_host_completion_gates.py` file into multiple files? Use your best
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

Next I'll add the shared `root_turn` helper, then compare the new files against the original and run the tests.

With the checkout in place, symvision passes. All that's left is the full check.

I split `tests/test_host_completion_gates.py` (841 lines) into three test files, each well under 500 lines. `sase tool run check` passes, and so do `just _lint-symvision`, `just _lint-mypy` and `just _lint-toobig` run individually.

| File | Lines | Covers |
|---|---|---|
| `tests/test_host_completion_gates.py` | 282 | Gate states: pending, settling to waiting, queued child then question, live coder, terminal outcomes |
| `tests/test_host_completion_gate_validation.py` | 328 | Conflicting or settling gate snapshots, and status-label and selection validation |
| `tests/test_host_completion_monitors.py` | 260 | Epic monitors, follow-up and prepared monitors, monitor owner liveness |

- **Shared helper:** all three files need `_root_turn`, so it is now the public `root_turn` in the existing private module `tests/_host_completion_real.py` (228 lines). No `_`-prefixed names are imported across the new files, and no facade was needed because nothing else in the repo refers to the original test module.
- **Behavior unchanged:** every test body is identical to the original apart from that rename, and the comments all carried over. Monkeypatch targets still work without changes, since they patch `sase.agent.host_completion` rather than the test module.
- **Symvision:** it failed at first because the linked `sase-bob` checkout was missing. I opened it with `sase repo open sase-bob`, and the rerun was clean.

The commit is declared, and the host will create it now that this turn is ending.
