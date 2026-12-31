# Chat History - ace-run (toobig-eh.plan_research_host.0)

- **TIMESTAMP:** 2026-12-30 21:22:19 EST
- **MODEL:** claude/opus
- **AGENT:** toobig-eh.plan_research_host.0

## Prompt

%id:toobig-eh.plan_research_host.0
%clan(toobig-eh, tribe=chop, summary=[[[bold #D75FFF]◆ TOOBIG SPLIT · 1 OF 21 FILES[/bold #D75FFF]
[bold #87D7FF]MISSION[/bold #87D7FF]
[dim #D7D7FF]Decompose oversized Python modules into focused, reviewable units[/dim #D7D7FF]
[dim #D7D7FF]without changing behavior.[/dim #D7D7FF]

[bold #87D7FF]TARGETS[/bold #87D7FF]
[bold #FFAF5F]◆ 940  tests/memory/test_memory_agents_view.py cooled[/bold #FFAF5F]
[#87D7FF]• 813  src/sase/sdd/plan_research_host.py[/#87D7FF]
[#87D7FF]• 793  src/sase/bead/cli_work_task.py[/#87D7FF]
[#87D7FF]• 765  src/sase/sdd/_artifact_link_event_store.py[/#87D7FF]
[#87D7FF]• 748  src/sase/ace/tui/modals/approve_options_modal.py[/#87D7FF]
[#87D7FF]• 734  src/sase/memory/agents_view.py[/#87D7FF]
[#87D7FF]• 729  src/sase/ace/tui/widgets/prompt_panel/_agent_wait_section.py[/#87D7FF]
[#87D7FF]• 720  src/sase/ace/tui/modals/project_management_rendering.py[/#87D7FF]
[#87D7FF]• 709  src/sase/bead/epic_launch.py[/#87D7FF]
[#87D7FF]• 708  src/sase/main/_reboot_terminal.py[/#87D7FF]
[dim #A8A8A8]…and 11 more[/dim #A8A8A8]

[dim #A8A8A8]2 scan roots · limits 1,000 / 850 / 700 · floor 700 · worst-first[/dim #A8A8A8]]])
%model:@medium
%auto
%queue(capacity=20)
#gh:gh_sase-org__sase Can you help me split the `src/sase/sdd/plan_research_host.py` file into multiple files? Use your best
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

Clear seams here. I'll slice it with an AST script so function bodies move verbatim, with only the renames applied.

The function's new public name collides with local variables, and my regex also touched `self._workspace_root`. I'll use a distinct function name so the bodies stay unchanged.

The split reads cleanly. Now I'll check mechanically that every body is unchanged apart from renames, then run the tests and lints.

All three lints pass. `sase tool run check` is the last gate. Before running it, I'll check whether it has a supported way to run stages in parallel.

An hour is far too long, and my `tail` pipe hid the progress. The wrapper detaches the real run, so it may still be going or already finished. I'll look at its record before restarting anything.

The epic is the right owner, so I'll follow the skill and add evidence to existing beads instead of creating new ones. In the same call I'll fetch the finalizer context.

One last check before I submit: upstream landed a research-related plan fix (`f9631ba259`) while the check ran, so I want to be sure it doesn't touch the files I split.

Upstream only adds 22 lines to one test file, and its patch target is the one I already retargeted. I'll confirm that file merges cleanly, then submit.

I split `plan_research_host.py` (813 lines) into six files, the largest 237 lines. The three lints you named pass, but **`sase tool run check` is red**: 74,747 tests passed and 11 failed. None of the 11 come from the split.

| File in `src/sase/sdd/` | Lines | Contents |
|---|---|---|
| `plan_research_host.py` | ~157 | The same three public names and import path |
| `_plan_research_legend.py` | 237 | Strict checks for legends |
| `_plan_research_context.py` | 188 | Workspace root, recorded reads, files created in the same turn |
| `_plan_research_named.py` | 140 | Checks for tales and epics |
| `_plan_research_reports.py` | 100 | Finding reports and who can see them |
| `_plan_research_lines.py` | 54 | Line numbers for `research:` entries |

- **Behavior:** all 26 functions and classes match the originals apart from the renamed helpers. No new module imports a `_`-prefixed name from another.
- **Tests:** I pointed the monkeypatches in three test files at the modules that now own the helpers. All 70 tests in those files pass.

**The 11 failures**
- **Ten bead-block tests** (`test_work_sase_block.py`, `test_work_sase_block_cli.py`, `test_work_sase_swarm.py`) also fail on a clean copy of HEAD. They expect error wording that the newest `sase-core` changed today. Triage marked one of them NEW, but it fails on clean HEAD too. I added a note to the active epic behind that change, `dev-4f.1`.
- **One reboot test** (`test_a_lost_command_continues_its_agent_in_this_boot`) hit a `.git/config` lock when two launches ran at once. It passes when run alone, and I added this occurrence to the existing bug, `sase-270`.

The check took over an hour. It waited 35 minutes for a free check slot, then ran the full test suite because of the `sase-core` change.

The commit is submitted, and SASE will make it when this turn ends. Upstream also changed `test_plan_research_checks.py` in the meantime, and I confirmed the two versions merge cleanly.
