# Chat History - ace-run (toobig-d6.test_release_metrics.0)

- **TIMESTAMP:** 2026-12-24 19:54:59 EST
- **MODEL:** grok/grok-4.6
- **AGENT:** toobig-d6.test_release_metrics.0

## Prompt

%id:toobig-d6.test_release_metrics.0
%clan(toobig-d6, tribe=chop, summary=[[[bold #D75FFF]◆ TOOBIG SPLIT · 1 OF 22 FILES[/bold #D75FFF]
[bold #87D7FF]MISSION[/bold #87D7FF]
[dim #D7D7FF]Decompose oversized Python modules into focused, reviewable units[/dim #D7D7FF]
[dim #D7D7FF]without changing behavior.[/dim #D7D7FF]

[bold #87D7FF]TARGETS[/bold #87D7FF]
[#87D7FF]• 769  tests/test_bead_stop_runners.py cooled[/#87D7FF]
[#87D7FF]• 744  tests/test_plan_approve_cli.py cooled[/#87D7FF]
[#87D7FF]• 743  tests/test_agent_gate_kill_guard.py cooled[/#87D7FF]
[#87D7FF]• 742  tests/ace/tui/test_prompt_input_collection_launch.py cooled[/#87D7FF]
[#87D7FF]• 741  tests/test_reasoning_effort_metadata_persistence.py cooled[/#87D7FF]
[#87D7FF]• 738  tests/axe/test_session_member_successor_names.py cooled[/#87D7FF]
[#87D7FF]• 736  tests/test_release_metrics.py[/#87D7FF]
[#87D7FF]• 734  tests/ace/tui/widgets/test_macro_completion.py[/#87D7FF]
[#87D7FF]• 734  tests/gate_turn/test_settlement_followup.py[/#87D7FF]
[#87D7FF]• 729  tests/main/test_artifact_cli_resolve.py[/#87D7FF]
[dim #A8A8A8]…and 12 more[/dim #A8A8A8]

[dim #A8A8A8]2 scan roots · limits 1,000 / 850 / 700 · floor 700 · worst-first[/dim #A8A8A8]]])
%model:@medium
%auto
%queue(capacity=5)
#gh:gh_sase-org__sase Can you help me split the `tests/test_release_metrics.py` file into multiple files? Use your best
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

I'll start by reading the split rules, the test file, and the memory notes that govern this work.

The test file is large; I'll load the rest of it and the lint/toobig notes in parallel.

I'll read the rest of the test file and look at how similar test modules were split.

I'll inspect a recent test-file split and the toobig lint rules so the new layout matches repo conventions.

I'll split by domain: a private helper module, focused test modules, and a facade that keeps the original public import path.

I missed the `pytest` import in the history module; I'll add it and finish the remaining files.

I'll move `__test__ = False` below the imports so ruff E402 stays clean, then format and lint.

I'll group same-module imports to match the rest of the test facades, then format.

I'll rename the fixture to `metrics_fixture` so it no longer clashes with the `metrics` test parameter.

Format is clean. Next I’ll run the three requested lints and the split tests.

Tests, mypy, and toobig passed. Waiting on Symvision.

Symvision failed on sase-bob URI pragmas. I'll check whether that linked checkout is present.

The linked `sase-bob` checkout is missing in this workspace. I'll open it and rerun Symvision.

The three lints are green. I'll run `sase tool run check` next.

Pyscripts reports `_release_metrics.py` as unused. I'll find how that reference is supposed to be detected.

Pyscripts only sees tracked files, so I’ll put a `_release_metrics.py` reference back in the facade.

Check passed. I'll collect the finalizer context and submit the declaration.

Split `tests/test_release_metrics.py` into focused modules, each well under 500 lines. The original import path still works as a facade.

**Layout**
- `tests/test_release_metrics.py` — facade; re-exports public names only (`ROOT`, `SCRIPT`, `TOOLS_DIR`, `metrics`, and every `test_*`)
- `tests/_release_metrics_helpers.py` — shared `metrics_fixture` and `inventory()` (public names in a private module)
- `tests/test_release_metrics_green.py` — N1 / release-green assessment
- `tests/test_release_metrics_figures.py` — known fixture figures and empty-sample rendering
- `tests/test_release_metrics_core_lag.py` — core-lag window
- `tests/test_release_metrics_history.py` — PyPI/git/job/tag readers and tool paths
- `tests/test_release_metrics_inventory.py` — inventory projection and fail-closed loads

Single-module helpers (`_run`, `_time`, `_write_bytes`, and the full-CI job builders) stayed private in the file that uses them. Monkeypatches still target `metrics.ensure_core` and `metrics.time.sleep` on the loaded tool module.

**Verification**
- 24 tests passed (same count as before; the facade is not collected twice)
- `just _lint-symvision` (after `sase repo open sase-bob`), `just _lint-mypy`, and `just _lint-toobig` all passed
- `sase tool run check` passed (`cd9a6a790d520a4f74bf14f627590294`)
