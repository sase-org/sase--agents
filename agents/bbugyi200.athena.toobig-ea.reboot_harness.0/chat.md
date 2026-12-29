# Chat History - ace-run (toobig-ea.reboot_harness.0)

- **TIMESTAMP:** 2026-12-29 06:57:19 EST
- **MODEL:** claude/opus
- **AGENT:** toobig-ea.reboot_harness.0

## Prompt

%id:toobig-ea.reboot_harness.0
%clan(toobig-ea, tribe=chop, summary=[[[bold #D75FFF]◆ TOOBIG SPLIT · 1 OF 6 FILES[/bold #D75FFF]
[bold #87D7FF]MISSION[/bold #87D7FF]
[dim #D7D7FF]Decompose oversized Python modules into focused, reviewable units[/dim #D7D7FF]
[dim #D7D7FF]without changing behavior.[/dim #D7D7FF]

[bold #87D7FF]TARGETS[/bold #87D7FF]
[#87D7FF]• 703  src/sase/ace/tui/models/bead_preview.py cooled[/#87D7FF]
[#87D7FF]• 702  src/sase/procs/submission.py cooled[/#87D7FF]
[#87D7FF]• 701  src/sase/doctor/checks_providers.py cooled[/#87D7FF]
[#87D7FF]• 820  tests/fakey/_reboot_harness.py[/#87D7FF]
[#87D7FF]• 740  tests/test_reboot_operation.py[/#87D7FF]
[#87D7FF]• 712  tests/ace/tui/visual/test_ace_png_snapshots_agents.py[/#87D7FF]

[dim #A8A8A8]2 scan roots · limits 1,000 / 850 / 700 · floor 700 · worst-first[/dim #A8A8A8]]])
%model:@medium
%auto
%queue(capacity=5)
#gh:gh_sase-org__sase Can you help me split the `tests/fakey/_reboot_harness.py` file into multiple files? Use your best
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

Import sorting isn't this repo's convention, so I'll regenerate without it.

Constants and the class surface match the original exactly. Next: lints and the affected tests.

The symvision errors come from the `sase-bob` checkout, which is either missing or stale. I'll open it as instructed and rerun.

All 36 reboot tests pass. Last step is the recorded check.

Every test passed, but the temp-leak guard flagged two `release-cut-*` directories. I need to know where they came from before calling them unrelated.

`sase-275` already covers this exact leak, so I'll read it and add my evidence there.

I split `tests/fakey/_reboot_harness.py` (845 lines) into three files, each under 500 lines. All 36 reboot end-to-end tests pass. `sase tool run check` still exits 1, because of a temp-directory leak that was already on master.

| File | Lines | Holds |
|---|---|---|
| `_reboot_machine.py` | 260 | `RebootMachine`: setup, settings, process tracking, and the startup and model scripts |
| `_reboot_agents.py` | 246 | `RebootAgents` and `Identity`: the scripted model, agent state, restart state and waiting |
| `_reboot_harness.py` | 383 | `RebootHarness`: boots, the person's actions and jobs |

- **Imports:** `RebootHarness` and `Identity` still import from the original path. The three classes inherit in a chain, so `RebootHarness` has the same methods as before.
- **Renamed helpers:** three helpers needed by more than one module now have public names: `send_signal`, `read_marker` and `HOUR`. `_reboot_command_harness.py` used to import `_send` from the harness, so it now imports `send_signal` from `_reboot_machine.py`.

**Lints:** `_lint-symvision`, `_lint-mypy` and `_lint-toobig` all pass. Symvision needed the linked `sase-bob` checkout opened first.

**Why the check fails:** every lint stage passed, and so did all 1,325 selected tests. The run then failed because the temp-leak guard found two leftover `release-cut-*` directories. They come from `tools/release_cut` and its tests, added in c07ab403f0, and this split doesn't touch either. `sase-275` already tracks the leak, so I added this run there as evidence instead of filing a duplicate.

The changes are declared for commit, and the host will commit them now that this turn is over.
