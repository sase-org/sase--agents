# Chat History - ace-run (toobig-bi.snipstop_facade.0)

- **TIMESTAMP:** 2026-12-21 18:38:21 EST
- **MODEL:** grok/grok-4.6
- **AGENT:** toobig-bi.snipstop_facade.0

## Prompt

%id:toobig-bi.snipstop_facade.0
%clan(toobig-bi, tribe=chop, summary=[[[bold #D75FFF]◆ TOOBIG SPLIT · 1 OF 58 FILES[/bold #D75FFF]
[bold #87D7FF]MISSION[/bold #87D7FF]
[dim #D7D7FF]Decompose oversized Python modules into focused, reviewable units[/dim #D7D7FF]
[dim #D7D7FF]without changing behavior.[/dim #D7D7FF]

[bold #87D7FF]TARGETS[/bold #87D7FF]
[bold #FFAF5F]◆ 965  src/sase/ace/tui/modals/statistics_pane_rendering.py cooled[/bold #FFAF5F]
[bold #FFAF5F]◆ 918  src/sase/core/snipstop_facade.py[/bold #FFAF5F]
[bold #FFAF5F]◆ 871  src/sase/bead/work_sase_block.py[/bold #FFAF5F]
[bold #FFAF5F]◆ 865  src/sase/agents_sync/publication_planning.py[/bold #FFAF5F]
[bold #FFAF5F]◆ 964  tests/test_bead/test_task_image_import.py[/bold #FFAF5F]
[bold #FFAF5F]◆ 939  tests/agents_sync/test_inventory_scope.py[/bold #FFAF5F]
[bold #FFAF5F]◆ 933  tests/test_commit_expectation_acceptance.py[/bold #FFAF5F]
[bold #FFAF5F]◆ 928  tests/ace/tui/test_statistics_view_number_select.py[/bold #FFAF5F]
[bold #FFAF5F]◆ 923  tests/test_legend_e2e_integration.py[/bold #FFAF5F]
[bold #FFAF5F]◆ 901  tests/test_monitor_wait_dependency_live_receipt.py[/bold #FFAF5F]
[dim #A8A8A8]…and 48 more[/dim #A8A8A8]

[dim #A8A8A8]2 scan roots · limits 1,000 / 850 / 700 · floor 700 · worst-first[/dim #A8A8A8]]])
%model:@medium
%auto
%queue(capacity=5)
#gh:gh_sase-org__sase Can you help me split the `src/sase/core/snipstop_facade.py` file into multiple files? Use your best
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

I'll start by reading the split constraints, the current facade, and the lint/test notes so the new modules stay under 500 lines and keep public imports working.

I'll pull the rest of the facade, the lint notes, and how tests import it so the split matches existing conventions.

I'll look at a recent facade split and the tests that exercise snipstop helpers so the new modules follow the same pattern.

I'll split the facade into models, catalog, and mutations modules, then keep `snipstop_facade.py` as the public re-export.

I need to import `SnippetTriggerValidation` in the catalog module so the return annotation type-checks.

Formatting is clean. Next I’ll run the three requested lints separately.

Mypy and toobig passed. Symvision failed on existing sase-bob pragmas, not on the split files. I'll confirm the new modules import cleanly, then run the full check.

The linked `sase-bob` checkout is missing, which is why Symvision failed. I'll open it and rerun that lint.

Symvision is clean on the split files. The remaining unused-symbol hits are in unrelated modules. I'll run `sase tool run check` next.

Check failed on unused symbols in files I did not touch. I'll run the snipstop tests next, then file those leftover issues as a task bead.

I'll pick up from the split that's already in place: confirm the files, finish leftover-task filing, then submit the final declaration.

I'll verify the split files and remaining work, then finish bead filing and the final declaration.

Split files are in place. Next I’ll confirm the public API and private-name rules, then search for duplicate leftover-task beads.

Public API and private-name rules look sound. I’ll inspect the leftover unused-public symbols and in-progress epics, then file the leftover work.

The leftover symbols are already owned by `sase-22l.1`. I’ll corroborate that, then re-run the required lints and targeted tests.

Individual lints match the earlier result: mypy and toobig are clean, Symvision still flags the five leftover names. Running the required full check next.

Split `src/sase/core/snipstop_facade.py` into four modules, each under 500 lines. `sase.core.snipstop_facade` stays the public import path.

**Layout**
- `src/sase/core/snipstop_facade.py` (85) — re-exports public names only
- `src/sase/core/_snipstop_models.py` (169) — shared wire types with public names
- `src/sase/core/snipstop_catalog.py` (365) — load, lookup, path resolution
- `src/sase/core/snipstop_mutations.py` (449) — plan/apply YAML mutations

Private helpers (`_decode_catalog_entry`, `_upsert_request`, `_plan_mutation`, …) stay `_`-prefixed in the one module that uses them. Shared types live as public names in the already-private `_snipstop_models` module.

**Verification**
- 79 snipstop-related tests passed, including the `sase.core.snipstop_facade.retry_snipstop_chezmoi_apply` monkeypatch
- Import identity with `snippet_catalog_facade.load_snipstop_catalog` holds
- `just _lint-mypy` and `just _lint-toobig` passed
- Opened linked `sase-bob` so Symvision URI pragmas resolve
- `just _lint-symvision` and `sase tool run check` (`52bd8399f36a77c8812e14189966805a`) fail on five unused-public names in files this split did not touch: `provider_badge_markup`, `projected_detail_row_version`, `EvidenceResolver`, `default_tracking_tip`, `path_at_tip`

**Leftovers**
Those five names are already the `sase-22l.1` master-green work. Recorded independent reproduction on `sase-22l` and +1 on `sase-21y` for the two ACE leftovers.
