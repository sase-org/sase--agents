# Chat History - ace-run (toobig-b8.document_view.0)

- **TIMESTAMP:** 2026-12-10 10:53:23 EST
- **MODEL:** grok/grok-4.6
- **AGENT:** toobig-b8.document_view.0

## Prompt

%id:toobig-b8.document_view.0
%clan(toobig-b8, tribe=chop, summary=[[[bold #D75FFF]◆ TOOBIG SPLIT · 1 FILE[/bold #D75FFF]
[bold #87D7FF]MISSION[/bold #87D7FF]
[dim #D7D7FF]Decompose oversized Python modules into focused, reviewable units[/dim #D7D7FF]
[dim #D7D7FF]without changing behavior.[/dim #D7D7FF]

[bold #87D7FF]TARGETS[/bold #87D7FF]
[#87D7FF]• 758  src/sase/ace/tui/widgets/decks/document_view.py[/#87D7FF]

[dim #A8A8A8]2 scan roots · limits 1,000 / 850 / 700 lines · sequential queue[/dim #A8A8A8]]])
%model:@medium
%auto
%queue(capacity=5)
#gh:gh_sase-org__sase Can you help me split the `src/sase/ace/tui/widgets/decks/document_view.py` file into multiple files? Use your best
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

I'll split `document_view.py` into smaller modules while preserving public imports. First I'll read the ACE and lint notes, then inspect the file and its tests.

I'll inspect the file, similar splits, and tests so the new modules stay under 500 lines and keep public imports working.

The file is 758 lines, so I’ll study its structure and nearby split patterns next.

I'll extract mixins with a script so method bodies stay identical, then rewrite the facade.

Formatting passed. Next I’ll run the three lints the split requires.

Mypy is right that the spread mixin has no superclass for `_publish_section_layout`. I’ll mark that `super()` call the same way other mixins do.

Split `document_view.py` (758 lines) into three modules, all under 500 lines, without changing behavior or the public import path.

**Layout**
- `document_view.py` (120 lines) — facade that still exports `CardDocumentView`
- `document_view_spread.py` (275 lines) — spread queries, anchors, and deferred scroll landing
- `document_view_show.py` (441 lines) — `show_card`, `show_document`, and the spread-document render

`from sase.ace.tui.widgets.decks.document_view import CardDocumentView` still works. The facade re-exports only that public name. Mixins talk through `self`; no `_`-prefixed names are imported across the new modules. Tests that subclass or call methods on `CardDocumentView` did not need retargeting.

**Verification**
- `just _lint-symvision` — pass
- `just _lint-mypy` — pass after a `type: ignore[misc]` on the spread mixin’s `super()._publish_section_layout` (the mixin has no typed superclass for that override)
- `just _lint-toobig` — pass
- `sase tool run check` — succeeded (`3dd4b61e1f34131064f53363e469e3f5`), including scoped tests
