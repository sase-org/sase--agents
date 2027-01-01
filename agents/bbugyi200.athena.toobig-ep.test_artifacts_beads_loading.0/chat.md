# Chat History - ace-run (toobig-ep.test_artifacts_beads_loading.0)

- **TIMESTAMP:** 2027-01-01 13:44:31 EST
- **MODEL:** claude/opus
- **AGENT:** toobig-ep.test_artifacts_beads_loading.0

## Prompt

%id:toobig-ep.test_artifacts_beads_loading.0
%clan(toobig-ep, tribe=chop, summary=[[[bold #D75FFF]◆ TOOBIG SPLIT · 1 OF 24 FILES[/bold #D75FFF]
[bold #87D7FF]MISSION[/bold #87D7FF]
[dim #D7D7FF]Decompose oversized Python modules into focused, reviewable units[/dim #D7D7FF]
[dim #D7D7FF]without changing behavior.[/dim #D7D7FF]

[bold #87D7FF]TARGETS[/bold #87D7FF]
[#87D7FF]• 782  src/sase/ace/tui/modals/approve_options_modal.py cooled[/#87D7FF]
[#87D7FF]• 765  src/sase/sdd/_artifact_link_event_store.py cooled[/#87D7FF]
[#87D7FF]• 755  src/sase/bead/followers.py cooled[/#87D7FF]
[#87D7FF]• 734  src/sase/memory/agents_view.py cooled[/#87D7FF]
[#87D7FF]• 723  src/sase/bead/cli_work_entry.py cooled[/#87D7FF]
[#87D7FF]• 721  src/sase/main/plan_direct_approval_run.py cooled[/#87D7FF]
[#87D7FF]• 720  src/sase/ace/tui/modals/project_management_rendering.py cooled[/#87D7FF]
[#87D7FF]• 709  src/sase/ace/tui/models/agent_associated_plan.py cooled[/#87D7FF]
[#87D7FF]• 709  src/sase/bead/epic_launch.py cooled[/#87D7FF]
[#87D7FF]• 708  src/sase/main/_reboot_terminal.py cooled[/#87D7FF]
[dim #A8A8A8]…and 14 more[/dim #A8A8A8]

[dim #A8A8A8]2 scan roots · limits 1,000 / 850 / 700 · floor 700 · worst-first[/dim #A8A8A8]]])
%model:@medium
%auto
%queue(capacity=0.5x)
#gh:gh_sase-org__sase Can you help me split the `tests/ace/tui/test_artifacts_beads_loading.py` file into multiple files? Use your best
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

The tests fall into three groups: local snapshots, external issue enrichment, and the source readers. `_stub_beads_project` is used only by the first group, so no shared helper module is needed.

The symvision errors all concern `sase-bob` references, so the linked checkout is probably missing or stale. I'll open it as you described and rerun.

All three lints pass. Next is the full check.

The check failed on two tests. Neither looks related to a tests-only split, but triage marked both NEW, so I need evidence. I'll rerun them alone, both with my change and on clean HEAD.

Both already have open beads: sase-29j for the footprint guard and sase-270 for the config lock. I'll read each to confirm it's the same root cause before adding evidence.

Both match exactly. I'll add corroboration and get the final context.

I split `tests/ace/tui/test_artifacts_beads_loading.py` into three files, all under 500 lines. However, `sase tool run check` still fails on two tests that this change didn't cause.

| File | Lines | Tests | Covers |
|---|---|---|---|
| `test_artifacts_beads_loading.py` | 445 | 7 | reading and grouping local beads, reuse and reload, errors, project scope |
| `test_artifacts_beads_loading_external.py` | 177 | 2 | external issue cache and links |
| `test_artifacts_beads_loading_sources.py` | 111 | 3 | triage gates and board reads |

Only the imports and the split itself changed; the test code is the same line for line. The one shared helper, `_stub_beads_project`, is used only in the original file and stays there, so nothing private crosses modules. Monkeypatch targets are unchanged.

**Checks**
- **Split tests:** all 12 pass.
- **Lints:** `_lint-symvision`, `_lint-mypy` and `_lint-toobig` all pass. Symvision first needed the missing `sase-bob` checkout opened.
- **Full check:** 76,198 tests passed and 2 failed:
  - **`test_tui_app_import_stays_under_startup_budget`:** already broken on master. It fails on the clean tree with the same byte count (11,368,802 against a cap of 11,366,949).
  - **`test_a_lost_command_continues_its_agent_in_this_boot`:** a flaky `.git/config` lock collision. It passed in all four reruns, two with the split and two without.

Both failures already had open beads, `sase-29j` and `sase-270`, so I added this run's evidence there. The split is submitted for the host to commit when this turn ends.
