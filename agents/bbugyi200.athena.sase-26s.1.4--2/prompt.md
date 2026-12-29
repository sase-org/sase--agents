%queue(weight=1)
#fork:sase-26s.1.4--1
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
| **Started** | 2026-12-28T22:24:05.420158+00:00 |
| **Finished** | 2026-12-28T22:51:34.903845Z |
| **Elapsed** | 26m 33s of a 1h 0m 0s budget |
| **Output** | 7 KiB · evidence refs: `file:monitor-diagnostic-manifest:jx1wd10fga2d`, `file:monitor-retained-log:jx1wd10fga2d`, `file:monitor-stage:epic-symbol-freshness-1255500-1798498293085732519-482e10fd` · raw output omitted: `failed_diagnostics` · full log: `sase monitor show jx1wd10fga2d --all-lines` |
| **Tool run** | sase tool show c8bf180dac07d3e1a31d0058ac7825e1 |

**Why this was monitored:** Verify docs/contribute/perf-runbook.md before host completion of sase-26s.1.4

## Failure triage

verdict: undetermined — 1 UNKNOWN; exit 1

UNKNOWN epic-symbol freshness: --epic-symbol 'sase-252.1.8.1.5(roll_back)' (stale_checkout): the row is inherited from local HEAD, while a descendant upstream revision has removed it. local HEAD <hex>; observed upstream revision <hex>. Preserve local work, integrate the upstream cleanup through the normal workspace workflow, then rerun verification. — extractor_generic; no owner
KNOWN 0; FLAKY 0

sase tool show c8bf180dac07d3e1a31d0058ac7825e1 -j

## Selected diagnostics

<!--sase:budget-span:open:kind=newest_diagnostics;id=1-->
**Diagnostics (untrusted program output):**

```text
== epic-symbol freshness (failed exit 1) ==
[counts: output_bytes=2502, output_lines=7, retained_bytes=2502]
epic-symbol freshness preflight refused verification: known closed-bead whitelist rows remain in this checkout.
  --epic-symbol 'sase-252.1.8.1.5(LaunchHold)' (stale_checkout): the row is inherited from local HEAD, while a descendant upstream revision has removed it. local HEAD cfed2bef47f43224fdc373f124316cf27b1098e1; observed upstream revision 3ac0a510de77117c1f9fc8d513e57fbbfb1b9b07. Preserve local work, integrate the upstream cleanup through the normal workspace workflow, then rerun verification.
  --epic-symbol 'sase-252.1.8.1.5(next_restart_action)' (stale_checkout): the row is inherited from local HEAD, while a descendant upstream revision has removed it. local HEAD cfed2bef47f43224fdc373f124316cf27b1098e1; observed upstream revision 3ac0a510de77117c1f9fc8d513e57fbbfb1b9b07. Preserve local work, integrate the upstream cleanup through the normal workspace workflow, then rerun verification.
  --epic-symbol 'sase-252.1.8.1.5(RebootHelper)' (stale_checkout): the row is inherited from local HEAD, while a descendant upstream revision has removed it. local HEAD cfed2bef47f43224fdc373f124316cf27b1098e1; observed upstream revision 3ac0a510de77117c1f9fc8d513e57fbbfb1b9b07. Preserve local work, integrate the upstream cleanup through the normal workspace workflow, then rerun verification.
  --epic-symbol 'sase-252.1.8.1.5(RebootHelperError)' (stale_checkout): the row is inherited from local HEAD, while a descendant upstream revision has removed it. local HEAD cfed2bef47f43224fdc373f124316cf27b1098e1; observed upstream revision 3ac0a510de77117c1f9fc8d513e57fbbfb1b9b07. Preserve local work, integrate the upstream cleanup through the normal workspace workflow, then rerun verification.
  --epic-symbol 'sase-252.1.8.1.5(start_reboot_helper)' (stale_checkout): the row is inherited from local HEAD, while a descendant upstream revision has removed it. local HEAD cfed2bef47f43224fdc373f124316cf27b1098e1; observed upstream revision 3ac0a510de77117c1f9fc8d513e57fbbfb1b9b07. Preserve local work, integrate the upstream cleanup through the normal workspace workflow, then rerun verification.
  --epic-symbol 'sase-252.1.8.1.5(roll_back)' (stale_checkout): the row is inherited from local HEAD, while a descendant upstream revision has removed it. local HEAD cfed2bef47f43224fdc373f124316cf27b1098e1; observed upstream revision 3ac0a510de77117c1f9fc8d513e57fbbfb1b9b07. Preserve local work, integrate the upstream cleanup through the normal workspace workflow, then rerun verification.

```

<!--sase:budget-span:close:1-->

## Your next action

Inspect the monitor result, repair any failed or timed-out verification, and finish the original task.
%macros_enabled:true