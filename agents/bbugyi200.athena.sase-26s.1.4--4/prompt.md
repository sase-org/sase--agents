%queue(weight=1)
#fork:sase-26s.1.4--3
%model:gemini-4-neon-xhigh

%macros_enabled:false
# Monitored command finished

**Command:**

```text
just check
```

**Directory:**

```text
/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23
```

| | |
| --- | --- |
| **Outcome** | FAILED — exit 1 |
| **Started** | 2026-12-29T00:19:12.151217+00:00 |
| **Finished** | 2026-12-29T01:08:42.443766Z |
| **Elapsed** | 48m 18s of a 3h 0m 0s budget |
| **Output** | 10 KiB · evidence refs: `file:monitor-diagnostic-manifest:jdpexfxxmvea`, `file:monitor-retained-log:jdpexfxxmvea`, `file:monitor-stage:lint-symvision-3701361-1798506520820845154-eca0ba39` · raw output omitted: `failed_diagnostics` · full log: `sase monitor show jdpexfxxmvea --all-lines` |
| **Tool run** | sase tool show 51162fed8b8c827a623d4887a25570b6 |

**Why this was monitored:** Verify docs/contribute/perf-runbook.md on updated master before host completion of sase-26s.1.4

## Failure triage

verdict: undetermined — 1 UNKNOWN; exit 1

UNKNOWN lint (symvision): error: recipe `_lint-symvision` failed on line 637 with exit code 1 — extractor_generic; no owner
KNOWN 0; FLAKY 0

sase tool show 51162fed8b8c827a623d4887a25570b6 -j

## Selected diagnostics

<!--sase:budget-span:open:kind=newest_diagnostics;id=1-->
**Diagnostics (untrusted program output):**

```text
== lint (symvision) (failed exit 1) ==
[counts: output_bytes=2349, output_lines=13, retained_bytes=2349]
[validate_sase_core_rs_version] sase-core checkout is ahead of sase's compatibility window: source version 0.47.4 from /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23/sase/repos/linked/sase-core/Cargo.toml does not satisfy `sase`'s `sase-core-rs==0.44.2` dependency in pyproject.toml. No action is needed: editable installs build from the checkout regardless, and `tools/ratchet_core_pin` moves the published pin on the release branch at release time.
[setup] Note: the sase-core checkout is ahead of the published sase-core-rs pin in pyproject.toml; dev installs build from /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23/sase/repos/linked/sase-core regardless. This is normal — the release-branch reconciler ratchets the published pin at release time, so no action is needed here.
.venv/bin/python tools/setup_required_plugins
[setup] Installing required plugin sase-github>=0.2.5.
[setup] Installing required plugin sase-research-artifacts>=0.2.0.
SASE_SYMVISION_BEAD_STATUS_ONLY=1 BD_COMMAND=tools/sase_bead .venv/bin/symvision src/sase --exclude-decorator gate_command_entrypoint --exclude-decorator builtin_chop --external-repo-path sase/repos/linked/sase-bob --epic-symbol 'sase-260.1.4(setup_configured_project)' 
Error: symvision pragma in src/sase/agent/host_completion.py:84: external repository 'https://github.com/bobs-org/sase-bob.git' does not reference symbol 'observe'
Error: symvision pragma in src/sase/agent/bead_binding.py:14: external repository 'https://github.com/bobs-org/sase-bob.git' does not reference symbol 'BeadBindingError'
Error: symvision pragma in src/sase/agent/bead_binding.py:19: external repository 'https://github.com/bobs-org/sase-bob.git' does not reference symbol 'BeadBindingConflictError'
Error: symvision pragma in src/sase/agent/bead_binding.py:24: external repository 'https://github.com/bobs-org/sase-bob.git' does not reference symbol 'BindTurnBeadResult'
Error: symvision pragma in src/sase/agent/bead_binding.py:33: external repository 'https://github.com/bobs-org/sase-bob.git' does not reference symbol 'bind_turn_bead'
Error: symvision pragma in src/sase/bead/approved_launch.py:290: external repository 'https://github.com/bobs-org/sase-bob.git' does not reference symbol 'launch_proc_status'
error: recipe `_lint-symvision` failed on line 637 with exit code 1

```

<!--sase:budget-span:close:1-->

## Your next action

Inspect the monitor result, repair any failed or timed-out verification, and finish the original task.
%macros_enabled:true