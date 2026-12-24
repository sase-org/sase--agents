# Chat History - ace-run (toobig-d0.test_bead_stop_runners.0)

- **TIMESTAMP:** 2026-12-24 14:55:55 EST
- **MODEL:** claude/opus
- **AGENT:** toobig-d0.test_bead_stop_runners.0

## Prompt

%id:toobig-d0.test_bead_stop_runners.0
%clan(toobig-d0, tribe=chop, summary=[[[bold #D75FFF]◆ TOOBIG SPLIT · 1 OF 23 FILES[/bold #D75FFF]
[bold #87D7FF]MISSION[/bold #87D7FF]
[dim #D7D7FF]Decompose oversized Python modules into focused, reviewable units[/dim #D7D7FF]
[dim #D7D7FF]without changing behavior.[/dim #D7D7FF]

[bold #87D7FF]TARGETS[/bold #87D7FF]
[#87D7FF]• 769  tests/test_bead_stop_runners.py[/#87D7FF]
[#87D7FF]• 744  tests/ace/tui/models/test_agent_tribe_summary.py[/#87D7FF]
[#87D7FF]• 744  tests/test_plan_approve_cli.py[/#87D7FF]
[#87D7FF]• 743  tests/test_agent_gate_kill_guard.py[/#87D7FF]
[#87D7FF]• 742  tests/ace/tui/test_prompt_input_collection_launch.py[/#87D7FF]
[#87D7FF]• 741  tests/test_reasoning_effort_metadata_persistence.py[/#87D7FF]
[#87D7FF]• 738  tests/axe/test_session_member_successor_names.py[/#87D7FF]
[#87D7FF]• 736  tests/test_release_metrics.py[/#87D7FF]
[#87D7FF]• 734  tests/ace/tui/widgets/test_macro_completion.py[/#87D7FF]
[#87D7FF]• 734  tests/gate_turn/test_settlement_followup.py[/#87D7FF]
[dim #A8A8A8]…and 13 more[/dim #A8A8A8]

[dim #A8A8A8]2 scan roots · limits 1,000 / 850 / 700 · floor 700 · worst-first[/dim #A8A8A8]]])
%model:@medium
%auto
%queue(capacity=5)
#gh:gh_sase-org__sase Can you help me split the `tests/test_bead_stop_runners.py` file into multiple files? Use your best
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

The file already has five labelled sections, so I'll split along those and put the shared helpers in one private module. First I'll record a baseline of the collected tests.

Baseline is 50 tests passing. I'll make the split by moving line ranges verbatim. After that I'll run the new test files in parallel, since one serial run took about two minutes.

Same four failures, same numbers, on clean `HEAD`, so the split didn't cause them. My changes are restored byte for byte. Next I'll check whether existing beads cover them, then load the finalizer.

No new bead is needed: `origin/master` already has a commit, `f36653c33e`, that looks like a fix for the import overrun. I'll confirm that before finishing.

That commit fixes exactly this overrun, quoting the same byte counts. The six stashes left in the list aren't mine, so I'm leaving them alone. Submitting the declaration now.

I split `tests/test_bead_stop_runners.py` (769 lines) into four test files plus one shared helper module, all well under 500 lines. `sase tool run check` still fails on 4 tests, and the same 4 fail without my changes.

| File | Lines | Covers |
|---|---|---|
| `tests/test_bead_stop_runners.py` | 253 | Stopping a working turn, and who may not be signalled |
| `tests/test_bead_stop_runner_trees.py` | 206 | Processes that don't go at the first signal |
| `tests/test_bead_stop_runner_crash.py` | 136 | Interrupted and repeated stops |
| `tests/test_bead_stop_runner_waits.py` | 208 | Waiting and queued turns |
| `tests/_bead_stop_runner_helpers.py` | 84 | Shared fixtures and assertions, all with public names |

- **Behavior:** every test, fixture and helper moved over unchanged. The same 50 tests are collected and all pass. No `_private` name is imported across the new files, and the monkeypatch targets are the same as before.
- **Lints:** `_lint-symvision`, `_lint-mypy` and `_lint-toobig` all pass. Symvision first failed because the `sase-bob` checkout was missing, and passed once I opened it.

**The 4 check failures** (70,600 other tests passed):
- **Three in `tests/core/test_disk_footprint_inventory.py`:** they measure this machine's real Git mirror cache instead of a test one. `sase-22r` already tracks this; the check output suggests `sase-21i`, which is a different bug.
- **One in `tests/ace/tui/test_app_import_budget.py`:** the TUI's startup imports are slightly over their size cap. `f36653c33e` on `origin/master` fixes this, but this workspace doesn't have that commit yet.

I didn't file any new beads. The split is submitted, and the host will commit it now that this turn is over.
