- **AGENTS:**
  - [bbugyi200.athena.sase-21s.4](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-21s.4.md)

%queue(weight=1) #fork:sase-21s.4--plan %model:grok-4.6@xhigh

%macros_enabled:false

# Monitored command finished

**Command:**

```text
just check
```

**Directory:**

```text
/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_20
```

|              |                                                                                                                                                                                                                                                                                                 |
| ------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Outcome**  | FAILED — exit 1                                                                                                                                                                                                                                                                                 |
| **Started**  | 2026-12-21T14:49:10.041944+00:00                                                                                                                                                                                                                                                                |
| **Finished** | 2026-12-21T15:15:15.989330Z                                                                                                                                                                                                                                                                     |
| **Elapsed**  | 25m 7s of a 1h 0m 0s budget                                                                                                                                                                                                                                                                     |
| **Output**   | 24 KiB · evidence refs: `file:monitor-diagnostic-manifest:zek7g3qhteas`, `file:monitor-retained-log:zek7g3qhteas`, `file:monitor-stage:lint-symvision-2546606-1797866113308293632-eca0ba39` · raw output omitted: `failed_diagnostics` · full log: `sase monitor show zek7g3qhteas --all-lines` |
| **Tool run** | sase tool show 1b717d858429f2a02e4e0b9abb99a6b3                                                                                                                                                                                                                                                 |

**Why this was monitored:** Verify before host completion

## Failure triage

verdict: undetermined — 1 UNKNOWN; exit 1

UNKNOWN lint (symvision): error: recipe `_lint-symvision` failed on line 634 with exit
code 1 — extractor_generic; no owner KNOWN 0; FLAKY 0

sase tool show 1b717d858429f2a02e4e0b9abb99a6b3 -j

## Selected diagnostics

<!--sase:budget-span:open:kind=newest_diagnostics;id=1-->

**Diagnostics (untrusted program output):**

```text
== lint (symvision) (failed exit 1) ==
[counts: output_bytes=2222, output_lines=12, retained_bytes=2222]
[validate_sase_core_rs_version] sase-core checkout is ahead of sase's compatibility window: source version 0.46.13 from /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_20/sase/repos/linked/sase-core/Cargo.toml does not satisfy `sase`'s `sase-core-rs==0.44.2` dependency in pyproject.toml. No action is needed: editable installs build from the checkout regardless, and `tools/ratchet_core_pin` moves the published pin on the release branch at release time.
[setup] Note: the sase-core checkout is ahead of the published sase-core-rs pin in pyproject.toml; dev installs build from /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_20/sase/repos/linked/sase-core regardless. This is normal — the release-branch reconciler ratchets the published pin at release time, so no action is needed here.
.venv/bin/python tools/setup_required_plugins
[setup] Installing required plugin sase-github from /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_20/sase/repos/linked/sase-github.
[setup] Installing required plugin sase-research-artifacts>=0.2.0.
SASE_SYMVISION_BEAD_STATUS_ONLY=1 BD_COMMAND=tools/sase_bead .venv/bin/symvision src/sase --exclude-decorator gate_command_entrypoint --exclude-decorator builtin_chop --external-repo-path sase/repos/linked/sase-bob
Error: symvision pragma in src/sase/agent/bead_binding.py:14: external repository 'https://github.com/bobs-org/sase-bob.git' does not reference symbol 'BeadBindingError'
Error: symvision pragma in src/sase/agent/bead_binding.py:19: external repository 'https://github.com/bobs-org/sase-bob.git' does not reference symbol 'BeadBindingConflictError'
Error: symvision pragma in src/sase/agent/bead_binding.py:24: external repository 'https://github.com/bobs-org/sase-bob.git' does not reference symbol 'BindTurnBeadResult'
Error: symvision pragma in src/sase/agent/bead_binding.py:33: external repository 'https://github.com/bobs-org/sase-bob.git' does not reference symbol 'bind_turn_bead'
Error: symvision pragma in src/sase/bead/approved_launch.py:270: external repository 'https://github.com/bobs-org/sase-bob.git' does not reference symbol 'launch_proc_status'
error: recipe `_lint-symvision` failed on line 634 with exit code 1

```

<!--sase:budget-span:close:1-->

## Your next action

Inspect the monitor result, repair any failed or timed-out verification, and finish the
original task. %macros_enabled:true
