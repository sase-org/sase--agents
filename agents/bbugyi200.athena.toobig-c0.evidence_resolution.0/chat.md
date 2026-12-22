# Chat History - ace-run (toobig-c0.evidence_resolution.0)

- **TIMESTAMP:** 2026-12-22 09:55:26 EST
- **MODEL:** claude/opus
- **AGENT:** toobig-c0.evidence_resolution.0

## Prompt

%id:toobig-c0.evidence_resolution.0
%clan(toobig-c0, tribe=chop, summary=[[[bold #D75FFF]◆ TOOBIG SPLIT · 1 OF 48 FILES[/bold #D75FFF]
[bold #87D7FF]MISSION[/bold #87D7FF]
[dim #D7D7FF]Decompose oversized Python modules into focused, reviewable units[/dim #D7D7FF]
[dim #D7D7FF]without changing behavior.[/dim #D7D7FF]

[bold #87D7FF]TARGETS[/bold #87D7FF]
[bold #FFAF5F]◆ 965  src/sase/ace/tui/modals/statistics_pane_rendering.py cooled[/bold #FFAF5F]
[bold #FFAF5F]◆ 857  tests/test_updates_indicator.py cooled[/bold #FFAF5F]
[#87D7FF]• 831  src/sase/sdd/evidence_resolution.py[/#87D7FF]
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
#gh:gh_sase-org__sase Can you help me split the `src/sase/sdd/evidence_resolution.py` file into multiple files? Use your best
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

Baseline is green (18 passed). The method bodies move mechanically by line range, so they stay byte-identical apart from renamed receivers.

The owner-records range is off by one. I'll get the exact lines.

The only differences are the intended ones: the passed-in key, runner and timeout, plus the extracted inventory reload. Next are the three lints, run individually.

mypy and toobig pass. Symvision's only errors are `sase-bob` pragmas in files I didn't touch, which points to a missing or stale linked checkout. I'll check its state and load the repo skill.

The linked checkout is missing, as you predicted. I'll open it while the resolver tests rerun, then run symvision once both finish, because its setup step reinstalls plugins into the shared venv.

Symvision passes now. Before the final `sase tool run check`, I'll see whether it supports running its stages in parallel, and how busy this shared host is.

`check` is one recorded pipeline whose stages run in order, so the only part that could go faster is the scoped test lane. I'll look for a supported parallelism setting before starting it.

The check passes at every stage. I'll clean up my scratch files, confirm the final diff and get the finalizer context.

I split `src/sase/sdd/evidence_resolution.py` (831 lines) into six files, the largest of which is 296 lines. Behavior is unchanged, and the commit is declared, so the host will create it when this turn ends.

| File in `src/sase/sdd/` | Lines | Contents |
|---|---|---|
| `evidence_resolution.py` | 296 | `resolve_evidence_items`, the two public constants, and `_EvidenceResolver` (resolution rounds and per-item dispatch) |
| `_evidence_resolution_batch.py` | 182 | `EvidenceBatch`: the shared deadline, cached stores, links and inventories, and the document and commit checks |
| `_evidence_resolution_fetches.py` | 121 | `EvidenceFetches`: parallel fetching of stale clones |
| `_evidence_resolution_mentions.py` | 113 | Finding references and project prefixes in evidence text |
| `_evidence_resolution_targets.py` | 203 | Document and commit resolution across projects |
| `_evidence_resolution_types.py` | 52 | `EvidenceProject` and the result-row builder |

- **Imports:** the public import path is the same, and no `_private` name is imported between the new modules.
- **Tests:** no test changes were needed. `_EvidenceResolver` is still defined and used only in the original module, and the one relevant monkeypatch targets `sase.artifact_cli.resolve`.
- **Same logic:** I compared each moved function with the original, ignoring renames. The only differences were `fetch_deferred` taking its inputs as arguments and the inventory reload becoming its own method.

**Checks:**
- `just _lint-mypy` and `just _lint-toobig` passed.
- `just _lint-symvision` first failed because the `sase-bob` checkout was missing. It passed after I opened that repo, which I did not modify.
- `sase tool run check` passed every stage, including the scoped tests.
