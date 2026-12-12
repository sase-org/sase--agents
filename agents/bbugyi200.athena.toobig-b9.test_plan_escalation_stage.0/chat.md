# Chat History - ace-run (toobig-b9.test_plan_escalation_stage.0)

- **TIMESTAMP:** 2026-12-12 14:17:13 EST
- **MODEL:** claude/opus
- **AGENT:** toobig-b9.test_plan_escalation_stage.0

## Prompt

%auto
%id(test_plan_escalation_stage.0, clan=toobig-b9)
%model:@medium
%queue(capacity=5)
#gh:gh_sase-org__sase Can you help me split the `tests/test_plan_escalation_stage.py` file into multiple files? Use your best
%wait:toobig-b9.test_escalation_stage.0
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

The 27 tests pass, and their bodies match the originals apart from the renamed helpers. Next I'll run the three lint gates, one at a time.

I split `tests/test_plan_escalation_stage.py` (1,071 lines) into four test modules and one helper module, all under 500 lines. All 27 tests are still there and pass.

| File | Lines | Contents |
|---|---|---|
| `tests/test_plan_escalation_stage.py` | 347 | Stage-time decisions, reserved replay, lineage forwarding |
| `tests/test_plan_escalation_propose.py` | 334 | `sase plan propose` turning a plan into an escalation |
| `tests/test_plan_escalation_fallback.py` | 213 | Falling back to the original plan when an escalation launch fails |
| `tests/test_plan_escalation_gate.py` | 162 | Escalation details carried through to the plan approval gate |
| `tests/_plan_escalation_helpers.py` | 86 | Shared helpers |

- **Behavior:** I compared the old and new code function by function. The only differences are the renamed helpers and one added docstring.
- **Shared helpers:** `_patch_core` and `_ESCALATE` are now `patch_plan_stage_core` and `ESCALATE_DECISION`. The old `_write_meta` was identical to the existing `write_stage_meta` in `tests/_escalation_helpers.py`, so the tests now use that.
- **Private names:** Helpers used by only one module stay private there, and no `_private` name is imported across the new modules.
- **Import path and monkeypatching:** The original module keeps its path and needed no facade, since nothing imports from it. The monkeypatch targets are unchanged because they all point at `sase.*` modules.
- **Repeated fixture:** The small automatic fixture that clears bead environment variables is repeated in each test module, as the other plan tests already do.

`just _lint-symvision`, `just _lint-mypy` and `just _lint-toobig` each passed, and so did `sase tool run check`. `toobig` still gives size warnings for two test files this change didn't touch. The change is declared for commit, and the host will commit it after this turn ends.
