# Chat History - ace-run (toobig-b9.sase_chop_escalation_chop.0)

- **TIMESTAMP:** 2026-12-12 09:33:10 EST
- **MODEL:** claude/opus
- **AGENT:** toobig-b9.sase_chop_escalation_chop.0

## Prompt

%auto
%id(sase_chop_escalation_chop.0, clan=toobig-b9)
%model:@medium
%queue(capacity=5)
#gh:gh_sase-org__sase Can you help me split the `src/sase/scripts/sase_chop_escalation_chop.py` file into multiple files? Use your best
%wait:toobig-b9.plan_propose_handler.0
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

The split is written and no lines were lost, so I'm now retargeting the tests' monkeypatches to the modules that own each helper.

All three gates are clean for the files I touched. The one remaining `toobig` error is `tests/test_plan_escalation_stage.py`, which this split didn't change. Next is the full check.

The check passed. I'll finish with the required SASE declaration.

I split `sase_chop_escalation_chop.py` (1,051 lines) into a 222-line script plus six private modules, the largest 367 lines. Function bodies moved unchanged apart from dropping the leading `_` on names that are now shared. `sase tool run check` passed. `just _lint-symvision` and `just _lint-mypy` also pass, but `just _lint-toobig` still fails on a file this split didn't touch.

| Module in `src/sase/scripts/` | Lines | Contents |
|---|---|---|
| `sase_chop_escalation_chop.py` | 222 | the bounded pass, cursor saving, chop registration, `main` |
| `_escalation_chop_reconcile.py` | 367 | the incident loop, per-incident reconciliation, strand outcomes |
| `_escalation_chop_successor.py` | 139 | finding the newest agent in an escalation chain, detecting lost successors |
| `_escalation_chop_reserved.py` | 131 | settling reserved non-strand incidents that were never adopted |
| `_escalation_chop_strand.py` | 108 | forwarding re-stranded work, reserving and launching an escalation |
| `_escalation_chop_transitions.py` | 108 | publishing boundaries, recording failures, launching reserved incidents |
| `_escalation_chop_common.py` | 64 | counters, timestamp helpers, the settlement grace period |

- **Imports:** `CHOP_NAME`, `main` and the `pyproject.toml` entry points work from the same path. No `_private` names are re-exported or imported between the new modules.
- **Tests:** I pointed the monkeypatches in `tests/test_axe_chop_escalation.py` and `tests/test_escalation_publish.py` at the modules that now own each helper. No assertions changed.
- **Remaining `toobig` failure:** `tests/test_plan_escalation_stage.py` has 1,038 lines against the 1,000 limit. The error was hidden before because the gate stopped at the `src` violation this split fixes.
- **Unused constants:** `_TERMINAL_STATES` and `_NON_STRAND_RESERVED_TRIGGERS` were already unused in the original script. I left them there to keep this a pure move, and they can be deleted.

The commit is declared, and SASE will create it now that the turn is ending.
