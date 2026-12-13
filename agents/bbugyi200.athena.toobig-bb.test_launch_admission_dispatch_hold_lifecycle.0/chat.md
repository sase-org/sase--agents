# Chat History - ace-run (toobig-bb.test_launch_admission_dispatch_hold_lifecycle.0)

- **TIMESTAMP:** 2026-12-13 08:16:57 EST
- **MODEL:** muse/muse-spark-1.3-contributor
- **AGENT:** toobig-bb.test_launch_admission_dispatch_hold_lifecycle.0

## Prompt

%id(test_launch_admission_dispatch_hold_lifecycle.0, clan=toobig-bb)
%model:@medium
%auto
%queue(capacity=5)
#gh:gh_sase-org__sase Can you help me split the `tests/test_launch_admission_dispatch_hold_lifecycle.py` file into multiple files? Use your best
%wait:toobig-bb.test_tui_key_seams.0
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

Split done and verified.

What changed: [test_launch_admission_dispatch_hold_lifecycle.py](/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/tests/test_launch_admission_dispatch_hold_lifecycle.py) (813 lines) is now a 51-line facade re-exporting all 15 public tests with `__test__ = False`. The tests live in four new modules, each under 500 lines: [hold_reanchor](/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/tests/test_launch_admission_dispatch_hold_reanchor.py) (193), [hold_release](/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/tests/test_launch_admission_dispatch_hold_release.py) (99), [hold_proc](/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/tests/test_launch_admission_dispatch_hold_proc.py) (139), [hold_sibling](/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/tests/test_launch_admission_dispatch_hold_sibling.py) (440).

Helpers: `_write_launch_request` moved into the reanchor module (its only user); `_sibling_waits_on` moved into the sibling module (its only users). No `_`-prefixed name is imported across modules; shared helpers stay imported as public names from the already-private `tests._launch_admission_helpers`. Patch targets are unchanged source paths, so monkeypatch/mock targets keep working.

Verification observed: new-module pytest run 18 passed; `just _lint-symvision`, `just _lint-mypy`, `just _lint-toobig` each exit 0 (toobig no longer flags the split file); ruff check and format clean; `sase tool run check` succeeded.
