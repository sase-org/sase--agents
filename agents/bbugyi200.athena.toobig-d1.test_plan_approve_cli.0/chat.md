# Chat History - ace-run (toobig-d1.test_plan_approve_cli.0)

- **TIMESTAMP:** 2026-12-24 16:04:58 EST
- **MODEL:** claude/opus
- **AGENT:** toobig-d1.test_plan_approve_cli.0

## Prompt

%id:toobig-d1.test_plan_approve_cli.0
%clan(toobig-d1, tribe=chop, summary=[[[bold #D75FFF]◆ TOOBIG SPLIT · 1 OF 22 FILES[/bold #D75FFF]
[bold #87D7FF]MISSION[/bold #87D7FF]
[dim #D7D7FF]Decompose oversized Python modules into focused, reviewable units[/dim #D7D7FF]
[dim #D7D7FF]without changing behavior.[/dim #D7D7FF]

[bold #87D7FF]TARGETS[/bold #87D7FF]
[#87D7FF]• 769  tests/test_bead_stop_runners.py cooled[/#87D7FF]
[#87D7FF]• 744  tests/test_plan_approve_cli.py[/#87D7FF]
[#87D7FF]• 743  tests/test_agent_gate_kill_guard.py[/#87D7FF]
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
#gh:gh_sase-org__sase Can you help me split the `tests/test_plan_approve_cli.py` file into multiple files? Use your best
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

Next I'll check that the test IDs and bodies match the original, that the marker still selects them all, and run the three lints.

Symvision passes now that the linked checkout is there. Last step is the full check. Changing `tests/conftest.py` will probably widen the test selection, so I'm giving it a long timeout.

I split `tests/test_plan_approve_cli.py` (744 lines) into four test modules and one shared helper module, the largest being 263 lines. All 24 tests pass, with the same names as before, and the test bodies differ only in the helper names they call.

| File | Lines | Contents |
|---|---|---|
| `tests/test_plan_approve_cli.py` | 263 | The response an approval writes: fields, metadata, archiving and conflicts |
| `tests/test_plan_approve_cli_epic.py` | 211 | Epic and legend guards, monitor launch, and retry after a failed gate |
| `tests/test_plan_approve_cli_command.py` | 177 | Command output, exit codes and the tmux prefix |
| `tests/test_plan_approve_cli_selector.py` | 73 | Approving without a selector |
| `tests/_plan_approve_cli_helpers.py` | 89 | Shared builders and the autouse live-agent fixture |

- **Helper names:** the helpers used by several modules now have public names, such as `make_response_dir`. The two used only inside the helper module stay private. No monkeypatch targets changed.
- **Marker list:** `tests/conftest.py` applies the `plan_chain_golden` marker by file path, so I added the three new test modules there. Without that, 14 tests would have silently lost the marker.

**Lints:** `_lint-symvision`, `_lint-mypy` and `_lint-toobig` all pass. Symvision first failed because the `sase-bob` checkout was missing, and passed once I opened it.

**Full check:** `sase tool run check` exits 1. It ran the full suite, with 70,601 tests passing and 3 failing, all in `tests/core/test_disk_footprint_inventory.py`. Triage marks all three as KNOWN with possible owner `sase-21i`, and its verdict is `no_new_failures`. I left them alone because this split doesn't touch that file.

The commit declaration is accepted, so the host will commit these changes now that this turn is over.
