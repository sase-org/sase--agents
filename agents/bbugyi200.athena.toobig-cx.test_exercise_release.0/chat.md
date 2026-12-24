# Chat History - ace-run (toobig-cx.test_exercise_release.0)

- **TIMESTAMP:** 2026-12-24 09:49:20 EST
- **MODEL:** claude/opus
- **AGENT:** toobig-cx.test_exercise_release.0

## Prompt

%id:toobig-cx.test_exercise_release.0
%clan(toobig-cx, tribe=chop, summary=[[[bold #D75FFF]◆ TOOBIG SPLIT · 1 OF 25 FILES[/bold #D75FFF]
[bold #87D7FF]MISSION[/bold #87D7FF]
[dim #D7D7FF]Decompose oversized Python modules into focused, reviewable units[/dim #D7D7FF]
[dim #D7D7FF]without changing behavior.[/dim #D7D7FF]

[bold #87D7FF]TARGETS[/bold #87D7FF]
[#87D7FF]• 778  tests/test_axe_chop_bead_task_triage_admission.py cooled[/#87D7FF]
[#87D7FF]• 769  tests/test_exercise_release.py[/#87D7FF]
[#87D7FF]• 755  tests/ace/tui/visual/_ace_agents_png_snapshot_clan_fixtures.py[/#87D7FF]
[#87D7FF]• 744  tests/ace/tui/models/test_agent_tribe_summary.py[/#87D7FF]
[#87D7FF]• 744  tests/test_plan_approve_cli.py[/#87D7FF]
[#87D7FF]• 743  tests/test_agent_gate_kill_guard.py[/#87D7FF]
[#87D7FF]• 742  tests/ace/tui/test_prompt_input_collection_launch.py[/#87D7FF]
[#87D7FF]• 741  tests/test_reasoning_effort_metadata_persistence.py[/#87D7FF]
[#87D7FF]• 738  tests/axe/test_session_member_successor_names.py[/#87D7FF]
[#87D7FF]• 736  tests/test_release_metrics.py[/#87D7FF]
[dim #A8A8A8]…and 15 more[/dim #A8A8A8]

[dim #A8A8A8]2 scan roots · limits 1,000 / 850 / 700 · floor 700 · worst-first[/dim #A8A8A8]]])
%model:@medium
%auto
%queue(capacity=5)
#gh:gh_sase-org__sase Can you help me split the `tests/test_exercise_release.py` file into multiple files? Use your best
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

zsh doesn't word-split variables, so those checks never ran, and that `SAME_TESTS` line is bogus. I'll rerun them under bash.

mypy and toobig pass. The symvision errors all point at `sase-bob`, so its checkout may be missing or stale.

The checkout was missing. With `sase-bob` open, symvision passes, so I'll run the full check.

Three failures are KNOWN, and one is NEW: `test_resets_through_a_stale_index_lock`. It's in workspace-reset code the split doesn't touch, but I need evidence before calling it unrelated.

`sase-1kr` looks like the same root cause, so I'll read it and the lock-recovery code.

All lint stages passed in that run; only the test stage was red. Now for the declaration.

I split `tests/test_exercise_release.py` (769 lines) into three test modules plus a shared helper, and all 26 tests are preserved and pass. `sase tool run check` still ended red: every lint stage passed, but four tests outside the split failed.

| File | Lines | Contents |
|---|---|---|
| `tests/test_exercise_release.py` | 384 | Leg step-runner tests and the private helpers only they use |
| `tests/test_exercise_release_merge.py` | 150 | Verdict-merge tests |
| `tests/test_exercise_release_previous_version.py` | 176 | Previous-version resolution tests |
| `tests/_exercise_release_tool_helpers.py` | 113 | `load_tool`, `FakeRunner` and `CORE_VERSION`, which more than one module needs |

- **Import path:** the original path still works for `load_tool`, `FakeRunner`, `CORE_VERSION` and `CANDIDATE_VERSION`. I didn't re-export the moved tests, because pytest would then run them twice; nothing in the repo imports them. No `_`-prefixed name is imported across the new modules, and the monkeypatch targets are unchanged.
- **Contract manifest:** the two new test files carry the `contract` marker, so I regenerated `tests/contract_manifest.txt` and raised its exact-size budget from 90 to 92. The full set passes, and I recorded its cost (147.2 s) in `tests/test_contract_manifest.py`.

**Lints:** `_lint-symvision`, `_lint-mypy` and `_lint-toobig` all pass. Symvision first failed because the `sase-bob` checkout was missing, and it passed once I opened it.

**The four failures in the check** (70,386 tests passed):
- **Already known:** three tests in `tests/core/test_disk_footprint_inventory.py` fail. The check labels them KNOWN, with `sase-21i` as the possible owner.
- **Flaky:** `test_resets_through_a_stale_index_lock` failed once, then its file passed five times in a row on the same tree. The log shows the same cause as the open flake bead `sase-1kr`, so I added this case there instead of filing a new one.

I submitted the change for commit, which the host makes after this turn ends.
