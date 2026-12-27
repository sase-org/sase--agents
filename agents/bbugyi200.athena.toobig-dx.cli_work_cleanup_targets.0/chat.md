# Chat History - ace-run (toobig-dx.cli_work_cleanup_targets.0)

- **TIMESTAMP:** 2026-12-27 08:32:32 EST
- **MODEL:** claude/opus
- **AGENT:** toobig-dx.cli_work_cleanup_targets.0

## Prompt

%id:toobig-dx.cli_work_cleanup_targets.0
%clan(toobig-dx, tribe=chop, summary=[[[bold #D75FFF]◆ TOOBIG SPLIT · 1 OF 2 FILES[/bold #D75FFF]
[bold #87D7FF]MISSION[/bold #87D7FF]
[dim #D7D7FF]Decompose oversized Python modules into focused, reviewable units[/dim #D7D7FF]
[dim #D7D7FF]without changing behavior.[/dim #D7D7FF]

[bold #87D7FF]TARGETS[/bold #87D7FF]
[#87D7FF]• 722  src/sase/ace/tui/widgets/decks/panel_files.py cooled[/#87D7FF]
[#87D7FF]• 715  src/sase/bead/cli_work_cleanup_targets.py[/#87D7FF]

[dim #A8A8A8]2 scan roots · limits 1,000 / 850 / 700 · floor 700 · worst-first[/dim #A8A8A8]]])
%model:@medium
%auto
%queue(capacity=5)
#gh:gh_sase-org__sase Can you help me split the `src/sase/bead/cli_work_cleanup_targets.py` file into multiple files? Use your best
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

The system Python (3.11) can't parse `type` statements, so I'll rerun the equivalence check with the venv's Python, along with the three lints.

All 673 targeted tests pass. The last step is the full check, which is one declared command, so it runs whole. While it runs I'll load the finalizer instructions.

I split `src/sase/bead/cli_work_cleanup_targets.py` (715 lines) into three private modules behind a small facade, and behavior is unchanged. `sase tool run check` still exits 1, on three disk-footprint tests that it labels as already known.

| File in `src/sase/bead/` | Lines | Contents |
|---|---|---|
| `cli_work_cleanup_targets.py` | 39 | Facade that re-exports the seven public names |
| `_cli_work_cleanup_targets_views.py` | 166 | Lookups in agent artifacts and the name registry |
| `_cli_work_cleanup_targets_record.py` | 337 | Classifies one artifact record or stale registry entry |
| `_cli_work_cleanup_targets_slot.py` | 248 | Classifies every owner behind a slot, including sessions and clans |

- **Behavior:** all 26 definitions match the originals exactly, apart from three renames.
- **Renames:** `AgentOwnerView`, `normalized_path_key` and `record_agent_name` lost their leading underscore because more than one new module uses them. The facade does not export them.
- **Tests:** no test files changed. The existing monkeypatch targets still work because callers import from the facade.

**Checks**
- **Lints:** `_lint-mypy` and `_lint-toobig` passed. `_lint-symvision` passed once I opened the missing `sase-bob` checkout.
- **Full check:** every lint stage passed, and so did 71,801 tests. The three failures are all in `tests/core/test_disk_footprint_inventory.py`. The check's verdict was `no_new_failures`, and it lists `sase-21i` as the possible owner.

The commit is declared, and the host will create it now that this turn is ending.
