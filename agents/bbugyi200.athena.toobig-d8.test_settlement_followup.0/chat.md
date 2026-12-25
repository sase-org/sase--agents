# Chat History - ace-run (toobig-d8.test_settlement_followup.0)

- **TIMESTAMP:** 2026-12-24 20:54:55 EST
- **MODEL:** codex/gpt-6-luna
- **AGENT:** toobig-d8.test_settlement_followup.0

## Prompt

%id:toobig-d8.test_settlement_followup.0
%clan(toobig-d8, tribe=chop, summary=[[[bold #D75FFF]◆ TOOBIG SPLIT · 1 OF 22 FILES[/bold #D75FFF]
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
[#87D7FF]• 736  tests/test_release_metrics.py cooled[/#87D7FF]
[#87D7FF]• 734  tests/ace/tui/widgets/test_macro_completion.py cooled[/#87D7FF]
[#87D7FF]• 734  tests/gate_turn/test_settlement_followup.py[/#87D7FF]
[#87D7FF]• 729  tests/main/test_artifact_cli_resolve.py[/#87D7FF]
[dim #A8A8A8]…and 12 more[/dim #A8A8A8]

[dim #A8A8A8]2 scan roots · limits 1,000 / 850 / 700 · floor 700 · worst-first[/dim #A8A8A8]]])
%model:@medium
%auto
%queue(capacity=5)
#gh:gh_sase-org__sase Can you help me split the `tests/gate_turn/test_settlement_followup.py` file into multiple files? Use your best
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

I’ll map the test file’s sections and imports first, then split by coherent responsibilities while keeping the old import path as a facade. I’ll also check the project’s lint guidance before editing and run each required lint plus `sase tool run check` afterward.

The file has 17 settlement tests. I’m splitting them into three private case modules by responsibility (ordering/terminal settlement, plan launch wiring, and recovery/creator-live behavior); the original `test_settlement_followup.py` will re-export the same test names so pytest node IDs and existing imports stay stable. Shared helpers will live in a private helper module under public helper names, and single-use helpers will stay local.

The split is in place and all five edited/new files are under 500 lines. The facade still exposes `sandbox_home` and the same 17 test functions; monkeypatch targets remain unchanged. Formatting and `git diff --check` are clean. I’m moving on to the three requested lints, then the wrapped check.

`_lint-symvision` finished with five existing external-reference errors in `src/sase/agent/bead_binding.py` and `src/sase/bead/approved_launch.py`; it did not report that `sase-bob` was missing. I’m checking the Symvision guidance and linked checkout presence before deciding whether its failure is actionable for this split.

The three lints are green after opening the absent linked `sase-bob` checkout: Symvision passed on rerun, mypy passed, and toobig passed. I’m preparing the required `sase tool run check` now; it is the only remaining verification step.

`check` has cleared formatting, keep-sorted, Ruff, and mypy so far. It’s still running through the remaining gates; I’m waiting for its final result.

The wrapped check has also passed Symvision and the docs contract stage. SASE validation is underway; the command is still active.

SASE validation and committed-plan checks have passed. The check is quiet between stages now, likely on its scoped test lane; I’m continuing to wait for the recorded exit status.

The wrapped check completed successfully, including its scoped test lane (`3m 3s`; ToolRun overall `519101ms`). I also confirmed the facade re-exports exactly the original 17 test functions, with no missing or extra names, and the new files range from 28 to 262 lines. I’m checking the required SASE finalization context now.

Split the settlement followup tests into three focused case modules and kept the original module as a facade. It re-exports the original 17 test functions and `sandbox_home`; each new file is under 500 lines.

Verification passed: `_lint-symvision` (after opening the missing `sase-bob` checkout), `_lint-mypy`, `_lint-toobig`, and `sase tool run check`. The final declaration was accepted.
