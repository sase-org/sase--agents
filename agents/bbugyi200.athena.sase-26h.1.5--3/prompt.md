%queue(weight=1)
#fork:sase-26h.1.5--2
%model:opus@high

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
| **Started** | 2026-12-28T23:26:25.175475+00:00 |
| **Finished** | 2026-12-29T00:10:15.819351Z |
| **Elapsed** | 43m 2s of a 3h 0m 0s budget |
| **Output** | 4 KiB · evidence refs: `file:monitor-diagnostic-manifest:9yxk3cbb6rtp`, `file:monitor-retained-log:9yxk3cbb6rtp`, `file:monitor-stage:lint-symvision-181251-1798503013718250064-eca0ba39` · raw output omitted: `failed_diagnostics` · full log: `sase monitor show 9yxk3cbb6rtp --all-lines` |
| **Tool run** | sase tool show 1bfd138e690015c512d400f724d35fc3 |

**Why this was monitored:** Verify before host completion

## Failure triage

verdict: undetermined — 1 UNKNOWN; exit 1

UNKNOWN lint (symvision): error: recipe `_lint-symvision` failed on line 631 with exit code 1 — extractor_generic; no owner
KNOWN 0; FLAKY 0

sase tool show 1bfd138e690015c512d400f724d35fc3 -j

## Selected diagnostics

<!--sase:budget-span:open:kind=newest_diagnostics;id=1-->
**Diagnostics (untrusted program output):**

```text
== lint (symvision) (failed exit 1) ==
[counts: output_bytes=1557, output_lines=8, retained_bytes=1557]
[validate_sase_core_rs_version] sase-core checkout is ahead of sase's compatibility window: source version 0.47.4 from /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/sase/repos/linked/sase-core/Cargo.toml does not satisfy `sase`'s `sase-core-rs==0.44.2` dependency in pyproject.toml. No action is needed: editable installs build from the checkout regardless, and `tools/ratchet_core_pin` moves the published pin on the release branch at release time.
[setup] Note: the sase-core checkout is ahead of the published sase-core-rs pin in pyproject.toml; dev installs build from /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/sase/repos/linked/sase-core regardless. This is normal — the release-branch reconciler ratchets the published pin at release time, so no action is needed here.
.venv/bin/python tools/setup_required_plugins
[setup] Installing required plugin sase-github>=0.2.5.
[setup] Installing required plugin sase-research-artifacts>=0.2.0.
epic-symbol freshness preflight refused verification: known closed-bead whitelist rows remain in this checkout.
  --epic-symbol 'sase-252.1.8.1.6(run_reboot)' (stale_checkout): the row is inherited from local HEAD, while a descendant upstream revision has removed it. local HEAD 3ac0a510de77117c1f9fc8d513e57fbbfb1b9b07; observed upstream revision 14c543784c983e6ab5607f9af4e8a2f531331fff. Preserve local work, integrate the upstream cleanup through the normal workspace workflow, then rerun verification.
error: recipe `_lint-symvision` failed on line 631 with exit code 1

```

<!--sase:budget-span:close:1-->

## Your next action

Inspect the monitor result, repair any failed or timed-out verification, and finish the original task.
%macros_enabled:true