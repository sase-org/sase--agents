# Chat History - ace-run (toobig-d3.test_prompt_input_collection_launch.0)

- **TIMESTAMP:** 2026-12-24 18:02:55 EST
- **MODEL:** claude/opus
- **AGENT:** toobig-d3.test_prompt_input_collection_launch.0

## Prompt

%id:toobig-d3.test_prompt_input_collection_launch.0
%clan(toobig-d3, tribe=chop, summary=[[[bold #D75FFF]◆ TOOBIG SPLIT · 1 OF 22 FILES[/bold #D75FFF]
[bold #87D7FF]MISSION[/bold #87D7FF]
[dim #D7D7FF]Decompose oversized Python modules into focused, reviewable units[/dim #D7D7FF]
[dim #D7D7FF]without changing behavior.[/dim #D7D7FF]

[bold #87D7FF]TARGETS[/bold #87D7FF]
[#87D7FF]• 769  tests/test_bead_stop_runners.py cooled[/#87D7FF]
[#87D7FF]• 744  tests/test_plan_approve_cli.py cooled[/#87D7FF]
[#87D7FF]• 743  tests/test_agent_gate_kill_guard.py cooled[/#87D7FF]
[#87D7FF]• 742  tests/ace/tui/test_prompt_input_collection_launch.py[/#87D7FF]
[#87D7FF]• 741  tests/test_reasoning_effort_metadata_persistence.py[/#87D7FF]
[#87D7FF]• 738  tests/axe/test_session_member_successor_names.py[/#87D7FF]
[#87D7FF]• 736  tests/test_release_metrics.py[/#87D7FF]
[#87D7FF]• 734  tests/ace/tui/widgets/test_macro_completion.py[/#87D7FF]
[#87D7FF]• 734  tests/gate_turn/test_settlement_followup.py[/#87D7FF]
[#87D7FF]• 729  tests/main/test_artifact_cli_resolve.py[/#87D7FF]
[dim #A8A8A8]…and 12 more[/dim #A8A8A8]

[dim #A8A8A8]2 scan roots · limits 1,000 / 850 / 700 · floor 700 · worst-first[/dim #A8A8A8]]])
%model:@medium
%auto
%queue(capacity=5)
#gh:gh_sase-org__sase Can you help me split the `tests/ace/tui/test_prompt_input_collection_launch.py` file into multiple files? Use your best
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

The file has three clear concerns: declared inputs, raw placeholders, and selected-pane origins. Next I'll check repo precedent for shared fixtures and how widely `_FakeApp` is used.

Baseline is 33 passing tests. Now I'll do the split by line ranges, so the test bodies move verbatim.

The `sase-bob` checkout was simply missing. With it open, symvision passes, so all three lints are green. Next is the full check.

I split `tests/ace/tui/test_prompt_input_collection_launch.py` (742 lines) into three test modules and a small shared helper, all well under 500 lines. All 33 tests still run under the same names and pass. The only change inside the tests is that two shared constants lost their leading underscore.

| File (in `tests/ace/tui/`) | Lines | Covers |
|---|---|---|
| `test_prompt_input_collection_launch.py` | 229 | Direct launches, declared inputs, and the prompt context left after a cancel or error |
| `test_prompt_input_collection_launch_placeholders.py` | 175 | Raw `<placeholder>` tags and the setting that turns their collection off |
| `test_prompt_input_collection_launch_origins.py` | 372 | Prompts submitted from a prompt bar's panes, including relaunches |
| `_prompt_input_collection_launch_helpers.py` | 29 | The two sample prompts and the fixture that keeps tests from touching `~/.sase` |

- **Fixture:** its function is now `record_placeholder_texts_fixture`, but tests still request it as `recorded_placeholder_texts`. Nothing else in the repo imported the old name.
- **Private names:** no `_`-prefixed name is imported between the new modules. All three test modules still import `_FakeApp` from the existing `_agent_launch_helpers.py`, as the original did. I left that name alone because many other test files use it.

**Checks**
- **Lints:** `_lint-symvision`, `_lint-mypy` and `_lint-toobig` all pass. Symvision first failed because the `sase-bob` checkout was missing, and passed once I opened it.
- **Full check:** `sase tool run check` exited 1. It ran the full suite, with 70,683 tests passing and 3 failing, all in `tests/core/test_disk_footprint_inventory.py`. Triage marked all three as already known (possible owner `sase-21i`) and found no new failures. This split doesn't touch that code, so I left them alone.

The commit is declared, and the host will create it now that this turn is ending.
