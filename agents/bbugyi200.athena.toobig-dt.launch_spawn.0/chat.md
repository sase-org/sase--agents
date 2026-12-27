# Chat History - ace-run (toobig-dt.launch_spawn.0)

- **TIMESTAMP:** 2026-12-27 02:09:02 EST
- **MODEL:** claude/opus
- **AGENT:** toobig-dt.launch_spawn.0

## Prompt

%id:toobig-dt.launch_spawn.0
%clan(toobig-dt, tribe=chop, summary=[[[bold #D75FFF]◆ TOOBIG SPLIT · 1 OF 4 FILES[/bold #D75FFF]
[bold #87D7FF]MISSION[/bold #87D7FF]
[dim #D7D7FF]Decompose oversized Python modules into focused, reviewable units[/dim #D7D7FF]
[dim #D7D7FF]without changing behavior.[/dim #D7D7FF]

[bold #87D7FF]TARGETS[/bold #87D7FF]
[#87D7FF]• 748  src/sase/agent/launch_spawn.py[/#87D7FF]
[#87D7FF]• 730  src/sase/axe/run_agent_runner_bootstrap.py[/#87D7FF]
[#87D7FF]• 719  src/sase/stats/render/repos.py[/#87D7FF]
[#87D7FF]• 717  src/sase/bead/cli_detail_sections.py[/#87D7FF]

[dim #A8A8A8]2 scan roots · limits 1,000 / 850 / 700 · floor 700 · worst-first[/dim #A8A8A8]]])
%model:@medium
%auto
%queue(capacity=5)
#gh:gh_sase-org__sase Can you help me split the `src/sase/agent/launch_spawn.py` file into multiple files? Use your best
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

The env shaping is self-contained and the workspace claim is a big closure block. I'll check for static inventory tests and facade conventions before cutting.

The moved tests only needed their imports retargeted. Next I'll check that the moved code is verbatim, then format and run the required lints.

Every other function moved over verbatim; only `spawn_agent_subprocess` changed. The three lints and the affected tests don't depend on each other, so I'll run them at the same time.

`run` is a shell alias here, so I'll put the runner in a bash script. I'm also adding `test_runner_start_relaunch.py`, which covers the other caller of the facade.

I split `src/sase/agent/launch_spawn.py` (748 lines) into three files, and its public import path is unchanged. `sase tool run check` is red on three tests that already failed before the split; everything else in it passed.

| File | Lines | Contents |
|---|---|---|
| `launch_spawn.py` | 410 | Runner preparation and `spawn_agent_subprocess`; still exports all four public names |
| `_launch_spawn_env.py` | 263 | `runner_process_env` and its private environment helpers |
| `_launch_spawn_claim.py` | 167 | `workspace_claimer`, which claims the workspace (or sets up the home project) once the child process exists |

- **Behavior:** every function except `spawn_agent_subprocess` moved over verbatim. Its workspace-claim code became `workspace_claimer`, which still loads the claim functions before the child process is created, so a failed import can't leave a process behind.
- **Tests:** six test files now import the private environment helpers from `_launch_spawn_env`. The existing monkeypatch targets still work, so none of those changed.

**Checks**
- `_lint-symvision` (after opening `sase-bob`), `_lint-mypy` and `_lint-toobig` all pass.
- In the full check, every lint stage passed, along with 71,478 tests.
- The three failures are all in `tests/core/test_disk_footprint_inventory.py`, and they fail the same way on an untouched copy of HEAD. Those tests measure this machine's real git-mirror cache because `XDG_CACHE_HOME` is set; with it unset, the whole file passes.
- That bug is already tracked as `sase-22r`, so I added this evidence there and left the tests alone.

The commit is declared, and the host will create it now that this turn is ending.
