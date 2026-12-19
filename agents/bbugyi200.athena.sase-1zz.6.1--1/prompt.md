%queue(weight=1)
#fork:sase-1zz.6.1--plan
%model:grok-4.6@high

%macros_enabled:false
# Monitored command finished

**Command:**

```text
just check
```

**Directory:**

```text
/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_12
```

| | |
| --- | --- |
| **Outcome** | FAILED — exit 1 |
| **Started** | 2026-12-19T02:08:27.360165+00:00 |
| **Finished** | 2026-12-19T02:14:40.607503Z |
| **Elapsed** | 4m 36s of a 1h 0m 0s budget |
| **Output** | 4 KiB · evidence refs: `file:monitor-diagnostic-manifest:ywmvdhgtpg6g`, `file:monitor-retained-log:ywmvdhgtpg6g`, `file:monitor-stage:lint-symvision-244892-1797646478999509291-eca0ba39` · raw output omitted: `failed_diagnostics` · full log: `sase monitor show ywmvdhgtpg6g --all-lines` |
| **Tool run** | sase tool show 5041d7762aa6e2095844d0b974e72df9 |

**Why this was monitored:** Verify sase-1zz.6.1 release.yml guards and steward tests before host completion

## Failure triage

verdict: undetermined — 1 UNKNOWN; exit 1

UNKNOWN lint (symvision): error: recipe `_lint-symvision` failed on line 647 with exit code 1 — extractor_generic; no owner
KNOWN 0; FLAKY 0

sase tool show 5041d7762aa6e2095844d0b974e72df9 -j

## Selected diagnostics

<!--sase:budget-span:open:kind=newest_diagnostics;id=1-->
**Diagnostics (untrusted program output):**

```text
== lint (symvision) (failed exit 1) ==
[counts: output_bytes=2256, output_lines=11, retained_bytes=2256]
[validate_sase_core_rs_version] sase-core checkout is ahead of sase's compatibility window: source version 0.46.9 from /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_12/sase/repos/linked/sase-core/Cargo.toml does not satisfy `sase`'s `sase-core-rs==0.44.2` dependency in pyproject.toml. No action is needed: editable installs build from the checkout regardless, and `tools/ratchet_core_pin` moves the published pin on the release branch at release time.
[setup] Note: the sase-core checkout is ahead of the published sase-core-rs pin in pyproject.toml; dev installs build from /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_12/sase/repos/linked/sase-core regardless. This is normal — the release-branch reconciler ratchets the published pin at release time, so no action is needed here.
.venv/bin/python tools/setup_required_plugins
[setup] Installing required plugin sase-github>=0.2.5.
[setup] Installing required plugin sase-research-artifacts>=0.2.0.
SASE_SYMVISION_BEAD_STATUS_ONLY=1 BD_COMMAND=tools/sase_bead .venv/bin/symvision src/sase --exclude-decorator gate_command_entrypoint --exclude-decorator builtin_chop --epic-symbol "sase-203.4(usage_stats_envelope)" --epic-symbol "sase-209(RelaunchHoldRecord)" --epic-symbol "sase-209(RelaunchHoldTarget)" --epic-symbol "sase-20d.2(BeadBindingConflictError)" --epic-symbol "sase-20d.2(BeadBindingError)" --epic-symbol "sase-20d.2(BindTurnBeadResult)" --epic-symbol "sase-20d.2(bind_turn_bead)" 
Error: symvision pragma in src/sase/agent/host_completion.py:46: external repository 'https://github.com/bobs-org/sase-bob.git' does not reference symbol 'ResearchReportRecord'
Error: symvision pragma in src/sase/agent/host_completion.py:58: external repository 'https://github.com/bobs-org/sase-bob.git' does not reference symbol 'ResearchClanStatus'
Error: symvision pragma in src/sase/agent/host_completion.py:196: external repository 'https://github.com/bobs-org/sase-bob.git' does not reference symbol 'lookup_research_report'
Error: symvision pragma in src/sase/agent/host_completion.py:211: external repository 'https://github.com/bobs-org/sase-bob.git' does not reference symbol 'lookup_research_clan'
error: recipe `_lint-symvision` failed on line 647 with exit code 1

```

<!--sase:budget-span:close:1-->

## Your next action

Inspect the monitor result, repair any failed or timed-out verification, and finish the original task.
%macros_enabled:true