# Chat History - ace-run (research.62.linker.w0--plan)

- **TIMESTAMP:** 2026-11-16 07:44:45 EST
- **MODEL:** claude/opus
- **AGENT:** research.62.linker.w0--plan

**Plan:** /home/bryan/.sase/plans/202611/tui_storm_trust_heap_recovery.md


## Proposed Plan Preview

*Plan submitted for review.*

**Plan file:** `/home/bryan/.sase/plans/202611/tui_storm_trust_heap_recovery.md`

> # Recover TUI speed: stop the hijack storm, fix the trust-root defect, shrink the heap
> ## Problem
> The consolidated research report
> `research:202611/tui_hijack_storm_trust_root_and_heap/tui_hijack_storm_trust_root_and_heap.md`
> (read it with `sase artifact read`) found three separate slowdowns stacked on top of
> each other. Each one has a narrow fix:
> | #   | Problem                                                  | Since                                    | Cost                                                                                                                                                                              |
> | --- | -------------------------------------------------------- | ---------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
> | A   | Hijack-decision storm                                    | `d26b581253` (2026-11-16)                | RSS 20-35 GB plus up to 30 GB swap; 31 of 45 threads stuck; 26% of wall time frozen; 50 s GC pauses; every other `asyncio.to_thread` user, including agent loads, waits behind it |
> | B   | Trust/config root defect makes construction O(projects²) | `021cd73021` / `ea4121387b` (2026-11-12) | `app_construct_seconds` 0.7-1.0 s → 5.2-6.3 s; about 6 s more on cold agent-identity discovery                                                                                    |

*See full plan file for details.*

## Prompt

#gh:gh_sase-org__sase Can you help me fix the issues uncovered by the
tui_hijack_storm_trust_root_and_heap.md file in the research sidecar repo with the goal
of speeding up the TUI? Think this through thoroughly and create a plan using your `/sase_plan` skill. Choose and author the appropriate
tier, validate and revalidate until it passes, then submit it with `sase plan propose` (as the skill instructs)
before making any file changes.
 %m:@xlarge %w:research.62.linker

## Response

Locating the research report now; the first read attempt used the wrong reference syntax.

Read the research report; now inspecting the hijack-decision cache code it blames (problem A).

Tracing which hijack lookups hit the full archive scan, so the plan's "row-local resolver" scope is precise.

Hijack storm mechanism confirmed at HEAD; now checking the trust/config root defect (problem B).

Both acute defects are confirmed live at HEAD. Now checking sase-core for the index-marker and slim-list facts behind the heap work.

Mapping the remaining startup and heap hot spots (monitor reconcile, AXE snapshots, caches) before drafting the epic's phase graph.

Checking the live trust store to size the trust-key compatibility work, then I'll draft the plan.

Exploration done; confirming log-rotation details, then writing the epic plan file.

Writing the epic plan now: 14 phases covering every stage in the report, each later stage gated on fresh measurements.

The plan passes validation with zero warnings. Running the plain revalidation, then proposing it.

Staged. Finishing through `/sase_final`.

I've written the plan as a 14-phase epic, validated it (0 warnings), and submitted it with `sase plan propose`, which reported it as staged for your review. Nothing starts until you approve it. No repository files were changed.

**What I confirmed in the code at HEAD (`0731d06c5a`):**
- **The hijack storm is still live.**
  - The decision cache is keyed on the roster generation, which changes on every refresh. Any result that arrives late is thrown away, so the cache never fills.
  - Every footer refresh schedules the decision twice, and the work runs on Python's shared default thread pool with no limit.
  - The archive scans go beyond the `find_named_agent` one the report names. The session and clan lookups also read every agent's `agent_meta.json`. The hotfix therefore adds hooks so those lookups answer from the TUI's in-memory roster instead.
- **The trust-root defect is still live.** Any directory containing a `sase.yml` counts as a project root, so `<repo>/sase` gets picked as the checkout root. The fallback meant to handle this never runs. Your trust store holds exactly one acknowledgment, filed under that wrong key, which is why every numbered workspace prints "skipped (no-acknowledgment)".

**The phases, in the report's recommended order:**
1. **Start in parallel right away:**
   - `storm-hotfix`: only offer the hijack decision for rows that pass the cheap check, key the cache on stable row identity, run it on one dedicated worker where the newest request wins, and never scan the archive from the TUI.
   - `telemetry-guardrails`: a busy-thread gauge in the memory heartbeat, at least 24 h of stall logs, and a size cap on the 585 MB trace file.
   - `trust-memo`: caching that changes no trust verdicts, plus a test that config merges grow linearly with project count.
   - `loader-memos`: stop recomputing the alias map, TTL config and enrichment for every agent on each load.
   - `indexed-name-lookups`: replace the archive scans behind the CLI and `,k` hijack lookups with sase-core index queries.
   - `stale-index-rows`: clear the ~12.5k index rows wrongly stuck at "running".
2. **Then:**
   - `trust-root`: enforcement and `sase config trust allow` resolve the same checkout root.
   - `provider-discovery-deferral`: build the project tab shortcuts after first paint.
   - `startup-critical-path`: lazy imports, plus monitor reconcile and AXE snapshots moved off startup.
3. **Heap work:** `heap-census` measures what is actually holding memory after the storm fix. It feeds `slim-list-rows` and `bounded-log-caches`.
4. **Last:** `interaction-pass` (j/k and the detail panel), then `soak-verify`, which checks everything against the report's baseline numbers.

Every phase after the hotfix re-measures first. If its target cost has already disappeared, it records that and shrinks its scope. That's because the report notes several costs were made worse by the storm itself.

**Three decisions you'll answer at approval:**
- **`hotfix_reinstall`** (default yes): the hotfix phase proposes a gated `just install` so your running TUI stops storming early.
- **`trust_ack_compat`** (default `cutover`): drop the one old acknowledgment and re-run `sase config trust allow` once in the primary checkout. After that every workspace shares it. The alternative keeps old acknowledgments working behind a temporary feature flag.
- **`tui_perf_memory`** (default no): add the "off the event loop is not off the shared thread pool" rule to `tui_perf.md`. It defaults to no because you didn't request it and it doesn't correct anything false in the note.

**Until the hotfix is installed, a few things are yours to do:**
- Quit the live TUI when you're not using it, because any build from `d26b581253` on will storm again.
- Unset `SASE_TUI_GC_CENSUS` on the live TUI. The census alone takes an 11.5 s walk on the UI thread.
- Expect to re-run `sase config trust allow` once per host after the trust-root phase lands, if you keep the `cutover` default.
