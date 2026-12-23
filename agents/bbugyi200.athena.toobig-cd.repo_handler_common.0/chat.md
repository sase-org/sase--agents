# Chat History - ace-run (toobig-cd.repo_handler_common.0)

- **TIMESTAMP:** 2026-12-22 20:49:23 EST
- **MODEL:** claude/opus
- **AGENT:** toobig-cd.repo_handler_common.0

## Prompt

%id:toobig-cd.repo_handler_common.0
%clan(toobig-cd, tribe=chop, summary=[[[bold #D75FFF]◆ TOOBIG SPLIT · 1 OF 39 FILES[/bold #D75FFF]
[bold #87D7FF]MISSION[/bold #87D7FF]
[dim #D7D7FF]Decompose oversized Python modules into focused, reviewable units[/dim #D7D7FF]
[dim #D7D7FF]without changing behavior.[/dim #D7D7FF]

[bold #87D7FF]TARGETS[/bold #87D7FF]
[#87D7FF]• 722  src/sase/main/repo_handler_common.py[/#87D7FF]
[#87D7FF]• 719  src/sase/core/wait_dependency_resolution/_index_candidate_queries.py[/#87D7FF]
[#87D7FF]• 714  src/sase/bead/_sync_git.py[/#87D7FF]
[#87D7FF]• 713  src/sase/llm_provider/usage/_facade.py[/#87D7FF]
[#87D7FF]• 711  src/sase/ace/tui/models/_agent_clan.py[/#87D7FF]
[#87D7FF]• 709  src/sase/ace/tui/widgets/_agent_list_render_cache.py[/#87D7FF]
[#87D7FF]• 709  src/sase/snippet/catalog.py[/#87D7FF]
[#87D7FF]• 707  src/sase/main/_repo_init_sidecars.py[/#87D7FF]
[#87D7FF]• 705  src/sase/scripts/_chop_wait_checks_terminal.py[/#87D7FF]
[#87D7FF]• 701  src/sase/main/query_handler/_launch.py[/#87D7FF]
[dim #A8A8A8]…and 29 more[/dim #A8A8A8]

[dim #A8A8A8]2 scan roots · limits 1,000 / 850 / 700 · floor 700 · worst-first[/dim #A8A8A8]]])
%model:@medium
%auto
%queue(capacity=5)
#gh:gh_sase-org__sase Can you help me split the `src/sase/main/repo_handler_common.py` file into multiple files? Use your best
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

All 30 definitions match the originals apart from the three renames. Next, the lints, run individually.

The shell has an alias called `run`, so nothing ran. I'll put the same steps in a bash script.

All three lints and 173 affected tests pass. The remaining step is `sase tool run check`. It's one recorded run, so I'll first check whether it has a supported way to run faster.

I split `repo_handler_common.py` (722 lines) into four files, the largest at 298 lines. The three lints you asked for pass. `sase tool run check` ended red on 4 test failures that also occur without the split.

| File in `src/sase/main/` | Lines | Contents |
|---|---|---|
| `repo_handler_common.py` | 156 | Workspace and clone-admission helpers, plus re-exports of the public names |
| `_repo_handler_resolution.py` | 298 | Matching repo references to configured records |
| `_repo_handler_collisions.py` | 290 | Matching external checkouts and detecting collisions |
| `_repo_handler_support.py` | 46 | The error class and host-project helpers the other three share |

- **Behavior:** all 30 functions and classes match the originals, apart from three helpers that lost their `_` prefix because they now cross modules.
- **Imports and tests:** every public name still imports from the original path. No callers or tests needed changes, and nothing monkeypatched this module.

**Checks**
- `_lint-symvision` passed once I opened the missing `sase-bob` checkout. `_lint-mypy` and `_lint-toobig` passed first time.
- `sase tool run check` passed every lint stage. Its test stage ran the full suite: 69,164 passed and 4 failed. The same 4 fail on a clean export of `HEAD`.

**The 4 failures** are already tracked, so I added evidence to the existing beads instead of filing new ones:
- **Disk footprint (3 tests):** these measure your real Git mirror cache when `XDG_CACHE_HOME` is set, and pass with it unset. This is `sase-22r`.
- **TUI import budget (1 test):** startup code is over its size cap because of commits `0a2e780423` and `007e664bcf`. The active CI repair epic, `sase-23j.1`, already plans the fix.

The commit is declared, and the host will create it when this turn ends.
