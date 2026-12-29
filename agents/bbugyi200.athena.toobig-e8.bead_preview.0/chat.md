# Chat History - ace-run (toobig-e8.bead_preview.0)

- **TIMESTAMP:** 2026-12-29 04:28:36 EST
- **MODEL:** claude/opus
- **AGENT:** toobig-e8.bead_preview.0

## Prompt

%id:toobig-e8.bead_preview.0
%clan(toobig-e8, tribe=chop, summary=[[[bold #D75FFF]◆ TOOBIG SPLIT · 1 OF 6 FILES[/bold #D75FFF]
[bold #87D7FF]MISSION[/bold #87D7FF]
[dim #D7D7FF]Decompose oversized Python modules into focused, reviewable units[/dim #D7D7FF]
[dim #D7D7FF]without changing behavior.[/dim #D7D7FF]

[bold #87D7FF]TARGETS[/bold #87D7FF]
[#87D7FF]• 703  src/sase/ace/tui/models/bead_preview.py[/#87D7FF]
[#87D7FF]• 702  src/sase/procs/submission.py[/#87D7FF]
[#87D7FF]• 701  src/sase/doctor/checks_providers.py[/#87D7FF]
[#87D7FF]• 820  tests/fakey/_reboot_harness.py[/#87D7FF]
[#87D7FF]• 740  tests/test_reboot_operation.py[/#87D7FF]
[#87D7FF]• 712  tests/ace/tui/visual/test_ace_png_snapshots_agents.py[/#87D7FF]

[dim #A8A8A8]2 scan roots · limits 1,000 / 850 / 700 · floor 700 · worst-first[/dim #A8A8A8]]])
%model:@medium
%auto
%queue(capacity=5)
#gh:gh_sase-org__sase Can you help me split the `src/sase/ace/tui/models/bead_preview.py` file into multiple files? Use your best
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

The code moved unchanged, and mypy and toobig pass. Symvision's errors all come from the `sase-bob` checkout, so I'll open that and rerun the lint while the related tests run.

All three lints are green and 91 related tests pass. Next is the full check, which has to run as one command. I'll load the finalizer instructions in the same step.

I split `bead_preview.py` (703 lines) into three modules, all well under 500 lines. `just _lint-symvision`, `just _lint-mypy` and `just _lint-toobig` pass, and so does `sase tool run check`.

| Module in `src/sase/ace/tui/models/` | Lines | Contents |
|---|---|---|
| `_bead_preview_routing.py` | 283 | `BeadStoreRef`, `BeadStoreDirectory`, the route result types and `route_bead_mention` |
| `_bead_preview_mentions.py` | 289 | the mention index, its request and entry types, and `resolve_bead_mention_updates` |
| `bead_preview.py` | 182 | `BeadPreview` and `load_bead_preview`, plus re-exports of the same public names |

- **Behavior:** all 34 top-level definitions are structurally identical to the originals. No import in `src/` had to change.
- **Private names:** no `_`-prefixed name is imported between the modules. Each private helper sits in the one module that uses it.
- **Tests:** I retargeted monkeypatches in `test_bead_preview.py` and `test_bead_mention_index.py` to the modules that now own those functions. The test logic is unchanged.
- **Lint setup:** symvision first failed because the `sase-bob` checkout was missing. It passed once I opened that repo, with no code changes.

The change is submitted as a `refactor(tui)` commit, which the host creates after this turn ends.
