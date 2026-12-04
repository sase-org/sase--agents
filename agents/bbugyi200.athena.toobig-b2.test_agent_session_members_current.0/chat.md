# Chat History - ace-run (toobig-b2.test_agent_session_members_current.0)

- **TIMESTAMP:** 2026-12-04 10:46:48 EST
- **MODEL:** muse/muse-spark-1.3-contributor
- **AGENT:** toobig-b2.test_agent_session_members_current.0

## Prompt

%id:toobig-b2.test_agent_session_members_current.0
%clan(toobig-b2, tribe=chop, summary=[[[bold #D75FFF]◆ TOOBIG SPLIT · 1 FILE[/bold #D75FFF]
[bold #87D7FF]MISSION[/bold #87D7FF]
[dim #D7D7FF]Decompose oversized Python modules into focused, reviewable units[/dim #D7D7FF]
[dim #D7D7FF]without changing behavior.[/dim #D7D7FF]

[bold #87D7FF]TARGETS[/bold #87D7FF]
[#87D7FF]• 717  tests/ace/tui/models/test_agent_session_members_current.py[/#87D7FF]

[dim #A8A8A8]2 scan roots · limits 1,000 / 850 / 700 lines · sequential queue[/dim #A8A8A8]]])
%model:@medium
%auto
%queue(capacity=5)
#gh:gh_sase-org__sase Can you help me split the `tests/ace/tui/models/test_agent_session_members_current.py` file into multiple files? Use your best
judgment, but keep every resulting file at 500 lines of code or fewer.

Preserve behavior and the original module's public import path. A facade may re-export
public names, but never `_private` names. Never import a `_`-prefixed name across the
new modules. If more than one new module needs a helper, give it a public name inside an
already-private (`_`-prefixed) module; move a helper used by only one other module into
that module instead. Keep test monkeypatch targets working, or retarget the tests.

Before finishing, run `just _lint-symvision`, `just _lint-mypy`, and `just _lint-toobig`
individually. Fix every issue in a file the split touched, even if an earlier
`just check` stage is already red. Then run `sase tool run check`.

## Response

Split [test_agent_session_members_current.py](/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/tests/ace/tui/models/test_agent_session_members_current.py) (717 lines) into a facade plus three modules, all under 500 lines:

- [test_agent_session_members_current_turn.py](/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/tests/ace/tui/models/test_agent_session_members_current_turn.py) (144 lines): 6 current-turn selection tests.
- [test_agent_session_members_current_rollup.py](/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/tests/ace/tui/models/test_agent_session_members_current_rollup.py) (264 lines): 12 root-rollup and plan-fallback tests, with private `_failed_monitor` moved into it.
- [test_agent_session_members_current_rows.py](/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/tests/ace/tui/models/test_agent_session_members_current_rows.py) (336 lines): 19 running/lone/failed row tests, with private `_session_with_monitor` and `_failed_session_with_code_turn` moved into it.
- Original path is now a facade (`__test__ = False`) re-exporting all 37 public test names with unchanged `__all__`. No `_`-prefixed imports across the new modules; shared `make_*` helpers stay public in the already-private `_agent_session_members_helpers` module.

Verification observed:

- `just _lint-symvision`: pass, all symbols used properly.
- `just _lint-mypy`: pass, no issues in 6804 source files.
- `just _lint-toobig`: pass, all files within limits.
- Targeted pytest over the facade plus three new modules and the parent facade: 37 passed, facades collect no tests.
- `sase tool run check`: succeeded.
