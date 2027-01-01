#fork:1px--0
%model:gpt-6.3-astra@xhigh

%macros_enabled:false
# Monitored command finished

**Command:**

```text
just check
```

**Directory:**

```text
/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11
```

| | |
| --- | --- |
| **Outcome** | FAILED — exit 1 |
| **Started** | 2027-01-01T03:49:10.587930+00:00 |
| **Finished** | 2027-01-01T04:13:25.090561Z |
| **Elapsed** | 23m 19s of a 3h 0m 0s budget |
| **Output** | 5 KiB · evidence refs: `file:monitor-diagnostic-manifest:ace7rcw73n0c`, `file:monitor-retained-log:ace7rcw73n0c`, `file:monitor-stage:lint-symvision-61573-1798776803437401544-eca0ba39` · raw output omitted: `failed_diagnostics` · full log: `sase monitor show ace7rcw73n0c --all-lines` |
| **Tool run** | sase tool show f8709aa1869dd75700b364f7aacbd4f8 |

**Why this was monitored:** Verify the approved yesterday changes for sase-2a8 before committing and closing the bead

## Failure triage

verdict: undetermined — 1 UNKNOWN; exit 1

UNKNOWN lint (symvision): error: recipe `_lint-symvision` failed on line 641 with exit code 1 — extractor_generic; no owner
KNOWN 0; FLAKY 0

sase tool show f8709aa1869dd75700b364f7aacbd4f8 -j

## Selected diagnostics

<!--sase:budget-span:open:kind=newest_diagnostics;id=1-->
**Diagnostics (untrusted program output):**

```text
== lint (symvision) (failed exit 1) ==
[counts: output_bytes=2832, output_lines=16, retained_bytes=2832]
[validate_sase_core_rs_version] sase-core checkout is ahead of sase's compatibility window: source version 0.49.0 from /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/sase/repos/linked/sase-core/Cargo.toml does not satisfy `sase`'s `sase-core-rs==0.47.4` dependency in pyproject.toml. No action is needed: editable installs build from the checkout regardless, and `tools/ratchet_core_pin` moves the published pin on the release branch at release time.
[setup] Note: the sase-core checkout is ahead of the published sase-core-rs pin in pyproject.toml; dev installs build from /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/sase/repos/linked/sase-core regardless. This is normal — the release-branch reconciler ratchets the published pin at release time, so no action is needed here.
.venv/bin/python tools/setup_required_plugins
[setup] Installing required plugin sase-github>=0.2.24.
[setup] Installing required plugin sase-research-artifacts>=0.2.0.
SASE_SYMVISION_BEAD_STATUS_ONLY=1 BD_COMMAND=tools/sase_bead .venv/bin/symvision src/sase --exclude-decorator gate_command_entrypoint --exclude-decorator builtin_chop --external-repo-path sase/repos/linked/sase-bob 
Error: symvision pragma in src/sase/agent/host_completion.py:91: external repository 'https://github.com/bobs-org/sase-bob.git' does not reference symbol 'observe'
Error: symvision pragma in src/sase/agent/running_bead_claim.py:12: external repository 'https://github.com/bobs-org/sase-bob.git' does not reference symbol 'RunningBeadClaim'
Error: symvision pragma in src/sase/agent/running_bead_claim.py:22: external repository 'https://github.com/bobs-org/sase-bob.git' does not reference symbol 'claim_bead_for_running_agent'
Error: symvision pragma in src/sase/agent/bead_binding.py:14: external repository 'https://github.com/bobs-org/sase-bob.git' does not reference symbol 'BeadBindingError'
Error: symvision pragma in src/sase/agent/bead_binding.py:19: external repository 'https://github.com/bobs-org/sase-bob.git' does not reference symbol 'BeadBindingConflictError'
Error: symvision pragma in src/sase/agent/bead_binding.py:24: external repository 'https://github.com/bobs-org/sase-bob.git' does not reference symbol 'BindTurnBeadResult'
Error: symvision pragma in src/sase/agent/bead_binding.py:33: external repository 'https://github.com/bobs-org/sase-bob.git' does not reference symbol 'bind_turn_bead'
Error: symvision pragma in src/sase/bead/approved_launch.py:290: external repository 'https://github.com/bobs-org/sase-bob.git' does not reference symbol 'launch_proc_status'
Error: symvision pragma in src/sase/bead/changes/followers.py:155: external repository 'https://github.com/bobs-org/sase-bob.git' does not reference symbol 'bead_followers'
error: recipe `_lint-symvision` failed on line 641 with exit code 1

```

<!--sase:budget-span:close:1-->

## Your next action

Inspect the monitor result, repair any failed or timed-out verification, and finish the original task.
%macros_enabled:true