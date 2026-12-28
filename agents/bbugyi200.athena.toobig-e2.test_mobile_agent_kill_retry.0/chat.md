# Chat History - ace-run (toobig-e2.test_mobile_agent_kill_retry.0)

- **TIMESTAMP:** 2026-12-28 06:59:24 EST
- **MODEL:** codex/gpt-6.3-astra
- **AGENT:** toobig-e2.test_mobile_agent_kill_retry.0

## Prompt

%id:toobig-e2.test_mobile_agent_kill_retry.0
%clan(toobig-e2, tribe=chop, summary=[[[bold #D75FFF]◆ TOOBIG SPLIT · 1 OF 6 FILES[/bold #D75FFF]
[bold #87D7FF]MISSION[/bold #87D7FF]
[dim #D7D7FF]Decompose oversized Python modules into focused, reviewable units[/dim #D7D7FF]
[dim #D7D7FF]without changing behavior.[/dim #D7D7FF]

[bold #87D7FF]TARGETS[/bold #87D7FF]
[#87D7FF]• 715  src/sase/ace/tui/modals/bead_preview_render.py cooled[/#87D7FF]
[#87D7FF]• 711  src/sase/doctor/checks_beads.py cooled[/#87D7FF]
[#87D7FF]• 753  tests/test_mobile_agent_kill_retry.py[/#87D7FF]
[#87D7FF]• 739  tests/test_github_actions_release.py[/#87D7FF]
[#87D7FF]• 737  tests/test_axe_chop_doctor.py[/#87D7FF]
[#87D7FF]• 712  tests/fakey/_reboot_harness.py[/#87D7FF]

[dim #A8A8A8]2 scan roots · limits 1,000 / 850 / 700 · floor 700 · worst-first[/dim #A8A8A8]]])
%model:@medium
%auto
%queue(capacity=5)
#gh:gh_sase-org__sase Can you help me split the `tests/test_mobile_agent_kill_retry.py` file into multiple files? Use your best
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

I’ll inspect the test module and its callers, then split it by behavior and compare test collection before and after. I’ll use the `sase_memory_read` skill for the project’s verification rules and `sase_final` to close out the work.

The original file collects 31 cases. Its last section tests what a retry inherits from the source agent and has its own `phone` fixture. I’ll move those tests and their helpers together, keeping the original file as the pytest entry point so existing test selectors still work.

All 31 cases passed, and pytest collected the same test IDs in the same order as before. The two files are 431 and 346 lines. Ruff passed on both, and the requested repository lint checks are underway.

The size check passed. Symvision couldn’t verify six references in `sase-bob`, all in production files outside this split. I’ll use the `sase_repo` skill to open the linked checkout and rerun Symvision.

The repository mypy check passed, but it covers source files and tools. I ran mypy directly on both test files and found 12 issues, including untyped fixtures and mock functions that relied on `list.append()` returning `None`. I’ll fix those and rerun verification.

Symvision passed after `sase repo open` updated the stale `sase-bob` checkout. Both test files now pass direct mypy and Ruff checks. I consolidated three launch mocks into one private helper, which brought the files to 403 and 346 lines. I’m checking the final version against the original collection again.

All three requested lint commands passed individually on the final files. The 31 cases passed again with identical IDs and order, and I verified that all 78 assertions remain. I’ll run `sase tool run check` now.

The repository check is queued for a shared slot. It’s next in line, and I’ll keep watching it through completion.

The repository check started after a 4 minute 44 second wait. Formatting, generated docs, model policy, keep-sorted, and Ruff have passed so far.

The repository check has passed mypy and feature-flag validation. The remaining stages include Symvision, documentation checks, and the scoped test suite.

The script, test-wait, and shared-utility checks passed. The run is still progressing with no failures reported.

Symvision and the docs contract passed within `sase tool run check` too. I’m waiting for repository validation and the scoped tests to finish.

SASE validation and the committed-plan checks passed. The scoped test run is the last stage.

The scoped run detected both changed files and selected 93 test files. It’s still running. The 31 mobile-agent cases already passed separately.

Split the original 753-line module into two files.

| File | Lines |
|---|---:|
| `tests/test_mobile_agent_kill_retry.py` | 403 |
| `tests/_test_mobile_agent_retry_source.py` | 346 |

Preserved the original public import path, pytest test IDs, collection order, and monkeypatch behavior. No private names are imported between the split modules.

**All verification passed.** All 31 tests passed, the three requested lint commands passed individually, and `sase tool run check` succeeded across 93 selected test files.

Symvision required refreshing the stale `sase-bob` checkout before passing. No production code was changed.
