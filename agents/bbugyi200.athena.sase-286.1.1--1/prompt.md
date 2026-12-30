%queue(weight=1)
#fork:sase-286.1.1--plan
%model:gemini-4-neon-xhigh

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
| **Started** | 2026-12-30T01:19:07.813161+00:00 |
| **Finished** | 2026-12-30T01:33:17.392591Z |
| **Elapsed** | 12m 57s of a 2h 0m 0s budget |
| **Output** | 2 KiB · evidence refs: `file:monitor-diagnostic-manifest:nc3rkkd67f92`, `file:monitor-retained-log:nc3rkkd67f92`, `file:monitor-stage:epic-symbol-freshness-2691797-1798594395128230927-482e10fd` · raw output omitted: `failed_diagnostics` · full log: `sase monitor show nc3rkkd67f92 --all-lines` |
| **Tool run** | sase tool show 12e532f98d879ae40a235fa18aa457c0 |

**Why this was monitored:** Verify sase check before host completion of sase-286.1.1

## Failure triage

verdict: undetermined — 1 UNKNOWN; exit 1

UNKNOWN epic-symbol freshness: --epic-symbol 'sase-<dur>.1.7(read_observed)' (stale_checkout): the row is inherited from local HEAD, while a descendant upstream revision has removed it. local HEAD <hex>; observed upstream revision <hex>. Preserve local work, integrate the upstream cleanup through the normal workspace workflow, then rerun verification. — extractor_generic; no owner
KNOWN 0; FLAKY 0

sase tool show 12e532f98d879ae40a235fa18aa457c0 -j

## Selected diagnostics

<!--sase:budget-span:open:kind=newest_diagnostics;id=1-->
**Diagnostics (untrusted program output):**

```text
== epic-symbol freshness (failed exit 1) ==
[counts: output_bytes=1303, output_lines=4, retained_bytes=1303]
epic-symbol freshness preflight refused verification: known closed-bead whitelist rows remain in this checkout.
  --epic-symbol 'sase-26h.1.7(ObservedDifference)' (stale_checkout): the row is inherited from local HEAD, while a descendant upstream revision has removed it. local HEAD ffd082e23df1fa8590244558f4d3531dc5ac02b8; observed upstream revision 94034e791057beaea9df66e7535157e2d29af4c5. Preserve local work, integrate the upstream cleanup through the normal workspace workflow, then rerun verification.
  --epic-symbol 'sase-26h.1.7(observed_differences)' (stale_checkout): the row is inherited from local HEAD, while a descendant upstream revision has removed it. local HEAD ffd082e23df1fa8590244558f4d3531dc5ac02b8; observed upstream revision 94034e791057beaea9df66e7535157e2d29af4c5. Preserve local work, integrate the upstream cleanup through the normal workspace workflow, then rerun verification.
  --epic-symbol 'sase-26h.1.7(read_observed)' (stale_checkout): the row is inherited from local HEAD, while a descendant upstream revision has removed it. local HEAD ffd082e23df1fa8590244558f4d3531dc5ac02b8; observed upstream revision 94034e791057beaea9df66e7535157e2d29af4c5. Preserve local work, integrate the upstream cleanup through the normal workspace workflow, then rerun verification.

```

<!--sase:budget-span:close:1-->

## Host completion

Verification FAILED — exit 1, but host completion did not land the change.

- `no_new_verdict_insufficient:undetermined`

## Your next action

Diagnose failures or stale verification, then finish the requested change.
%macros_enabled:true