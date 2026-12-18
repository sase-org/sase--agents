# Chat History - ace-run (research.76.gem)

- **TIMESTAMP:** 2026-12-18 08:05:36 EST
- **MODEL:** agy/gemini-4-neon-xhigh
- **AGENT:** research.76.gem
- **PROMPT:** `~/.sase/multi_prompts/202612/gh_sase_org__sase-multiprompt-261218_074840.md`

## Prompt

%id(gem, clan=research.76)
%m:agy/gemini-4-neon-xhigh %q(1.5x, w=0.25)
#gh:gh_sase-org__sase 
You are researcher gem in a 3-researcher swarm.
The other researchers, `research.76.cdx`, `research.76.grk`, are independently investigating the same request and will write their own self-named reports ending in `__cdx.md` and `__grk.md`. Your report will end in `__gem.md`.

Conduct your research independently and form your own conclusions. Do NOT attempt to
locate, open, read, or otherwise consult the other researcher's report from this swarm,
even if it becomes available before you finish. Do not obtain that peer's findings
indirectly through its chat transcript, summaries, or requests to the peer. You may
independently use the same external sources, shared input material, and unrelated prior
research. You may check filenames or file existence to avoid overwriting your own
output, but do not inspect the peer's report contents. If you encounter its filename,
leave the report alone. The lead researcher will read every report and synthesize their
findings after you have all finished.

I want to work the ^usage-stats-view task in the ~/bob/sase.md file. I want you to lead the design on this one. Make sure you design this feature so it is intuitive, reliable, and (last but not least) beautiful!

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

The research and design report for `^usage-stats-view` is written, registered, and declared for commit:

- **Report:** [usage_stats_view_design__gem.md](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_25/sase/repos/research/202612/usage_stats_view_design__gem.md)
- **Registered artifact:** `research:202612/usage_stats_view_design__gem.md` (`file:explicit:749e9ff27529e7f654c463e6`)

### Summary of Critique & Requirement Adjustments

1. **Verdict:** Strong yes — adding a `Usage` view to `Statistics` backed by `sase stats usage` closes a real blind spot between live header pills and token-only `Overview`/`Models` telemetry, while absorbing the older [sase_usage.md](file:///home/bryan/bob/sase_usage.md) improvement goal without bloating the `Models` panel.
2. **Historical storage is a prerequisite (not optional):** `~/.sase/llm_provider_usage.json` is overwrite-in-place and `telemetry/metrics.sqlite` records zero subscription-allowance percentages. Because history starts forward-only, the view must ship with a **Day-1 live allowance strip + coverage banner** so it is immediately useful before multi-day trends accumulate.
3. **Define "enabled providers" carefully:** On `athena`, `claude` is routing-disabled (`source: "ace"`) precisely *because* its weekly window hit `0% left`, yet it remains collection-eligible. Defaulting to **collection-eligible providers** (including routing-disabled ones, badged `[disabled]`) and adding `-D/--include-disabled` for collection-disabled/historical providers with samples in range avoids hiding exhausted providers.
4. **Never merge or plot `summary.used_percent`:** Per `glossary:usage-window`, providers expose independent overlapping windows (`agy`: 4, `claude`: 2–3, `muse`: 2). Plot one exact `(provider, window_key)` series per lane, defaulting Overview to the headline `weekly` window (`is_weekly_all_window`) with a `g` / `-g` lens (`weekly` / `session` / `all`).
5. **Keep provider drilldown:** Yes — it earns its place by isolating secondary windows (`opus`, `sonnet`, `pro`, `flash`, `fast`, `pro_low`), a **per-reset-cycle depletion ledger** (peak %, time-to-exhaustion, disable downtime), and a **machine-local run/model/project correlation** table (explicitly labeled machine-local since accounts span `athena`/`apollo`/`mac`).
6. **Use aligned native eighth-block small-multiples instead of an overlaid Braille line plot:** Bundled `FiraCode-Regular.ttf` has **0/256 Braille glyphs** (`DejaVuSans.ttf` fallback Braille is 19% wider than box-drawing glyphs, misaligning plots in TUI & `resvg_py` PNG snapshots), whereas all 32 block elements (`▁`–`█`) and 128 box-drawing glyphs are native at exact `0.615em`. Aligned 3-row small-multiples band charts (24 vertical levels per lane, shared X-axis, vertical reset markers, burn-rate callouts) eliminate color collisions and sawtooth clutter while preserving snapshot reliability.

### Recommended Solution (3-Phase Rollout)

- **Phase 1 (`sase-core` history store):** Hook `sase_core::provider_usage::store::record_provider_usage_observation` (the single Rust choke point for both AXE 60s probes and Claude's passive hook) to append fail-open into a dedicated WAL SQLite database (`~/.sase/provider_usage_history.sqlite`, ~12–15 MB/yr) with tiered retention (`14d` raw samples, `2y` hourly min/max/last rollups, permanent per-reset-cycle ledger, `1y` sparse anomaly/reset/outage/disable events).
- **Phase 2 (Rust query + `sase stats usage` CLI):** Add `sase_core::provider_usage::history` query APIs, `sase_core_rs` bindings, and `sase stats usage` (`-r`, `-p`, `-g`, `-D`, `--json`, `--markdown`, `--plain`) sharing the existing `stats/render/` composer, card, and pace-bar primitives.
- **Phase 3 (TUI `Usage` view):** Register `"usage"` (`◒`, native FiraCode) as the 10th view in `STATISTICS_VIEW_SPECS` (preserving `1`–`9`), mark the `Project` chip `not applied` (matching `Perf`), reuse standard `j`/`k`/`Enter`/`Backspace` drilldown bindings plus `g`/`D`, and add live + headless SVG/PNG visual regression tests.
