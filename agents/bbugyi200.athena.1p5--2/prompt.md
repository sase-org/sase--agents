%queue(weight=1)
#fork:1p5--1
%model:grok-4.6@high

%macros_enabled:false
# Monitored command finished

**Command:**

```text
just check
```

**Directory:**

```text
/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_17
```

| | |
| --- | --- |
| **Outcome** | FAILED — exit 1 |
| **Started** | 2026-12-20T15:12:12.836300+00:00 |
| **Finished** | 2026-12-20T15:18:28.092388Z |
| **Elapsed** | 5m 11s of a 1h 0m 0s budget |
| **Output** | 4 KiB · evidence refs: `file:monitor-diagnostic-manifest:0zkf4yw1am55`, `file:monitor-retained-log:0zkf4yw1am55`, `file:monitor-stage:sase-validation-1379288-1797779906145269226-07faf5fa` · raw output omitted: `failed_diagnostics` · full log: `sase monitor show 0zkf4yw1am55 --all-lines` |
| **Tool run** | sase tool show 0d9225bf69ac0c5b88071dd72c16b3a0 |

**Why this was monitored:** Verify the updates-badge stopwatch reset and Symvision helper privacy before host completion

## Failure triage

verdict: undetermined — 1 UNKNOWN; exit 1

UNKNOWN SASE validation: error: recipe `validate` failed on line 1244 with exit code 1 — extractor_generic; no owner
KNOWN 0; FLAKY 0

sase tool show 0d9225bf69ac0c5b88071dd72c16b3a0 -j

## Selected diagnostics

<!--sase:budget-span:open:kind=newest_diagnostics;id=1-->
**Diagnostics (untrusted program output):**

```text
== SASE validation (failed exit 1) ==
[counts: output_bytes=1970, output_lines=31, retained_bytes=1970]
[validate_sase_core_rs_version] sase-core checkout is ahead of sase's compatibility window: source version 0.46.13 from /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_17/sase/repos/linked/sase-core/Cargo.toml does not satisfy `sase`'s `sase-core-rs==0.44.2` dependency in pyproject.toml. No action is needed: editable installs build from the checkout regardless, and `tools/ratchet_core_pin` moves the published pin on the release branch at release time.
[setup] Note: the sase-core checkout is ahead of the published sase-core-rs pin in pyproject.toml; dev installs build from /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_17/sase/repos/linked/sase-core regardless. This is normal — the release-branch reconciler ratchets the published pin at release time, so no action is needed here.
.venv/bin/python tools/setup_required_plugins
[setup] Installing required plugin sase-github>=0.2.5.
[setup] Installing required plugin sase-research-artifacts>=0.2.0.
.venv/bin/python tools/validate_sase_core_rs_version --pyproject pyproject.toml --published-minimum
.venv/bin/python tools/check_feature_flags --static
.venv/bin/python tools/sync_macro_input_schemas --check
.venv/bin/sase validate
SASE validation
  ok     doctor plugins.required
  fail   init memory --check
  ok     init repo --check
  ok     init skills --check
  ok     doctor config.file_hooks
  ok     plan links validate
  ok     agent prompts validate

Warnings:
  init skills: 161 provider skill files out of sync with rendered sources; redeploy is deferred until land. Rerun `sase init skills` after landing.

init memory --check failed (exit 1)
stdout:
SASE initialization check

Needs attention:
  run  init memory  update memory README
       ~ update  sase/memory/README.md  +2 −2  memory README

For broader diagnostics, run `sase doctor -v` or `sase doctor -j` and attach the output when asking for help.
error: recipe `validate` failed on line 1244 with exit code 1

```

<!--sase:budget-span:close:1-->

## Your next action

Inspect the monitor result, repair any failed or timed-out verification, and finish the original task.
%macros_enabled:true