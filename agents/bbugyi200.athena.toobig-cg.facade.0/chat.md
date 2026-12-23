# Chat History - ace-run (toobig-cg.facade.0)

- **TIMESTAMP:** 2026-12-23 09:15:08 EST
- **MODEL:** claude/opus
- **AGENT:** toobig-cg.facade.0

## Prompt

%id:toobig-cg.facade.0
%clan(toobig-cg, tribe=chop, summary=[[[bold #D75FFF]◆ TOOBIG SPLIT · 1 OF 39 FILES[/bold #D75FFF]
[bold #87D7FF]MISSION[/bold #87D7FF]
[dim #D7D7FF]Decompose oversized Python modules into focused, reviewable units[/dim #D7D7FF]
[dim #D7D7FF]without changing behavior.[/dim #D7D7FF]

[bold #87D7FF]TARGETS[/bold #87D7FF]
[#87D7FF]• 722  src/sase/main/repo_handler_common.py cooled[/#87D7FF]
[#87D7FF]• 719  …/core/wait_dependency_resolution/_index_candidate_queries.py cooled[/#87D7FF]
[#87D7FF]• 714  src/sase/bead/_sync_git.py cooled[/#87D7FF]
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
#gh:gh_sase-org__sase Can you help me split the `src/sase/llm_provider/usage/_facade.py` file into multiple files? Use your best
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

I'll start with the file, its consumers, and the lint/test memory note.

Every function is placed exactly once and all modules are at most 315 lines. Next I'll format, verify that the bodies are identical by AST, and run the three lints individually.

All 25 function bodies are AST-identical. The three lints and the directly affected tests don't depend on each other, so I'll run them at the same time.

mypy, toobig, ruff and 91 targeted tests pass. Symvision's errors are all `sase-bob` pragmas in files I didn't touch, which fits the missing linked checkout you described. I'll open it.

All three lints are green. Next is the full `sase tool run check`. It's one declared command, so I can't split it, but I'll clean up my temp files and load the finalizer instructions alongside it.

I split the 713-line `_facade.py` into six focused modules, the largest 315 lines. `_facade.py` is now a 59-line file that only re-exports public names. `sase tool run check` passes, as do `_lint-symvision`, `_lint-mypy` and `_lint-toobig` run individually.

| Module | Lines | Contents |
|---|---|---|
| `_facade_store.py` | 104 | state path, snapshot load, observation recording |
| `_facade_windows.py` | 148 | indicator projection, remaining-percent text, window applicability |
| `_facade_history.py` | 62 | stats query, history pruning |
| `_facade_reservations.py` | 111 | account context, refresh reservations (reserve, release, list) |
| `_facade_scheduling.py` | 315 | refresh due and admit decisions, hot and due marks, attempt recording |
| `_facade_validation.py` | 21 | the two validators shared by the two refresh modules |

- **Behavior:** I compared all 25 function bodies with the originals, and they are identical apart from the renamed validators. The one visible difference is the logger name for the "could not mark usage hot" debug message, which now ends in `_facade_scheduling`.
- **Names:** the two shared validators lost their leading underscore because both refresh modules use them. No `_private` name is imported across the new modules.
- **Exports:** `__all__` in `_facade.py` gained four public functions that `store.py` already imported from it but that weren't listed.
- **Tests:** I retargeted one test in `test_usage_hot_cadence.py`, because the function it patches is now looked up in `_facade_scheduling`. The other patch on the facade, in the stats loader tests, still works unchanged.

Symvision failed at first because the linked `sase-bob` checkout was missing. It passed once I opened that checkout, and I changed nothing in it.

The commit is declared, and the host will create it after this turn ends.
