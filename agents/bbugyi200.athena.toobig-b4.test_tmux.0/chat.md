# Chat History - ace-run (toobig-b4.test_tmux.0)

- **TIMESTAMP:** 2026-12-06 11:55:50 EST
- **MODEL:** muse/muse-spark-1.3-contributor
- **AGENT:** toobig-b4.test_tmux.0

## Prompt

%id:toobig-b4.test_tmux.0
%clan(toobig-b4, tribe=chop, summary=[[[bold #D75FFF]◆ TOOBIG SPLIT · 1 FILE[/bold #D75FFF]
[bold #87D7FF]MISSION[/bold #87D7FF]
[dim #D7D7FF]Decompose oversized Python modules into focused, reviewable units[/dim #D7D7FF]
[dim #D7D7FF]without changing behavior.[/dim #D7D7FF]

[bold #87D7FF]TARGETS[/bold #87D7FF]
[#87D7FF]• 706  tests/ace/tui/artifact_file_viewer/test_tmux.py[/#87D7FF]

[dim #A8A8A8]2 scan roots · limits 1,000 / 850 / 700 lines · sequential queue[/dim #A8A8A8]]])
%model:@medium
%auto
%queue(capacity=5)
#gh:gh_sase-org__sase Can you help me split the `tests/ace/tui/artifact_file_viewer/test_tmux.py` file into multiple files? Use your best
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

Split `test_tmux.py` (706 lines) into three focused modules plus a facade:

- [test_tmux_launch.py](/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/tests/ace/tui/artifact_file_viewer/test_tmux_launch.py) (378 lines): launch, split-window, zoom, env, timeout tests.
- [test_tmux_helpers.py](/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/tests/ace/tui/artifact_file_viewer/test_tmux_helpers.py) (168 lines): pane check/kill, select, zoom helpers, close-refuses, missing-path, module-command tests.
- [test_tmux_decoration.py](/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/tests/ace/tui/artifact_file_viewer/test_tmux_decoration.py) (197 lines): decoration snapshot/restore, decoration failure, notify-pid tests.
- [test_tmux.py](/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/tests/ace/tui/artifact_file_viewer/test_tmux.py) (67 lines): compatibility facade re-exporting all 24 public test names with `__test__ = False`.
- [_helpers.py](/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/tests/ace/tui/artifact_file_viewer/_helpers.py) (146 lines): added public `patch_tmux_which`, `patch_tmux_run`, `tmux_split_env` aliases after their definitions; new modules use only public names, no `_`-prefixed cross-file imports. Replaced `_PageLoopResult` import with public `PageLoopResult` from `_viewer_loop_types`.

Monkeypatch string targets unchanged.

Verification observed:
- `just _lint-symvision`: pass.
- `just _lint-mypy`: pass, 6809 files.
- `just _lint-toobig`: pass, all files within 700 info limit; new files all ≤500.
- `pytest test_tmux_launch.py test_tmux_helpers.py test_tmux_decoration.py test_tmux.py`: 24 passed.
- `sase tool run check`: succeeded.
