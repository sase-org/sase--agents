# Chat History - ace-run (research.7g.gem)

- **TIMESTAMP:** 2026-12-21 08:23:16 EST
- **MODEL:** agy/gemini-4-neon-xhigh
- **AGENT:** research.7g.gem
- **PROMPT:** `~/.sase/multi_prompts/202612/gh_sase_org__sase-multiprompt-261221_075450.md`

## Prompt

%id(gem, clan=research.7g)
%m:agy/gemini-4-neon-xhigh %q(1.5x, w=0.25)
#gh:gh_sase-org__sase 
You are researcher gem in a 4-researcher swarm.
The other researchers, `research.7g.cdx`, `research.7g.cld`, `research.7g.grk`, are independently investigating the same request and will write their own self-named reports ending in `__cdx.md` and `__cld.md` and `__grk.md`. Your report will end in `__gem.md`.

Conduct your research independently and form your own conclusions. Do NOT attempt to
locate, open, read, or otherwise consult the other researcher's report from this swarm,
even if it becomes available before you finish. Do not obtain that peer's findings
indirectly through its chat transcript, summaries, or requests to the peer. You may
independently use the same external sources, shared input material, and unrelated prior
research. You may check filenames or file existence to avoid overwriting your own
output, but do not inspect the peer's report contents. If you encounter its filename,
leave the report alone. The lead researcher will read every report and synthesize their
findings after you have all finished.

I want to work the ^fix-auto-refresh-issue task in the ~/bob/sase.md file.

Can you do some research with the goal of helping me decide the best way to implement
this? Also, critique this plan in general. Is this a good idea? Would you take a
different approach? Make any adjustments to the requirements that you think are
justified but clearly call these out. End your analysis with a recommended solution. 
First run `sase repo open research -r "Write this research report"` and use the path it prints as `<research checkout>`. Write this research to a new markdown file under `<research checkout>/202612/`.
Choose a descriptive filename stem yourself, but the filename MUST end with the
`__gem` suffix, i.e. `<stem>__gem.md` (double underscore before the
suffix). Create the report without overwrite: if the exact file already exists, pick a
different stem instead of replacing it.


After the write succeeds, register the report as a durable snapshot:

sase artifact create -p "<absolute-report-path>" -l "research:<repo-relative-report-path>"

Use the report's actual absolute path under the opened research checkout and its path relative to the research repo root
(for example
`research:202609/topic__a.md`),
including any subdirectory the steps above put it in. Do not derive the label from
the current month, the clock, or a guessed name.
Do not pass `--move`; the source stays in the research repo for later reorganization. If
registration itself fails, report that failure — do not report the research task as
fully complete.

## Response

Independent research on `^fix-auto-refresh-issue` is complete and saved to [agents_tab_auto_refresh_staleness__gem.md](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_24/sase/repos/research/202612/agents_tab_auto_refresh_staleness__gem.md) (registered as durable artifact `file:explicit:a77c0ced70b56ce8a5cadc35` under label `research:202612/agents_tab_auto_refresh_staleness__gem.md`).

### Key Findings (Backed by Live `athena` Telemetry & Microbenchmarks)

