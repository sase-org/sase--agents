# Chat History - ace-run (toobig-b9.plan_propose_handler.0)

- **TIMESTAMP:** 2026-12-12 09:14:50 EST
- **MODEL:** claude/opus
- **AGENT:** toobig-b9.plan_propose_handler.0

## Prompt

%auto
%id(plan_propose_handler.0, clan=toobig-b9)
%model:@medium
%queue(capacity=5)
#gh:gh_sase-org__sase Can you help me split the `src/sase/main/plan_propose_handler.py` file into multiple files? Use your best
%wait:toobig-b9.escalation_stage.0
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

The check was killed by a SIGTERM partway through, so that run proves nothing. I'll find out why before rerunning it.

The record says `stop_requested`, and it also shows `DIRTY 5 -> 0`. That could mean my working-tree changes are gone, so I'm checking that first.

My changes are intact. The log doesn't say who requested the stop, and no stage had failed before it, so I'm rerunning the check once.

The full check passes. Last step is the final declaration.

I split `src/sase/main/plan_propose_handler.py` (764 lines) into three files, and `sase tool run check` passes. `just _lint-toobig` still fails, but only on two oversized files this split didn't touch.

| File | Lines | Contents |
|---|---|---|
| `plan_propose_handler.py` | 369 | The `sase plan propose` command flow, plus helpers only it uses |
| `_plan_propose_archive.py` | 299 | Formatting, stamping and archiving drafts, publishing their links, and the fallback archive used by escalation |
| `_plan_propose_validation.py` | 129 | Plan-text validation and the check that formatting didn't change the plan's meaning |

- **Behavior:** I compared every function, class and constant with the original, and only four names differ. Those helpers are now used across modules, so they lost their leading underscore.
- **Imports:** the original path still exports `handle_plan_propose_command`, `archive_fallback_plan_draft` and `PlanArchiveError`. No `_private` name is imported across the new modules.
- **Tests:** I updated the six patch targets, in `test_plan_propose_staging.py` and `test_plan_command_handler_formatting.py`.

**Lint and check results**
- **Passing:** `just _lint-symvision` and `just _lint-mypy` both pass.
- **`just _lint-toobig`:** it fails on `src/sase/scripts/sase_chop_escalation_chop.py` (1051 lines). That stops the recipe before it scans `tests/`, so I ran that half directly and found `tests/test_plan_escalation_stage.py` (1038 lines). I left both alone.
- **`sase tool run check`:** the first run was stopped partway by an outside stop request, and the log doesn't say who sent it. No stage had failed by then, and the rerun passed in full.

The commit is declared, and SASE will create it once this turn ends.
