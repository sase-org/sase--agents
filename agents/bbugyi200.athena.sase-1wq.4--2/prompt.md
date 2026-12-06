%queue(weight=1)
#fork:sase-1wq.4--1
%model:grok-4.6@high

%macros_enabled:false
# Monitored command finished

**Command:**

```text
just check
```

**Directory:**

```text
/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10
```

| | |
| --- | --- |
| **Outcome** | FAILED — exit 1 |
| **Started** | 2026-12-06T22:45:43.316937+00:00 |
| **Finished** | 2026-12-06T22:50:40.971038Z |
| **Elapsed** | 3m 46s of a 1h 0m 0s budget |
| **Output** | 3 KiB · evidence refs: `file:monitor-diagnostic-manifest:0wse403px864`, `file:monitor-retained-log:0wse403px864`, `file:monitor-stage:lint-symvision-1235163-1796597439608944857-eca0ba39` · raw output omitted: `failed_diagnostics` · full log: `sase monitor show 0wse403px864 --all-lines` |
| **Tool run** | sase tool show 0b36e189f67b23443d95c4de1d7199a2 |

**Why this was monitored:** Verify unpushed-backstop before host completion

## Failure triage

verdict: new_failures — 2 NEW; exit 1

NEW lint (symvision): git_unpushed_commit_records in src/sase/llm_provider/commit_finalizer_git_status.py — recorded evidence; no owner
NEW lint (symvision): is_managed_checkout in src/sase/llm_provider/commit_finalizer_remote_baseline.py — recorded evidence; no owner
KNOWN 0; FLAKY 0

sase tool show 0b36e189f67b23443d95c4de1d7199a2 -j

## Selected diagnostics

<!--sase:budget-span:open:kind=newest_diagnostics;id=1-->
**Diagnostics (untrusted program output):**

```text
== lint (symvision) (failed exit 1) ==
[counts: output_bytes=1568, output_lines=10, retained_bytes=1568]
[validate_sase_core_rs_version] sase-core checkout is ahead of sase's compatibility window: source version 0.46.3 from /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/sase/repos/linked/sase-core/Cargo.toml does not satisfy `sase`'s `sase-core-rs==0.44.2` dependency in pyproject.toml. No action is needed: editable installs build from the checkout regardless, and `tools/ratchet_core_pin` moves the published pin on the release branch at release time.
[setup] Note: the sase-core checkout is ahead of the published sase-core-rs pin in pyproject.toml; dev installs build from /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/sase/repos/linked/sase-core regardless. This is normal — the release-branch reconciler ratchets the published pin at release time, so no action is needed here.
.venv/bin/python tools/setup_required_plugins
[setup] Installing required plugin sase-github>=0.2.5.
[setup] Installing required plugin sase-research-artifacts>=0.2.0.
SASE_SYMVISION_BEAD_STATUS_ONLY=1 BD_COMMAND=tools/sase_bead .venv/bin/symvision src/sase --exclude-decorator gate_command_entrypoint --exclude-decorator builtin_chop 
Unused public functions/classes. Make these private if they are used only within the file they are defined. If the functions/classes are completely unused, you should delete them:
  git_unpushed_commit_records in src/sase/llm_provider/commit_finalizer_git_status.py
  is_managed_checkout in src/sase/llm_provider/commit_finalizer_remote_baseline.py
error: recipe `_lint-symvision` failed on line 594 with exit code 1

```

<!--sase:budget-span:close:1-->

## Your next action

Inspect the monitor result, repair any failed or timed-out verification, and finish the original task.
%macros_enabled:true