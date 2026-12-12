# Chat History - ace-run (toobig-ba.test_core_agent_scan_wire_agent_meta.0)

- **TIMESTAMP:** 2026-12-12 14:30:52 EST
- **MODEL:** claude/opus
- **AGENT:** toobig-ba.test_core_agent_scan_wire_agent_meta.0

## Prompt

%id:toobig-ba.test_core_agent_scan_wire_agent_meta.0
%clan(toobig-ba, tribe=chop, summary=[[[bold #D75FFF]◆ TOOBIG SPLIT · 3 FILES[/bold #D75FFF]
[bold #87D7FF]MISSION[/bold #87D7FF]
[dim #D7D7FF]Decompose oversized Python modules into focused, reviewable units[/dim #D7D7FF]
[dim #D7D7FF]without changing behavior.[/dim #D7D7FF]

[bold #87D7FF]TARGETS[/bold #87D7FF]
[bold #FF5F87]▲ 1,071  tests/test_plan_escalation_stage.py[/bold #FF5F87]
[#87D7FF]•   740  tests/test_axe_chop_escalation.py[/#87D7FF]
[#87D7FF]•   711  tests/test_core_agent_scan_wire_agent_meta.py[/#87D7FF]

[dim #A8A8A8]2 scan roots · limits 1,000 / 850 / 700 lines · sequential queue[/dim #A8A8A8]]])
%model:@medium
%auto
%queue(capacity=5)
#gh:gh_sase-org__sase Can you help me split the `tests/test_core_agent_scan_wire_agent_meta.py` file into multiple files? Use your best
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

The three lints pass. My lost-lines check failed because `diff` is aliased in this shell, so I'll redo it, then run the full check.

Everything passes, and the only line differences from the original are the repeated import headers. Next is the final declaration.

I split `tests/test_core_agent_scan_wire_agent_meta.py` (711 lines) into four files, all under 500 lines:

| File | Lines | Covers |
|---|---|---|
| `test_core_agent_scan_wire_agent_meta.py` | 367 | clan context, output variables, field order, imported owner, plan-committed, escalation lineage, autonomy |
| `test_core_agent_scan_wire_rehydration.py` | 167 | older payload formats, not mutating the source payload, ignoring unknown keys |
| `test_core_agent_scan_wire_finalizer_status.py` | 111 | finalizer status round trip and handling of malformed values |
| `test_core_agent_scan_wire_queue.py` | 89 | queue weight and capacity multiplier |

- **Behavior:** all 16 tests moved over unchanged, and they pass. The only new lines are the import headers each file needs.
- **Private helper:** `_agent_meta_with_status` was only used by the finalizer status tests, so it moved into that file. The new files import nothing from each other.
- **Facade and monkeypatching:** neither needed work. Nothing else in the repo refers to the original module, and these tests don't use monkeypatch.
- **Field-order test:** `test_finalizer_status_is_trailing_wire_field` stayed in the original file despite its name, because it checks the field order and defaults of `AgentMetaWire`.

`just _lint-symvision`, `just _lint-mypy` and `just _lint-toobig` each passed, and so did `sase tool run check`. The line-count lint also warned about `tests/footprint/test_tui_key_seams.py` (906 lines, limit 1000), which this split didn't touch, so I left it alone.

The commit is declared, and the host will create it now that this turn is ending.
