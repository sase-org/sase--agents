# Chat History - ace-run (toobig-dr.test_agent_compact_row_adapters.0)

- **TIMESTAMP:** 2026-12-26 11:56:42 EST
- **MODEL:** claude/opus
- **AGENT:** toobig-dr.test_agent_compact_row_adapters.0

## Prompt

%id:toobig-dr.test_agent_compact_row_adapters.0
%clan(toobig-dr, tribe=chop, summary=[[[bold #D75FFF]◆ TOOBIG SPLIT · 1 OF 1 FILE[/bold #D75FFF]
[bold #87D7FF]MISSION[/bold #87D7FF]
[dim #D7D7FF]Decompose oversized Python modules into focused, reviewable units[/dim #D7D7FF]
[dim #D7D7FF]without changing behavior.[/dim #D7D7FF]

[bold #87D7FF]TARGETS[/bold #87D7FF]
[#87D7FF]• 750  tests/test_agent_compact_row_adapters.py cooled[/#87D7FF]

[dim #A8A8A8]2 scan roots · limits 1,000 / 850 / 700 · floor 700 · worst-first[/dim #A8A8A8]]])
%model:@medium
%auto
%queue(capacity=5)
#gh:gh_sase-org__sase Can you help me split the `tests/test_agent_compact_row_adapters.py` file into multiple files? Use your best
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

The plan is to put shared builders in the existing private helper module and split the tests by theme. First I'm checking for duplicated helpers in the sibling modules, and the lint configuration.

The venv has no Rust extension, so there's no usable baseline yet. I'll sync the environment first, then capture one.

Baseline is 23 passing tests. Now I'll do the split by slicing exact line ranges, so the test bodies move verbatim.

The failures reproduce in isolation, so they aren't load flakes. Next I'll run the same file on an exported clean `HEAD`, and look for the cause and any bead that already owns it.

The defect matches exactly, down to the same 3 tests. I'll add this reproduction to `sase-22r`, delete the `HEAD` export I made, and get the final context.

The `ls` alias error skipped the cleanup, so I'll finish that and then submit the declaration.

I split `tests/test_agent_compact_row_adapters.py` (750 lines) into four test files, the largest 385 lines. `sase tool run check` still exits 1 because of 3 failures that this change didn't cause.

| File | Lines | Covers |
|---|---|---|
| `tests/test_agent_compact_row_adapters.py` | 385 | done rows (completed, failed, hijacked, no-op, row sets) |
| `tests/test_agent_compact_row_adapters_turns.py` | 223 | monitor and custom-gate turns |
| `tests/test_agent_compact_row_adapters_running.py` | 89 | home running rows |
| `tests/test_agent_compact_row_adapters_guards.py` | 96 | checks that the full-record path is never used |

- **Shared helpers:** the four builders that several files need are now public names in the existing `tests/_agent_compact_parity_helpers.py` (204 lines). I also renamed its `_assert_parity` and `_facts` to `assert_parity` and `parity_facts`, so no test module imports a private name from it. That meant small edits to `test_agent_compact_list_integration.py` and `test_agent_compact_workflow_loaders.py`.
- **Behavior:** the same 13 tests are collected, and every function and constant matches the original apart from the helper renames. Monkeypatch targets are unchanged.

**Lints and tests**
- `_lint-symvision`, `_lint-mypy` and `_lint-toobig` all pass. Symvision needed the `sase-bob` checkout opened first, as you expected.
- All 33 tests in the compact test files pass.
- In `sase tool run check`, every lint stage passed, and the test stage had 70,889 passes and 3 failures.

**The 3 failures** are all in `tests/core/test_disk_footprint_inventory.py`, and the same 3 fail on a clean copy of `HEAD`. They happen because `XDG_CACHE_HOME` is set on this machine; with it unset, all 15 tests in that file pass. This is already tracked as `sase-22r`, so I added this reproduction there. The check output suggested `sase-21i`, but that is a different bug.

The change is submitted, and SASE will commit it when this turn ends.
