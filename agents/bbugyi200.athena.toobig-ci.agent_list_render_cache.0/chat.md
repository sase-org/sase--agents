# Chat History - ace-run (toobig-ci.agent_list_render_cache.0)

- **TIMESTAMP:** 2026-12-23 11:42:57 EST
- **MODEL:** claude/opus
- **AGENT:** toobig-ci.agent_list_render_cache.0

## Prompt

%id:toobig-ci.agent_list_render_cache.0
%clan(toobig-ci, tribe=chop, summary=[[[bold #D75FFF]◆ TOOBIG SPLIT · 1 OF 38 FILES[/bold #D75FFF]
[bold #87D7FF]MISSION[/bold #87D7FF]
[dim #D7D7FF]Decompose oversized Python modules into focused, reviewable units[/dim #D7D7FF]
[dim #D7D7FF]without changing behavior.[/dim #D7D7FF]

[bold #87D7FF]TARGETS[/bold #87D7FF]
[#87D7FF]• 719  …/core/wait_dependency_resolution/_index_candidate_queries.py cooled[/#87D7FF]
[#87D7FF]• 711  src/sase/ace/tui/models/_agent_clan.py cooled[/#87D7FF]
[#87D7FF]• 709  src/sase/ace/tui/widgets/_agent_list_render_cache.py[/#87D7FF]
[#87D7FF]• 709  src/sase/snippet/catalog.py[/#87D7FF]
[#87D7FF]• 707  src/sase/main/_repo_init_sidecars.py[/#87D7FF]
[#87D7FF]• 705  src/sase/scripts/_chop_wait_checks_terminal.py[/#87D7FF]
[#87D7FF]• 701  src/sase/main/query_handler/_launch.py[/#87D7FF]
[#87D7FF]• 843  tests/ace/tui/test_event_handlers_auto_refresh_debounce_tokens.py[/#87D7FF]
[#87D7FF]• 841  tests/test_host_completion_gates.py[/#87D7FF]
[#87D7FF]• 837  tests/test_stranded_collector.py[/#87D7FF]
[dim #A8A8A8]…and 28 more[/dim #A8A8A8]

[dim #A8A8A8]2 scan roots · limits 1,000 / 850 / 700 · floor 700 · worst-first[/dim #A8A8A8]]])
%model:@medium
%auto
%queue(capacity=5)
#gh:gh_sase-org__sase Can you help me split the `src/sase/ace/tui/widgets/_agent_list_render_cache.py` file into multiple files? Use your best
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

The split passes mypy and toobig, and 166 tests pass. Symvision's only errors are `sase-bob` pragmas in files I didn't touch, so I'm opening that checkout and rerunning the lint.

Symvision is now clean. `sase tool run check` is one required command, so I'm running it whole, with the cheap import and structure checks alongside it.

Exact match: same three tests, same cause. I'm adding my reproduction to `sase-22r` instead of filing a duplicate, then submitting the final declaration.

I split `_agent_list_render_cache.py` (709 lines) into four files, the largest 363 lines. `sase tool run check` still exits 1 because of three disk-footprint tests that also fail on a clean copy of HEAD.

| File | Lines | Contents |
|---|---|---|
| `_agent_list_render_cache.py` | 96 | `AgentRenderCache` and its LRU helpers; re-exports the public names |
| `_agent_list_render_agent_key.py` | 363 | `agent_render_key`, `agent_file_change_hint` and their private helpers |
| `_agent_list_render_agent_signature.py` | 218 | the runtime signature and its per-feature tokens |
| `_agent_list_render_banner_key.py` | 81 | `banner_render_key`, `BannerMarkState` |

- **Behavior:** every moved definition is identical to the original at the AST level, apart from three helpers that needed public names because two of the new modules use them. These are `runtime_signature`, `bare_wait_token` and `live_tool_run_chip_token`.
- **Imports:** the original import path still works, no `_private` name crosses the new modules, and no tests needed changes. I also updated two docstrings that described the old layout.
- **Lints:** symvision, mypy and toobig each pass on their own. Symvision first failed because the `sase-bob` checkout was missing, and passed once I opened it.

**Remaining `check` failure:** every stage before the tests passed, and the test stage finished with 69,721 passed and 3 failed. All three failures are in `tests/core/test_disk_footprint_inventory.py`. Those tests measure this machine's real git-mirror cache, and all 15 tests in the file pass when the cache directory is empty.

`sase-22r` already tracks this bug, so I added my reproduction there. The check's triage pointed to `sase-21i`, which is a separate leak.

The commit declaration was accepted, so the host will commit the split now that this turn is over.