1. **Two interlocking failures drive the staleness—not a single missing watch:**
   - **Detection & queueing blindness**:
     - Commit `5675607a8b` disabled both project-level `.ace_refresh_pulse` events ([_watcher.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_24/src/sase/ace/tui/actions/event_refresh/_watcher.py#L226-L231)) and `index`/`pulse` token drift ([_compare.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_24/src/sase/ace/tui/actions/event_refresh/_surface_tokens/_compare.py#L118-L119)) whenever `_watcher_active()` is `True`, leaving the 10 s token probe blind to writes inside `artifacts/ace-run/YYYYMM/DD/<ts>/`.
     - `_watcher_active()` ([_watcher.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_24/src/sase/ace/tui/actions/event_refresh/_watcher.py#L263-L265)) never checks whether the `ace-fs-watcher` thread is alive, while [_fs_watcher_core.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_24/src/sase/ace/tui/util/_fs_watcher_core.py#L197-L200) silently terminates it on any `RuntimeError` (and [_fs_watcher_runner.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_24/src/sase/ace/tui/util/_fs_watcher_runner.py#L61-L62) omits `IN_CLOEXEC`). In live logs, `source="watcher"` loads dropped from 106 to **0** across the last 3 consecutive sessions (15.7+ hours).
     - `_probe_agents_token` ([_probe.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_24/src/sase/ace/tui/actions/event_refresh/_surface_tokens/_probe.py#L182-L207)) stats `agent_artifact_index.sqlite` but **omits `agent_artifact_index.sqlite-wal`**, blinding macOS and non-watcher fallbacks to uncommitted WAL writes (observed `4.75 MB` active WAL).
     - Additional gaps: day-shard creation (`ace-run/YYYYMM/DD`) poisons off-tab deltas with `unknown_watcher_path`; broad loads wipe newly queued delta dirs in `finally:` ([_auto_refresh_surface_agents.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_24/src/sase/ace/tui/actions/event_refresh/_auto_refresh_surface_agents.py#L246)); `.sase` `RUNNING` claims never route to `"agents"`; fleet refresh only runs as a side effect of local loads; and `_observe_machine_capacity_drift` ([_auto_refresh_capacity.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_24/src/sase/ace/tui/actions/event_refresh/_auto_refresh_capacity.py#L383-L444)) recorded **1,522 `capacity_drift` events** (including `20261221080806` missing for **325+ seconds** despite already being indexed in SQLite!) without reconciling the exact drifted dirs it already identified.
   - **Hidden production performance cliff in exact deltas**:
     - `try_scoped_worker_boundary` ([_loading_delta_scaled.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_24/src/sase/ace/tui/actions/agents/_loading_delta_scaled.py#L283-L287)) unconditionally returns `None` when `len(dismissed_bundle_snapshot) > 0`. On `athena`, `dismissed_bundle_identities_snapshot()` has **80,922 entries** (`465 ms` cold; `256 ms` set rebuild per load), making the scoped-delta fast path **100% dead code in production**. Every 1–6 row delta falls back to full-corpus preparation (`2.0–3.97 s` in live logs), starving `_agents_loading` across auto-refresh ticks.

### Critique & Requirement Adjustments

- **Verdict**: Worth fixing urgently, but **do not** revert `5675607a8b`, shorten broad-refresh timers, or only patch Linux `inotify` heuristics—doing so would either violate the idle-host CPU diet (`docs/contribute/perf-runbook.md`) or leave macOS and directory-race gaps broken.
- **Justified scope adjustments**:
  1. **Include fixing `try_scoped_worker_boundary` + cached dismissed-bundle lookup indexing**—otherwise increasing delta frequency multiplies 2–4 s full-corpus prep stalls.
  2. **Move local change detection into a `sase-core` SQLite `change_seq` cursor (`decisions:rust-core-required`)**, demoting Linux `inotify` to an optional low-latency wakeup nudge for Linux + macOS + multi-client parity.
  3. **Cover non-artifact node channels explicitly** (`.sase` `RUNNING` claims, remote fleet decoupling, `agent_tribes.json`, `dismissed_agents.json`, finalizer status writes).
  4. **Promote `capacity_drift` from passive logging to a rate-limited exact-delta self-heal**.
  5. **Gate completion on quantitative SLOs** (0 persistent `capacity_drift` > 15 s, `< 150 ms` p95 exact-delta `prep` with 80k+ dismissed bundles, 0 SQLite queries on idle ticks, `< 20 ms` j/k p95).

### Recommended Solution (Two Phases)

- **Phase 1 (`sase`, immediate wins)**: Remove the blanket `dismissed_bundle_snapshot` bailout in `try_scoped_worker_boundary` using a cached pre-indexed dismissed lookup (cuts solo delta prep `432 ms -> 100 ms` immediately and `2–4 s -> < 150 ms` in live TUI); check thread liveness in `_watcher_active()` + log `RuntimeError` + add `IN_CLOEXEC`; add `-wal` + `agent_tribes.json` + `dismissed_agents.json` to `_probe_agents_token`; fix day-shard fallback poisoning, broad-load queue wiping, and `notification` 23-row burst amplification; wire `capacity_drift` to schedule rate-limited exact delta reconciles; and decouple fleet refreshes from local load side effects.
- **Phase 2 (`sase-core` + `sase`, architectural fix)**: Add schema v40 `change_seq` + `agent_artifact_tombstones` + `index_epoch` to `agent_artifact_index.sqlite` in `sase-core` (`storage.rs`) with a `query_agent_artifact_changes_since(epoch, seq, limit)` FFI binding (`0.062 ms` cursor check). Idle ticks perform only 2 `stat()` calls (`sqlite` + `-wal`); Linux `inotify` shrinks from **233+ dynamic directory watches to < 10 static watches** (`~/.sase/`, `notifications/`, and the single selected live agent's `live_reply.md`), delivering exact O(delta) freshness on Linux and macOS with zero idle CPU regression.
