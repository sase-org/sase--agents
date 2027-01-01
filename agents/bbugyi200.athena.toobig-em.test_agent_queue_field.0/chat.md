# Chat History - ace-run (toobig-em.test_agent_queue_field.0)

- **TIMESTAMP:** 2027-01-01 05:32:34 EST
- **MODEL:** claude/opus
- **AGENT:** toobig-em.test_agent_queue_field.0

## Prompt

%id:toobig-em.test_agent_queue_field.0
%clan(toobig-em, tribe=chop, summary=[[[bold #D75FFF]◆ TOOBIG SPLIT · 1 OF 27 FILES[/bold #D75FFF]
[bold #87D7FF]MISSION[/bold #87D7FF]
[dim #D7D7FF]Decompose oversized Python modules into focused, reviewable units[/dim #D7D7FF]
[dim #D7D7FF]without changing behavior.[/dim #D7D7FF]

[bold #87D7FF]TARGETS[/bold #87D7FF]
[bold #FF5F87]▲ 1,029  tests/ace/tui/widgets/test_agent_queue_field.py[/bold #FF5F87]
[#87D7FF]•   782  src/sase/ace/tui/modals/approve_options_modal.py cooled[/#87D7FF]
[#87D7FF]•   765  src/sase/sdd/_artifact_link_event_store.py cooled[/#87D7FF]
[#87D7FF]•   755  src/sase/bead/followers.py[/#87D7FF]
[#87D7FF]•   734  src/sase/memory/agents_view.py cooled[/#87D7FF]
[#87D7FF]•   723  src/sase/bead/cli_work_entry.py[/#87D7FF]
[#87D7FF]•   721  src/sase/main/plan_direct_approval_run.py[/#87D7FF]
[#87D7FF]•   720  src/sase/ace/tui/modals/project_management_rendering.py cooled[/#87D7FF]
[#87D7FF]•   709  src/sase/ace/tui/models/agent_associated_plan.py[/#87D7FF]
[#87D7FF]•   709  src/sase/bead/epic_launch.py cooled[/#87D7FF]
[dim #A8A8A8]…and 17 more[/dim #A8A8A8]

[dim #A8A8A8]2 scan roots · limits 1,000 / 850 / 700 · floor 700 · worst-first[/dim #A8A8A8]]])
%model:@medium
%auto
%queue(capacity=0.5x)
#gh:gh_sase-org__sase Can you help me split the `tests/ace/tui/widgets/test_agent_queue_field.py` file into multiple files? Use your best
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

Symvision now passes. Next is the full check.

I split `test_agent_queue_field.py` (1,029 lines) into four test modules and one shared helper module, all under 500 lines. The same 96 test cases pass before and after, and no production code changed.

| File in `tests/ace/tui/widgets/` | Lines | Contents |
|---|---|---|
| `test_agent_queue_field.py` | 416 | queued rows, which rows are in the queue, charges and settings |
| `test_agent_queue_field_shares.py` | 294 | limits set as a share of the machine limit |
| `test_agent_queue_field_row_kinds.py` | 197 | remote, serial, monitor and gate rows, sessions, clans |
| `test_agent_queue_field_layout.py` | 128 | wrapping, wording and spacing |
| `_agent_queue_field_helpers.py` | 102 | helpers used by more than one of the modules above |

- **Helpers:** shared ones now have public names, such as `queue_waiter` and `charged_agent`. Helpers used by only one module moved into it and stay `_`-prefixed.
- **Clock fixture:** each test module imports the pinned-clock fixture with a `noqa: F401`, as other tests in this directory already do. Its monkeypatch targets are unchanged.
- **Import path:** nothing else in the repo referenced the original test module, so I didn't add a facade.

**Checks:** `_lint-symvision`, `_lint-mypy`, `_lint-toobig` and `sase tool run check` all pass. Symvision failed at first on `sase-bob` references, and passed once I opened that linked checkout.

The commit is declared, and the host will create it now that this turn is ending.
