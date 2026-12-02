# Chat History - ace-run (toobig-az.test_prompt_stack_submit_cancel.0)

- **TIMESTAMP:** 2026-12-02 06:29:35 EST
- **MODEL:** muse/muse-spark-1.3-contributor
- **AGENT:** toobig-az.test_prompt_stack_submit_cancel.0

## Prompt

%id:toobig-az.test_prompt_stack_submit_cancel.0
%clan(toobig-az, tribe=chop, summary=[[[bold #D75FFF]◆ TOOBIG SPLIT · 1 FILE[/bold #D75FFF]
[bold #87D7FF]MISSION[/bold #87D7FF]
[dim #D7D7FF]Decompose oversized Python modules into focused, reviewable units[/dim #D7D7FF]
[dim #D7D7FF]without changing behavior.[/dim #D7D7FF]

[bold #87D7FF]TARGETS[/bold #87D7FF]
[#87D7FF]• 758  tests/ace/tui/widgets/test_prompt_stack_submit_cancel.py[/#87D7FF]

[dim #A8A8A8]2 scan roots · limits 1,000 / 850 / 700 lines · sequential queue[/dim #A8A8A8]]])
%model:@medium
%auto
%queue(capacity=5)
#gh:gh_sase-org__sase Can you help me split the `tests/ace/tui/widgets/test_prompt_stack_submit_cancel.py` file into multiple files? Use your best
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

Split the 758-line module into three topical files plus a shared helper, keeping the original path as a facade.

- [test_prompt_stack_submit_cancel.py](/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/tests/ace/tui/widgets/test_prompt_stack_submit_cancel.py:1) — 90 lines, facade with `__test__ = False`, re-exports 34 public `test_*` names only.
- [test_prompt_stack_submit_choice.py](/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/tests/ace/tui/widgets/test_prompt_stack_submit_choice.py:1) — 315 lines, 13 `<enter>` choice tests, owns private `_target_binding`.
- [test_prompt_stack_submit_selected.py](/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/tests/ace/tui/widgets/test_prompt_stack_submit_selected.py:1) — 317 lines, 13 `g<enter>`/consume/confirm tests.
- [test_prompt_stack_stash_cancel.py](/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/tests/ace/tui/widgets/test_prompt_stack_stash_cancel.py:1) — 172 lines, 2 stash + 6 cancel tests.
- [_prompt_stack_submit_cancel_shared.py](/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/tests/ace/tui/widgets/_prompt_stack_submit_cancel_shared.py:1) — 24 lines, public `submit_choice_rows` used by two split modules; no `_`-prefixed cross-module imports.

No monkeypatch targets existed in the original, so nothing to retarget.

Verified:
- `pytest` on all four test modules: 36 passed.
- `just _lint-symvision`: clean.
- `just _lint-mypy`: clean, 6798 files.
- `just _lint-toobig`: clean, previous 758-line info warning gone.
- `sase tool run check`: succeeded.

Declared commit for the test split; host will preserve the five files.
