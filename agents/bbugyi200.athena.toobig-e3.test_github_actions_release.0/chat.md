# Chat History - ace-run (toobig-e3.test_github_actions_release.0)

- **TIMESTAMP:** 2026-12-28 07:41:56 EST
- **MODEL:** codex/gpt-6.3-astra
- **AGENT:** toobig-e3.test_github_actions_release.0

## Prompt

%id:toobig-e3.test_github_actions_release.0
%clan(toobig-e3, tribe=chop, summary=[[[bold #D75FFF]◆ TOOBIG SPLIT · 1 OF 6 FILES[/bold #D75FFF]
[bold #87D7FF]MISSION[/bold #87D7FF]
[dim #D7D7FF]Decompose oversized Python modules into focused, reviewable units[/dim #D7D7FF]
[dim #D7D7FF]without changing behavior.[/dim #D7D7FF]

[bold #87D7FF]TARGETS[/bold #87D7FF]
[#87D7FF]• 715  src/sase/ace/tui/modals/bead_preview_render.py cooled[/#87D7FF]
[#87D7FF]• 711  src/sase/doctor/checks_beads.py cooled[/#87D7FF]
[#87D7FF]• 753  tests/test_mobile_agent_kill_retry.py cooled[/#87D7FF]
[#87D7FF]• 739  tests/test_github_actions_release.py[/#87D7FF]
[#87D7FF]• 737  tests/test_axe_chop_doctor.py[/#87D7FF]
[#87D7FF]• 712  tests/fakey/_reboot_harness.py[/#87D7FF]

[dim #A8A8A8]2 scan roots · limits 1,000 / 850 / 700 · floor 700 · worst-first[/dim #A8A8A8]]])
%model:@medium
%auto
%queue(capacity=5)
#gh:gh_sase-org__sase Can you help me split the `tests/test_github_actions_release.py` file into multiple files? Use your best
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

I’ll inspect the test file, its imports, and its patch targets before choosing the split. I’ll use the SASE memory skill for the project’s testing guidance and the final declaration skill when the work is complete.

I found 37 collected cases, all covered by the original file’s `contract` marker. I’ll keep that file as pytest’s entry point and move related tests into private modules so the existing test IDs and contract manifest stay valid.

The split leaves 479 lines in the original file and 290 in the new evidence module. Pytest collected the same 37 case IDs in the same order. I also compared the function bodies and decorators against the original and found only the intended helper renames.

The release and setup tests passed, and the contract manifest still matches pytest’s selection. I also moved two setup-only helpers into their sole caller, so none of the touched files imports a private helper. The individual lint runs are underway.

The size lint passed. Symvision couldn’t find six references in `sase-bob`, all outside the changed tests. I’ll use the SASE repo skill to open the linked checkout and rerun Symvision.

Opening `sase-bob` brought the checkout up to date. The repository mypy run passed. I also ran mypy directly on the four changed test files, fixed the YAML typing issues it found, and confirmed all four now pass.

All three requested lints passed, including the Symvision rerun. All 201 GitHub Actions tests passed as well. I’ll run `sase tool run check` now.

The project check is queued behind two other runs on the shared host. I’ll keep watching this run through completion.

The check is now first in the queue. Both slots are still occupied.

The check started after about nine minutes in the queue. Formatting, Ruff, and mypy have passed so far.

The project check has passed the script, test-wait, shared utility, annotation, changelog, and terminology checks. No failures have surfaced.

All lint and validation stages passed. The check is running the scoped tests now. It also reported a nonblocking warning about the published `sase-core-rs` pin, which this test split leaves unchanged.

`sase tool run check` passed, including the scoped run across 93 test files. The working tree contains only the four intended test files. I’ll submit the SASE final declaration now.

Split the 739-line release test file into two modules.

| File | Lines |
|---|---:|
| `tests/test_github_actions_release.py` | 479 |
| `tests/_github_actions_release_evidence.py` | 290 |

Preserved the original public import path, all 37 pytest case IDs, and collection order. Shared helpers use public names, and no touched file imports private helpers.

**All requested checks passed**, including Symvision after refreshing `sase-bob`, mypy, toobig, and `sase tool run check`. All 201 GitHub Actions tests also passed.

The existing nonblocking `sase-core-rs` version warning remains unchanged.
