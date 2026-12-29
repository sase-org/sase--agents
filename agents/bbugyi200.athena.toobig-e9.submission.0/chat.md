# Chat History - ace-run (toobig-e9.submission.0)

- **TIMESTAMP:** 2026-12-29 05:36:03 EST
- **MODEL:** claude/opus
- **AGENT:** toobig-e9.submission.0

## Prompt

%id:toobig-e9.submission.0
%clan(toobig-e9, tribe=chop, summary=[[[bold #D75FFF]◆ TOOBIG SPLIT · 1 OF 6 FILES[/bold #D75FFF]
[bold #87D7FF]MISSION[/bold #87D7FF]
[dim #D7D7FF]Decompose oversized Python modules into focused, reviewable units[/dim #D7D7FF]
[dim #D7D7FF]without changing behavior.[/dim #D7D7FF]

[bold #87D7FF]TARGETS[/bold #87D7FF]
[#87D7FF]• 703  src/sase/ace/tui/models/bead_preview.py cooled[/#87D7FF]
[#87D7FF]• 702  src/sase/procs/submission.py[/#87D7FF]
[#87D7FF]• 701  src/sase/doctor/checks_providers.py[/#87D7FF]
[#87D7FF]• 820  tests/fakey/_reboot_harness.py[/#87D7FF]
[#87D7FF]• 740  tests/test_reboot_operation.py[/#87D7FF]
[#87D7FF]• 712  tests/ace/tui/visual/test_ace_png_snapshots_agents.py[/#87D7FF]

[dim #A8A8A8]2 scan roots · limits 1,000 / 850 / 700 · floor 700 · worst-first[/dim #A8A8A8]]])
%model:@medium
%auto
%queue(capacity=5)
#gh:gh_sase-org__sase Can you help me split the `src/sase/procs/submission.py` file into multiple files? Use your best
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

All 10,825 selected tests passed. The check failed only because the temp-leak guard found two `release-cut-*` entries, which look unrelated to procs. I'll trace where they came from.

The release tests pass by themselves on both trees, so I haven't reproduced the leak yet. I'll work out which conditions trip the guard while doing the duplicate search.

Nobody has reported it. `sase-274` covers something else and epic `sase-264` is closed. One related epic, `sase-1n6`, collects release-tool defects, so I'll check that before filing.

Not covered there either. I'll pin down exactly which tests leak, then file the bead.

I split `src/sase/procs/submission.py` (703 lines) into four files, all under 500 lines. The three lints pass, but `sase tool run check` still exits 1 because of a problem that was there before the split.

| File | Lines | What it holds |
|---|---|---|
| `submission.py` | 383 | Submitting and launching procs, plus re-exports of the public names |
| `_submission_reconcile.py` | 188 | Settling procs whose supervisor is gone |
| `_submission_stop.py` | 138 | `stop_named_proc` and `ProcControlError` |
| `_submission_shared.py` | 59 | Helpers used by more than one of the others |

- **Behavior:** function bodies moved over unchanged apart from renamed helpers, and every existing `sase.procs.submission` import still works. Warnings logged while stopping a proc now come from the logger `sase.procs._submission_stop`.
- **Names:** only helpers needed by more than one new module lost their `_` prefix, and `submission.py` re-exports none of them. I added `named_proc_needs_reconciliation` to its `__all__`, because `runner.py` already imports it from there.
- **Tests:** I pointed the affected monkeypatches at the modules that now own the code, and updated the stop-sender and terminology audit lists.

**Lints:** `_lint-mypy` and `_lint-toobig` passed first time. `_lint-symvision` passed once I opened the missing `sase-bob` checkout.

**Full check:** every lint stage passed, and so did all 10,825 selected tests (8 skipped). It fails only because the temp-leak guard found two `release-cut-*` directories left behind by two tests in `tests/test_release_cut.py`. The same tests leave the same directories on a clean copy of master, so I left that alone and filed it as `sase-275`. Until it's fixed, any change whose selected tests include that file will fail the check.

The commit is declared, and the host will create it now that this turn is ending.
