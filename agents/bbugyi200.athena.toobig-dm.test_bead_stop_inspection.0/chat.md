# Chat History - ace-run (toobig-dm.test_bead_stop_inspection.0)

- **TIMESTAMP:** 2026-12-25 07:51:04 EST
- **MODEL:** grok/grok-4.6
- **AGENT:** toobig-dm.test_bead_stop_inspection.0

## Prompt

%id:toobig-dm.test_bead_stop_inspection.0
%clan(toobig-dm, tribe=chop, summary=[[[bold #D75FFF]◆ TOOBIG SPLIT · 1 OF 1 FILE[/bold #D75FFF]
[bold #87D7FF]MISSION[/bold #87D7FF]
[dim #D7D7FF]Decompose oversized Python modules into focused, reviewable units[/dim #D7D7FF]
[dim #D7D7FF]without changing behavior.[/dim #D7D7FF]

[bold #87D7FF]TARGETS[/bold #87D7FF]
[#87D7FF]• 753  tests/test_bead_stop_inspection.py[/#87D7FF]

[dim #A8A8A8]2 scan roots · limits 1,000 / 850 / 700 · floor 700 · worst-first[/dim #A8A8A8]]])
%model:@medium
%auto
%queue(capacity=5)
#gh:gh_sase-org__sase Can you help me split the `tests/test_bead_stop_inspection.py` file into multiple files? Use your best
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

I'll start by reading the split constraints, the lint notes, and the current test file so the split stays under 500 lines without changing behavior.

The original file is 753 lines; I’ll inspect its structure and a recent split so the new modules match existing conventions.

I'll check how nearby bead-stop tests were split and whether helpers already exist for this inspection module.

I'll put shared helpers in a private module and split the tests into two files, with the original path as a facade.

Writing the helper module, the two test modules, and the facade next.

Files are formatted and under 500 lines. Next I’ll run the three lints the split requires.

Symvision failed on the linked `sase-bob` checkout. I’ll open that repo and rerun the lint.

The three lints passed. I’ll collect and run the split tests, then run the full `sase tool run check`.

All 47 tests passed. Next I’ll run `just fix`, then `sase tool run check`.

Split `tests/test_bead_stop_inspection.py` into focused modules, each under 500 lines, and kept the original public import path.

**Layout**
- `tests/test_bead_stop_inspection.py` — facade (`__test__ = False`) re-exporting `look`, `only`, `keys`, and every test
- `tests/_bead_stop_inspection_helpers.py` — shared public `look` and `only`
- `tests/test_bead_stop_inspection_finds.py` — discovery, index trust, unreadable stores, empty cancels; owns `keys`
- `tests/test_bead_stop_inspection_states.py` — turn states, landed commits, looking is a no-op; keeps private `_files`

No new module imports a `_`-prefixed name. `_files` stays private in the one module that uses it.

**Checks**
- `just _lint-symvision` — opened the missing `sase-bob` checkout, then passed
- `just _lint-mypy` — passed
- `just _lint-toobig` — passed
- 47 inspection tests passed (no double collection)
- `sase tool run check` — passed, including scoped tests
