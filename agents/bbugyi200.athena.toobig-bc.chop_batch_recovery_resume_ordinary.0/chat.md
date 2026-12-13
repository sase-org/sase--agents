# Chat History - ace-run (toobig-bc.chop_batch_recovery_resume_ordinary.0)

- **TIMESTAMP:** 2026-12-13 14:00:17 EST
- **MODEL:** grok/grok-4.6
- **AGENT:** toobig-bc.chop_batch_recovery_resume_ordinary.0

## Prompt

%id:toobig-bc.chop_batch_recovery_resume_ordinary.0
%clan(toobig-bc, tribe=chop, summary=[[[bold #D75FFF]◆ TOOBIG SPLIT · 1 FILE[/bold #D75FFF]
[bold #87D7FF]MISSION[/bold #87D7FF]
[dim #D7D7FF]Decompose oversized Python modules into focused, reviewable units[/dim #D7D7FF]
[dim #D7D7FF]without changing behavior.[/dim #D7D7FF]

[bold #87D7FF]TARGETS[/bold #87D7FF]
[#87D7FF]• 704  src/sase/axe/_chop_batch_recovery_resume_ordinary.py[/#87D7FF]

[dim #A8A8A8]2 scan roots · limits 1,000 / 850 / 700 lines · sequential queue[/dim #A8A8A8]]])
%model:@medium
%auto
%queue(capacity=5)
#gh:gh_sase-org__sase Can you help me split the `src/sase/axe/_chop_batch_recovery_resume_ordinary.py` file into multiple files? Use your best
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

I'll start by reading the split target, the lint/test and Symvision notes, and how tests import this module so the public path stays intact.

The module is 704 lines, so I’ll map its public API, tests, and nearby split patterns before cutting it.

I’ll split along recover, replay helpers, and history merge, keep the original module as a public facade, and promote only the helpers shared across the new files.

Writing the split modules: replay helpers, history merge, recover flow, and a thin public facade.

Format is clean. Next I’ll run the three lint gates separately.

The three lint gates passed. I’ll run `sase tool run check` next.

Split `src/sase/axe/_chop_batch_recovery_resume_ordinary.py` (704 lines) into four modules, each under 500 lines. Behavior and the original public import path are unchanged.

- `_chop_batch_recovery_resume_ordinary.py` (18) — facade re-exporting `recover_ordinary_batch`, `backfill_launched_history_descriptors`, and `merge_resumed_launches_into_run`
- `_chop_batch_recovery_resume_ordinary_recover.py` (323) — recovery flow, plus `_replay_env` and `_launcher_supports_kwarg` (used only here)
- `_chop_batch_recovery_resume_ordinary_replay.py` (246) — prompt/wait rewrite; shared helpers are public as `replay_prompt` and `resumed_launch_descriptor`
- `_chop_batch_recovery_resume_ordinary_history.py` (160) — run-history backfill and merge

No `_private` names are imported across the new modules. Tests still import `merge_resumed_launches_into_run` from the facade, so monkeypatch targets stay valid.

Verified with `just _lint-symvision`, `just _lint-mypy`, `just _lint-toobig`, and `sase tool run check` (all passed).
