%queue(weight=1)
#fork:sase-26h.1.5--plan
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
| **Started** | 2026-12-28T20:11:11.793961+00:00 |
| **Finished** | 2026-12-28T20:54:46.579764Z |
| **Elapsed** | 33m 24s of a 1h 0m 0s budget |
| **Output** | 3 KiB · evidence refs: `file:monitor-diagnostic-manifest:3sr58bx4wyb6`, `file:monitor-retained-log:3sr58bx4wyb6`, `file:monitor-stage:lint-docs-contract-121486-1798491283415335971-45f013c8` · raw output omitted: `failed_diagnostics` · full log: `sase monitor show 3sr58bx4wyb6 --all-lines` |
| **Tool run** | sase tool show dbbf0d92b8b9bc53daef45908bc29af2 |

**Why this was monitored:** Verify before host completion

## Failure triage

verdict: undetermined — 1 UNKNOWN; exit 1

UNKNOWN lint (docs contract): error: recipe `docs-lint` failed on line 1173 with exit code 1 — extractor_generic; no owner
KNOWN 0; FLAKY 0

sase tool show dbbf0d92b8b9bc53daef45908bc29af2 -j

## Selected diagnostics

<!--sase:budget-span:open:kind=newest_diagnostics;id=1-->
**Diagnostics (untrusted program output):**

```text
== lint (docs contract) (failed exit 1) ==
[counts: output_bytes=818, output_lines=7, retained_bytes=818]
.venv-format/bin/python tools/check_docs
warning: contribute/development.md: over budget at 13119 words (cap 8000 for contribute/). This page may not grow. Split it: anything longer than one goal is two guides.
warning: contribute/perf-runbook.md: over budget at 16634 words (cap 8000 for contribute/). This page may not grow. Split it: anything longer than one goal is two guides.
warning: contribute/rust-backend.md: over budget at 11408 words (cap 8000 for contribute/). This page may not grow. Split it: anything longer than one goal is two guides.
error: reference/automation/scheduler-jobs.md: over budget at 6039 words (cap 6000 for reference/). This page may not grow. Split it: anything longer than one goal is two guides.
check_docs: 1 error(s)
error: recipe `docs-lint` failed on line 1173 with exit code 1

```

<!--sase:budget-span:close:1-->

## Your next action

Inspect the monitor result, repair any failed or timed-out verification, and finish the original task.
%macros_enabled:true