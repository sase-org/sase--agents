# Chat History - ace-run (toobig-cz.test_agent_tribe_summary.0)

- **TIMESTAMP:** 2026-12-24 11:47:17 EST
- **MODEL:** claude/opus
- **AGENT:** toobig-cz.test_agent_tribe_summary.0

## Prompt

%id:toobig-cz.test_agent_tribe_summary.0
%clan(toobig-cz, tribe=chop, summary=[[[bold #D75FFF]◆ TOOBIG SPLIT · 1 OF 24 FILES[/bold #D75FFF]
[bold #87D7FF]MISSION[/bold #87D7FF]
[dim #D7D7FF]Decompose oversized Python modules into focused, reviewable units[/dim #D7D7FF]
[dim #D7D7FF]without changing behavior.[/dim #D7D7FF]

[bold #87D7FF]TARGETS[/bold #87D7FF]
[#87D7FF]• 769  tests/test_exercise_release.py cooled[/#87D7FF]
[#87D7FF]• 755  tests/ace/tui/visual/_ace_agents_png_snapshot_clan_fixtures.py cooled[/#87D7FF]
[#87D7FF]• 744  tests/ace/tui/models/test_agent_tribe_summary.py[/#87D7FF]
[#87D7FF]• 744  tests/test_plan_approve_cli.py[/#87D7FF]
[#87D7FF]• 743  tests/test_agent_gate_kill_guard.py[/#87D7FF]
[#87D7FF]• 742  tests/ace/tui/test_prompt_input_collection_launch.py[/#87D7FF]
[#87D7FF]• 741  tests/test_reasoning_effort_metadata_persistence.py[/#87D7FF]
[#87D7FF]• 738  tests/axe/test_session_member_successor_names.py[/#87D7FF]
[#87D7FF]• 736  tests/test_release_metrics.py[/#87D7FF]
[#87D7FF]• 734  tests/ace/tui/widgets/test_macro_completion.py[/#87D7FF]
[dim #A8A8A8]…and 14 more[/dim #A8A8A8]

[dim #A8A8A8]2 scan roots · limits 1,000 / 850 / 700 · floor 700 · worst-first[/dim #A8A8A8]]])
%model:@medium
%auto
%queue(capacity=5)
#gh:gh_sase-org__sase Can you help me split the `tests/ace/tui/models/test_agent_tribe_summary.py` file into multiple files? Use your best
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

`diff` is wrapped by a shell function here and errored, so I'll recheck the IDs with `cmp`. I'll run the three lints one at a time alongside it.

mypy and toobig pass. The symvision errors all come from pragmas that need the linked `sase-bob` checkout, in files I didn't touch. I'll open that repo and rerun.

The missing checkout was the cause, and symvision passes now. Next is the full check.

I split `tests/ace/tui/models/test_agent_tribe_summary.py` (744 lines) into three test modules and one shared helper, all under 300 lines:

| File | Lines | Contents |
|---|---|---|
| `test_agent_tribe_summary.py` | 281 | Snapshot structure, labels, attention digest and descriptions |
| `test_agent_tribe_summary_counts.py` | 298 | Lane, nested and per-status counts |
| `test_agent_tribe_summary_status.py` | 150 | Status rollups for failed, monitored and hijacked agents |
| `_agent_tribe_summary_helpers.py` | 48 | `make_agent` and `NOW`, used by all three |

- **Behavior:** the same 18 tests are collected as before. Every function body is identical apart from two renames, `_agent` to `make_agent` and `_NOW` to `NOW`.
- **Private names:** helpers with a single user (`_mixed_roots`, `_settled_failed_monitor`, `_research_clan`) stay private in that module. No `_`-prefixed name is imported between the new files.
- **Existing private import:** the original test already imported `_tribe_panel_identity` from the production module. I left that as it was.
- **Monkeypatching:** the `tribe_display` patch targets are unchanged.

**Checks:** `_lint-mypy`, `_lint-toobig` and `sase tool run check` all pass. `_lint-symvision` failed at first because the linked `sase-bob` checkout was missing, and it passed once I opened that repo.

The commit is declared, and the host will create it after this turn ends.
