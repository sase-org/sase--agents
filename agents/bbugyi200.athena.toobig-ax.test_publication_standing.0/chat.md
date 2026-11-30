# Chat History - ace-run (toobig-ax.test_publication_standing.0)

- **TIMESTAMP:** 2026-11-30 08:49:21 EST
- **MODEL:** muse/muse-spark-1.3-contributor
- **AGENT:** toobig-ax.test_publication_standing.0

## Prompt

%auto
%id(test_publication_standing.0, clan=toobig-ax)
%model:@medium
%queue(capacity=5)
#gh:gh_sase-org__sase Can you help me split the `tests/agents_sync/test_publication_standing.py` file into multiple files? Use your best
%wait:toobig-ax.attention_inbox.0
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

Split done. `test_publication_standing.py` (716 lines) is now a 35-line facade re-exporting all 12 test functions; the bodies live in two private modules plus one shared helper, each ≤500 lines:

- [helpers](tests/agents_sync/_publication_standing_helpers.py) (55 lines): public `freeze_clock`, `quiet_refby`, `run_one_project`, `standing_rows`
- [backoff tests](tests/agents_sync/_publication_standing_backoff.py) (300 lines): grace/backoff/escalation/clearing
- [failure tests](tests/agents_sync/_publication_standing_failures.py) (406 lines): failure kinds (with its own private `_selection_job`), store quarantine/legacy, dismissal, chop grammar, row-scoped
- [facade](tests/agents_sync/test_publication_standing.py): only public `test_*` re-exports, no `_private` names; no `_`-prefixed imports across the new modules

Verified: 19/19 tests pass at the original import path, `just _lint-symvision`, `just _lint-mypy`, and `just _lint-toobig` each pass, ruff check/format clean, and `sase tool run check` succeeded.
