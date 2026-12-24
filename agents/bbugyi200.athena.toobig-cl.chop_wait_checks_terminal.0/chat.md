# Chat History - ace-run (toobig-cl.chop_wait_checks_terminal.0)

- **TIMESTAMP:** 2026-12-23 19:05:24 EST
- **MODEL:** claude/opus
- **AGENT:** toobig-cl.chop_wait_checks_terminal.0

## Prompt

%id:toobig-cl.chop_wait_checks_terminal.0
%clan(toobig-cl, tribe=chop, summary=[[[bold #D75FFF]◆ TOOBIG SPLIT · 1 OF 36 FILES[/bold #D75FFF]
[bold #87D7FF]MISSION[/bold #87D7FF]
[dim #D7D7FF]Decompose oversized Python modules into focused, reviewable units[/dim #D7D7FF]
[dim #D7D7FF]without changing behavior.[/dim #D7D7FF]

[bold #87D7FF]TARGETS[/bold #87D7FF]
[#87D7FF]• 719  …/core/wait_dependency_resolution/_index_candidate_queries.py cooled[/#87D7FF]
[#87D7FF]• 707  src/sase/main/_repo_init_sidecars.py cooled[/#87D7FF]
[#87D7FF]• 705  src/sase/scripts/_chop_wait_checks_terminal.py[/#87D7FF]
[#87D7FF]• 701  src/sase/main/query_handler/_launch.py[/#87D7FF]
[#87D7FF]• 843  tests/ace/tui/test_event_handlers_auto_refresh_debounce_tokens.py[/#87D7FF]
[#87D7FF]• 841  tests/test_host_completion_gates.py[/#87D7FF]
[#87D7FF]• 837  tests/test_stranded_collector.py[/#87D7FF]
[#87D7FF]• 827  tests/dev_update/test_prebuild.py[/#87D7FF]
[#87D7FF]• 810  tests/agents_sync/test_git_sync.py[/#87D7FF]
[#87D7FF]• 803  tests/ace/tui/test_statistics_pane_loading.py[/#87D7FF]
[dim #A8A8A8]…and 26 more[/dim #A8A8A8]

[dim #A8A8A8]2 scan roots · limits 1,000 / 850 / 700 · floor 700 · worst-first[/dim #A8A8A8]]])
%model:@medium
%auto
%queue(capacity=5)
#gh:gh_sase-org__sase Can you help me split the `src/sase/scripts/_chop_wait_checks_terminal.py` file into multiple files? Use your best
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

Each module is under 300 lines. Next I'll check that every definition matches the original by AST, then run the lints, opening `sase-bob` first because it isn't checked out here.

The three lints pass, and so do the 318 targeted tests. Only the full check is left, so I'll look at how it can safely run in parallel on this host before I start it.

`sase tool run check` passed with every stage green, so there are no long commands left. The last step is the SASE final declaration.

I split `_chop_wait_checks_terminal.py` (705 lines) into three modules, all under 300 lines. The three lints pass, and so does `sase tool run check`, which escalated to the full test suite.

| Module | Lines | Contents |
|---|---|---|
| `_chop_wait_checks_terminal.py` | 262 | Terminal-blocker detection; also re-exports the public names that moved |
| `_chop_wait_checks_epic_follow.py` | 278 | Epic-follow notifications, plus `waiter_display_name` |
| `_chop_wait_checks_stranded_notice.py` | 235 | Stranded-bead wait notifications |

- **Behavior:** every function matches the original in a syntax-tree comparison, apart from the renamed sender constant below. The original module's `__all__` is the same, so existing imports still work without changes.
- **Shared constant:** both notification modules need the `"wait_checks"` sender string. `_chop_wait_checks_root_notice.py` already had it as `WAIT_CHECKS_SENDER`, so I moved that to `_chop_wait_checks_common.py` and dropped the duplicate private copy. No `_private` name crosses modules.
- **Tests:** two stranded-bead test files now point at `_chop_wait_checks_stranded_notice`, one for a monkeypatch and one for the private key parser, which keeps its underscore.

`sase-bob` wasn't checked out here, so I opened it before running `_lint-symvision`. The change is declared, and the host will commit it now that this turn is ending.
