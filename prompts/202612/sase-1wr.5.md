- **AGENTS:**
  - [bbugyi200.athena.sase-1wr.5](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1wr.5.md)

%queue(weight=1) #fork:sase-1wr.5--1 %model:grok-4.6@high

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

|              |                                                                                                                                                                                                                                                                                                    |
| ------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Outcome**  | FAILED — exit 1                                                                                                                                                                                                                                                                                    |
| **Started**  | 2026-12-07T05:53:39.196543+00:00                                                                                                                                                                                                                                                                   |
| **Finished** | 2026-12-07T05:58:30.044520Z                                                                                                                                                                                                                                                                        |
| **Elapsed**  | 3m 49s of a 1h 0m 0s budget                                                                                                                                                                                                                                                                        |
| **Output**   | 2 KiB · evidence refs: `file:monitor-diagnostic-manifest:grvscrvjqy5n`, `file:monitor-retained-log:grvscrvjqy5n`, `file:monitor-stage:lint-docs-contract-1112408-1796623108504108750-45f013c8` · raw output omitted: `failed_diagnostics` · full log: `sase monitor show grvscrvjqy5n --all-lines` |
| **Tool run** | sase tool show 51d5e3ad66d41bb6ce0bca088a5f0375                                                                                                                                                                                                                                                    |

**Why this was monitored:** Verify WAITING ON jump roster before host completion

## Failure triage

verdict: undetermined — 1 UNKNOWN; exit 1

UNKNOWN lint (docs contract): error: recipe `docs-lint` failed on line 1116 with exit
code 1 — extractor_generic; no owner KNOWN 0; FLAKY 0

sase tool show 51d5e3ad66d41bb6ce0bca088a5f0375 -j

## Selected diagnostics

<!--sase:budget-span:open:kind=newest_diagnostics;id=1-->

**Diagnostics (untrusted program output):**

```text
== lint (docs contract) (failed exit 1) ==
[counts: output_bytes=807, output_lines=7, retained_bytes=807]
.venv-format/bin/python tools/check_docs
warning: contribute/development.md: over budget at 12611 words (cap 8000 for contribute/). This page may not grow. Split it: anything longer than one goal is two guides.
warning: contribute/perf-runbook.md: over budget at 16560 words (cap 8000 for contribute/). This page may not grow. Split it: anything longer than one goal is two guides.
warning: contribute/rust-backend.md: over budget at 10988 words (cap 8000 for contribute/). This page may not grow. Split it: anything longer than one goal is two guides.
error: reference/tui/agents-tab.md: over budget at 6020 words (cap 6000 for reference/). This page may not grow. Split it: anything longer than one goal is two guides.
check_docs: 1 error(s)
error: recipe `docs-lint` failed on line 1116 with exit code 1

```

<!--sase:budget-span:close:1-->

## Your next action

Inspect the monitor result, repair any failed or timed-out verification, and finish the
original task. %macros_enabled:true
