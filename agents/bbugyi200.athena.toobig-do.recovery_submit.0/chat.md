# Chat History - ace-run (toobig-do.recovery_submit.0)

- **TIMESTAMP:** 2026-12-26 09:50:31 EST
- **MODEL:** claude/opus
- **AGENT:** toobig-do.recovery_submit.0

## Prompt

%id:toobig-do.recovery_submit.0
%clan(toobig-do, tribe=chop, summary=[[[bold #D75FFF]◆ TOOBIG SPLIT · 1 OF 2 FILES[/bold #D75FFF]
[bold #87D7FF]MISSION[/bold #87D7FF]
[dim #D7D7FF]Decompose oversized Python modules into focused, reviewable units[/dim #D7D7FF]
[dim #D7D7FF]without changing behavior.[/dim #D7D7FF]

[bold #87D7FF]TARGETS[/bold #87D7FF]
[#87D7FF]• 733  src/sase/bead/recovery_submit.py[/#87D7FF]
[#87D7FF]• 750  tests/test_agent_compact_row_adapters.py[/#87D7FF]

[dim #A8A8A8]2 scan roots · limits 1,000 / 850 / 700 · floor 700 · worst-first[/dim #A8A8A8]]])
%model:@medium
%auto
%queue(capacity=5)
#gh:gh_sase-org__sase Can you help me split the `src/sase/bead/recovery_submit.py` file into multiple files? Use your best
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

Mypy, toobig and the 134 affected tests pass. Symvision only complains about pragmas that point at `sase-bob`, so I'm checking whether that checkout is missing and loading the repo skill to open it.

The checkout is missing, so I'm opening it and rerunning symvision.

`sase tool run check` passed on every stage, including the test lane. I'm removing my two temp scripts and submitting the final declaration.

I split `src/sase/bead/recovery_submit.py` (755 lines) into six private modules plus a facade. The largest is 223 lines. All three lints and `sase tool run check` pass.

| Module in `src/sase/bead/` | Lines | Contents |
|---|---|---|
| `recovery_submit.py` | 109 | Facade that re-exports the same public names in `__all__` |
| `_recovery_submit_types.py` | 117 | Environment variable names, outcome and reason constants, dataclasses, guard error |
| `_recovery_submit_identity.py` | 78 | Proc IDs, request fingerprints, claim matching, owner machine |
| `_recovery_submit_guard.py` | 134 | Launch guards |
| `_recovery_submit_permit.py` | 223 | Shared path that publishes a claim, then submits or replays its proc |
| `_recovery_submit_zombie.py` | 131 | `submit_recovery_launch` and its request builder |
| `_recovery_submit_rearm.py` | 138 | `submit_rearm_launch` and its request builder |

- **Behavior:** I compared every moved definition with the original. The only differences are the renames and one added docstring. No production caller changed.
- **Renames:** Helpers needed by more than one new module now have public names inside the private modules, such as `recovery_proc_id` and `publish_then_submit`. Helpers used by one module kept their `_` prefix, and no `_` name is imported across the new modules.
- **Tests:** Five test files now import or patch internals in the module that owns them. Three of them had been importing `RecoveryClaim` through `recovery_submit`, though it was never in `__all__`. They now import it from `sase.core.recovery_facade`, and the old path no longer provides it.
- **Checks:** `_lint-symvision` first failed because the `sase-bob` checkout was missing, and passed once I opened it.

The commit is declared, and the host will create it now that this turn is over.
