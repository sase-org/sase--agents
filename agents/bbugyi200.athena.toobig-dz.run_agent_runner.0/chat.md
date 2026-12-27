# Chat History - ace-run (toobig-dz.run_agent_runner.0)

- **TIMESTAMP:** 2026-12-27 13:39:13 EST
- **MODEL:** claude/opus
- **AGENT:** toobig-dz.run_agent_runner.0

## Prompt

%id:toobig-dz.run_agent_runner.0
%clan(toobig-dz, tribe=chop, summary=[[[bold #D75FFF]◆ TOOBIG SPLIT · 1 OF 2 FILES[/bold #D75FFF]
[bold #87D7FF]MISSION[/bold #87D7FF]
[dim #D7D7FF]Decompose oversized Python modules into focused, reviewable units[/dim #D7D7FF]
[dim #D7D7FF]without changing behavior.[/dim #D7D7FF]

[bold #87D7FF]TARGETS[/bold #87D7FF]
[#87D7FF]• 703  src/sase/axe/run_agent_runner.py[/#87D7FF]
[#87D7FF]• 703  tests/test_axe_default_chop_triggers.py[/#87D7FF]

[dim #A8A8A8]2 scan roots · limits 1,000 / 850 / 700 · floor 700 · worst-first[/dim #A8A8A8]]])
%model:@medium
%auto
%queue(capacity=5)
#gh:gh_sase-org__sase Can you help me split the `src/sase/axe/run_agent_runner.py` file into multiple files? Use your best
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

Symvision passes now that `sase-bob` is checked out. Next I'm running all the affected test files across 12 workers, which this 64-core machine has CPU and memory to spare for, with ruff alongside.

All 687 affected tests pass, and ruff is clean. Before running the final `check`, I'm looking for a supported way to run its stages or tests in parallel.

The updated `sase-core` build makes `check` run the full suite, and it sets its own worker count to protect the machine. I'll run it that way, with the quick line-count lint alongside.

I split `src/sase/axe/run_agent_runner.py` (703 lines) into three files, all under 500 lines, with no change in behavior. All three lints and `sase tool run check` pass; `check` ran the full test suite. The host will commit the change after this turn ends.

| File | Lines | What it holds |
|---|---|---|
| `run_agent_runner.py` | 429 | `main()`, process setup, failure and kill recording, shutdown |
| `_run_agent_runner_admission.py` (new) | 215 | dependency waits, code refresh, repeat-stop detection, runner-slot queueing |
| `_run_agent_runner_killed_wait.py` (new) | 98 | cleanup when a lean waiter comes back killed |

- **Imports:** `run_agent_runner` keeps its path and still works as the launched script. It imports one public function from each new module, `admit_bootstrapped_agent` and `restore_killed_lean_wait_state`. No `_`-prefixed names cross between the modules, and there are no re-exports.
- **Moved code:** every moved function body is identical to the original except `admit_bootstrapped_agent` (formerly `_run_bootstrapped_agent`). It now receives the startup code identity as an argument, so the runner still captures that at the same point during startup.
- **Tests:** I pointed test patches at the modules that now use each name, and updated the marker-mutation audit entry for the moved cleanup function. No assertions changed.
- **Docs in code:** I updated the docstrings in `run_agent_runner.py` and `run_agent_runner_bootstrap.py` that described where admission control lives.

`_lint-symvision` failed at first because of the missing `sase-bob` checkout, and passed once I opened it.
