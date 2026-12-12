# Chat History - ace-run (toobig-b9.test_escalation_stage.0)

- **TIMESTAMP:** 2026-12-12 14:05:55 EST
- **MODEL:** claude/opus
- **AGENT:** toobig-b9.test_escalation_stage.0

## Prompt

%auto
%id(test_escalation_stage.0, clan=toobig-b9)
%model:@medium
%queue(capacity=5)
#gh:gh_sase-org__sase Can you help me split the `tests/test_escalation_stage.py` file into multiple files? Use your best
%wait:toobig-b9.test_axe_chop_escalation.0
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

The file falls into three groups: staging conversion, incident resolution, and adoption fallback. I'll check for file-name references such as shard timings and for similar helpers before splitting.

All 16 tests pass and their bodies are unchanged. Next, the three lint gates, one at a time.

Symvision and mypy pass. `toobig` fails only on `tests/test_plan_escalation_stage.py` (1071 lines), which this split didn't touch. Now the full check.

The full check is green, so I'll submit the final declaration.

I split `tests/test_escalation_stage.py` (674 lines) into three test modules, all under 500 lines. All 16 tests still pass and their bodies are unchanged.

| File | Lines | Covers |
|---|---|---|
| `tests/test_escalation_stage.py` | 410 | Turning a question into an escalation: reserving, replaying, forwarding and losing the reservation race |
| `tests/test_escalation_stage_resolve.py` | 122 | The `maybe_resolve_escalation_incident` tests |
| `tests/test_escalation_stage_fallback.py` | 152 | Falling back to the human question gate when the escalation launch fails |

- **Shared helper:** all three modules need `_write_meta`, so it is now the public `write_stage_meta` in the existing `tests/_escalation_helpers.py`. The two other private helpers are only used by the staging tests, so they stayed in the original file.
- **Imports and monkeypatching:** no new module imports a `_private` name from another. Monkeypatch targets all point at `sase.*` modules, so none needed changing.

**Checks**
- `just _lint-symvision` and `just _lint-mypy` pass.
- `sase tool run check` passes.
- `just _lint-toobig` still fails, but only on `tests/test_plan_escalation_stage.py` (1071 lines, limit 1000). That file was already over the limit and isn't part of this split, so I left it alone. It needs its own split before that check goes green.

The changes are submitted for commit, which happens automatically after this turn ends.
