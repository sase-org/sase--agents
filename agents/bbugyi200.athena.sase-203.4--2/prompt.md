%queue(weight=1)
#fork:sase-203.4--1
%model:gpt-6-luna@xhigh

%macros_enabled:false
# Monitored command finished

**Command:**

```text
just check
```

**Directory:**

```text
/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_21
```

| | |
| --- | --- |
| **Outcome** | FAILED — exit 1 |
| **Started** | 2026-12-18T18:42:40.498223+00:00 |
| **Finished** | 2026-12-18T18:49:29.113766Z |
| **Elapsed** | 5m 10s of a 1h 0m 0s budget |
| **Output** | 4 KiB · evidence refs: `file:monitor-diagnostic-manifest:bj4tdjv7rwed`, `file:monitor-retained-log:bj4tdjv7rwed`, `file:monitor-stage:lint-symvision-415323-1797619767642121238-eca0ba39` · raw output omitted: `failed_diagnostics` · full log: `sase monitor show bj4tdjv7rwed --all-lines` |
| **Tool run** | sase tool show 546b9fe817b668346108f62d36ced139 |

**Why this was monitored:** Rerun check after fixing usage overview typing

## Failure triage

verdict: new_failures — 2 NEW; exit 1

NEW lint (symvision): usage_chart_variant in src/sase/stats/render/usage_charts.py — recorded evidence; no owner
NEW lint (symvision): assert_firacode_safe in src/sase/stats/render/usage_charts.py — recorded evidence; no owner
KNOWN 0; FLAKY 0

sase tool show 546b9fe817b668346108f62d36ced139 -j

## Selected diagnostics

<!--sase:budget-span:open:kind=newest_diagnostics;id=1-->
**Diagnostics (untrusted program output):**

```text
== lint (symvision) (failed exit 1) ==
[counts: output_bytes=1845, output_lines=10, retained_bytes=1845]
[validate_sase_core_rs_version] sase-core checkout is ahead of sase's compatibility window: source version 0.46.9 from /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_21/sase/repos/linked/sase-core/Cargo.toml does not satisfy `sase`'s `sase-core-rs==0.44.2` dependency in pyproject.toml. No action is needed: editable installs build from the checkout regardless, and `tools/ratchet_core_pin` moves the published pin on the release branch at release time.
[setup] Note: the sase-core checkout is ahead of the published sase-core-rs pin in pyproject.toml; dev installs build from /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_21/sase/repos/linked/sase-core regardless. This is normal — the release-branch reconciler ratchets the published pin at release time, so no action is needed here.
.venv/bin/python tools/setup_required_plugins
[setup] Installing required plugin sase-github>=0.2.5.
[setup] Installing required plugin sase-research-artifacts>=0.2.0.
SASE_SYMVISION_BEAD_STATUS_ONLY=1 BD_COMMAND=tools/sase_bead .venv/bin/symvision src/sase --exclude-decorator gate_command_entrypoint --exclude-decorator builtin_chop --epic-symbol "sase-1yx.8.1(ResearchClanStatus)" --epic-symbol "sase-1yx.8.1(ResearchReportRecord)" --epic-symbol "sase-1yx.8.1(lookup_research_clan)" --epic-symbol "sase-1yx.8.1(lookup_research_report)" --epic-symbol "sase-204.3(TaleFollowupModelRoute)" --epic-symbol "sase-204.3(validated_tale_followup_model_route)" 
Unused public functions/classes. Make these private if they are used only within the file they are defined. If the functions/classes are completely unused, you should delete them:
  assert_firacode_safe in src/sase/stats/render/usage_charts.py
  usage_chart_variant in src/sase/stats/render/usage_charts.py
error: recipe `_lint-symvision` failed on line 646 with exit code 1

```

<!--sase:budget-span:close:1-->

## Your next action

Inspect the monitor result, repair any failed or timed-out verification, and finish the original task.
%macros_enabled:true