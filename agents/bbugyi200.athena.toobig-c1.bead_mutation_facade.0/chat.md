# Chat History - ace-run (toobig-c1.bead_mutation_facade.0)

- **TIMESTAMP:** 2026-12-22 10:35:48 EST
- **MODEL:** claude/opus
- **AGENT:** toobig-c1.bead_mutation_facade.0

## Prompt

%id:toobig-c1.bead_mutation_facade.0
%clan(toobig-c1, tribe=chop, summary=[[[bold #D75FFF]◆ TOOBIG SPLIT · 1 OF 48 FILES[/bold #D75FFF]
[bold #87D7FF]MISSION[/bold #87D7FF]
[dim #D7D7FF]Decompose oversized Python modules into focused, reviewable units[/dim #D7D7FF]
[dim #D7D7FF]without changing behavior.[/dim #D7D7FF]

[bold #87D7FF]TARGETS[/bold #87D7FF]
[bold #FFAF5F]◆ 965  src/sase/ace/tui/modals/statistics_pane_rendering.py cooled[/bold #FFAF5F]
[bold #FFAF5F]◆ 857  tests/test_updates_indicator.py cooled[/bold #FFAF5F]
[#87D7FF]• 831  src/sase/sdd/evidence_resolution.py cooled[/#87D7FF]
[#87D7FF]• 809  src/sase/core/bead_mutation_facade.py[/#87D7FF]
[#87D7FF]• 795  src/sase/finalizers/commit_expectation_settlement.py[/#87D7FF]
[#87D7FF]• 767  src/sase/snippet/mutation.py[/#87D7FF]
[#87D7FF]• 764  src/sase/workflows/commit/workflow_resume.py[/#87D7FF]
[#87D7FF]• 752  src/sase/bead/attachments/task_import.py[/#87D7FF]
[#87D7FF]• 746  src/sase/scripts/sase_chop_epic_rearm.py[/#87D7FF]
[#87D7FF]• 744  src/sase/main/parser_artifact.py[/#87D7FF]
[dim #A8A8A8]…and 38 more[/dim #A8A8A8]

[dim #A8A8A8]2 scan roots · limits 1,000 / 850 / 700 · floor 700 · worst-first[/dim #A8A8A8]]])
%model:@medium
%auto
%queue(capacity=5)
#gh:gh_sase-org__sase Can you help me split the `src/sase/core/bead_mutation_facade.py` file into multiple files? Use your best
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

The AST comparison shows all 40 definitions are identical apart from the three helper renames. Now the lints and the closest tests.

Mypy and toobig pass. Symvision only failed because the `sase-bob` checkout is missing, so I'll open that while the affected tests run in parallel.

Two tests in `test_bead_mutation_operations.py` failed, probably because they patch names on the facade. I'll look at those while opening `sase-bob`.

The shell aliases `run`, so nothing executed. I'll put this in a bash script instead.

The full check passes. Last step is the required SASE final declaration.

I split `bead_mutation_facade.py` (809 lines) into six private modules. The original file is now a 96-line facade that only re-exports public names, so existing imports still work. `_lint-symvision`, `_lint-mypy`, `_lint-toobig` and `sase tool run check` all pass.

| Module in `src/sase/core/` | Contents | Lines |
|---|---|---|
| `_bead_mutation_crud.py` | store init and export, create, update, remove, patch-name aliases | 244 |
| `_bead_mutation_lifecycle.py` | snooze, return, close, failed-close recovery, reopen, readiness | 193 |
| `_bead_mutation_links.py` | links and dependencies | 135 |
| `_bead_mutation_claims.py` | agent claims, epic preclaims | 101 |
| `_bead_mutation_evidence.py` | notes and +1 reports | 93 |
| `_bead_mutation_shared.py` | store write guard, Rust error mapping, issue decoding | 79 |

- **Behavior:** I compared all 40 functions, classes and constants with the original. They are identical except for three shared helpers that lost their leading underscore: `guard_bead_store_write`, `call_issue_operation` and `issue_payload`. No private names are imported across the new modules.
- **`__all__` additions:** the original list left out `edit_note`, `plus_one` and `remove_note`, even though they are public and defined in that file. I added them so the facade keeps exporting them.
- **Tests:** two test files patched internals on the facade, so I pointed those patches at the modules that now own the code: `test_bead_create_initial_attachments.py` and `test_bead_mutation_operations.py`.
- **`sase-bob`:** symvision first failed because this checkout was missing, so I opened it as you described. I made no changes there.

The commit is declared, and SASE will create it now that this turn is ending.
