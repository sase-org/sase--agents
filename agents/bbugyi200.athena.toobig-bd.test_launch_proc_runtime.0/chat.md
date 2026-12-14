# Chat History - ace-run (toobig-bd.test_launch_proc_runtime.0)

- **TIMESTAMP:** 2026-12-13 23:30:35 EST
- **MODEL:** grok/grok-4.6
- **AGENT:** toobig-bd.test_launch_proc_runtime.0

## Prompt

%id:toobig-bd.test_launch_proc_runtime.0
%clan(toobig-bd, tribe=chop, summary=[[[bold #D75FFF]◆ TOOBIG SPLIT · 1 FILE[/bold #D75FFF]
[bold #87D7FF]MISSION[/bold #87D7FF]
[dim #D7D7FF]Decompose oversized Python modules into focused, reviewable units[/dim #D7D7FF]
[dim #D7D7FF]without changing behavior.[/dim #D7D7FF]

[bold #87D7FF]TARGETS[/bold #87D7FF]
[#87D7FF]• 724  tests/test_launch_proc_runtime.py[/#87D7FF]

[dim #A8A8A8]2 scan roots · limits 1,000 / 850 / 700 lines · sequential queue[/dim #A8A8A8]]])
%model:@medium
%auto
%queue(capacity=5)
#gh:gh_sase-org__sase Can you help me split the `tests/test_launch_proc_runtime.py` file into multiple files? Use your best
judgment, but keep every resulting file at 500 lines of code or fewer.

Preserve behavior and the original module's public import path. A facade may re-export
public names, but never `_private` names. Never import a `_`-prefixed name across the
new modules. If more than one new module needs a helper, give it a public name inside an
already-private (`_`-prefixed) module; move a helper used by only one other module into
that module instead. Keep test monkeypatch targets working, or retarget the tests.

Before finishing, run `just _lint-symvision`, `just _lint-mypy`, and `just _lint-toobig`
individually. Fix every issue in a file the split touched, even if an earlier
`just check` stage is already red. Then run `sase tool run check`.

## Response

I'll split `tests/test_launch_proc_runtime.py` into modules of 500 lines or fewer, preserving behavior and public imports. First I'll read the file, the split conventions, and the lint notes that apply.

I'll read the lint notes, look at similar test splits, and inspect the file itself.

Next I’ll inspect the test file’s structure and look at how other large test modules were split.

I'll look at recent test-file splits so this one follows the same package and facade pattern.

I’ll check recent test splits and any pytest, shard-timing, or terminology references that the new layout has to keep working.

I'll split along dispatch, execution, and environment, put shared `proc_unit` in a private helpers module, and keep the original file as a public facade.

All split files are under 500 lines. Next I’ll format, then run the three lints the user asked for.

The three lints passed. I’ll run the split tests next, then `sase tool run check`.

All 17 tests passed. Next I’ll run `sase tool run check`.

`sase tool run check` is still running after 20 minutes; I’ll wait for it to finish.

Check succeeded. I’ll collect the finalizer context and submit the commit declaration.

Split `tests/test_launch_proc_runtime.py` (724 lines) into focused modules, each well under 500 lines.

**Layout**
- `tests/test_launch_proc_runtime.py` — facade that re-exports the public tests (`__test__ = False` so pytest does not collect them twice)
- `tests/test_launch_proc_runtime_dispatch.py` — hold rebind and project routing
- `tests/test_launch_proc_runtime_execution.py` — live execution and helper contracts
- `tests/test_launch_proc_runtime_environment.py` — PATH, ambient env, mixed-wait admission
- `tests/_launch_proc_runtime_helpers.py` — shared public `proc_unit` (the only helper used by more than one module)

Helpers used by a single module stayed private in that module. No `_`-prefixed names are imported across files. Monkeypatch targets still point at `sase.agent.launch_proc_runtime`.

**Verification**
- `just _lint-symvision`, `just _lint-mypy`, and `just _lint-toobig` all passed
- 17 tests in the split files passed
- `sase tool run check` succeeded (scoped tests included)
