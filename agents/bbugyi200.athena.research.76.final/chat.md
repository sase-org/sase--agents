# Chat History - ace-run (research.76.final)

- **TIMESTAMP:** 2026-12-18 08:21:38 EST
- **MODEL:** agy/gemini-4-carbon-high
- **AGENT:** research.76.final
- **PROMPT:** `~/.sase/multi_prompts/202612/gh_sase_org__sase-multiprompt-261218_074840.md`

## Prompt

%clan(research.76, tribe=research, summary=[[[bold]RESEARCH PROMPT:[/bold] I want to work the ^usage-stats-view task in the ~/bob/sase.md file. I want you to lead the design on this one. Make sure you design this feature so it is intuitive, reliable, and (last but not least) beautiful!

Can you do some research with the goal of helping me decide the best way to implement
this? Also, critique this plan in general. Is this a good idea? Would you take a
different approach? Make any adjustments to the requirements that you think are
justified but clearly call these out. End your analysis with a recommended solution.]]) %id:research.76.final %m:@xxl
%wait:research.76.cdx %wait:research.76.grk %wait:research.76.gem %q(1.5x, w=0.25)
#gh:gh_sase-org__sase 
You are the lead researcher: 3 independent researchers have reported on the request
below, and you will add your own research and merge every perspective into one
consolidated report.

SASE derives your plan's links from the artifacts you read this turn; use
`sase artifact read` for context you actually used.

Research request:

I want to work the ^usage-stats-view task in the ~/bob/sase.md file. I want you to lead the design on this one. Make sure you design this feature so it is intuitive, reliable, and (last but not least) beautiful!

Can you do some research with the goal of helping me decide the best way to implement
this? Also, critique this plan in general. Is this a good idea? Would you take a
different approach? Make any adjustments to the requirements that you think are
justified but clearly call these out. End your analysis with a recommended solution.

A planning agent, `research.76.plan`, will turn your report into an implementation
plan, so state your verdict (build, don't build, or not yet) plainly and give every
open question a recommended default.

When you author or carry over Mermaid diagrams, load `/mermaid_diagrams` before
drafting, even when no image or diagrams companion runs. The skill has the shared
figure-selection, styling, and PDF-render review rules. If the provider skill is not
deployed, verify the edited plugin's guide with `sase macro show skill/mermaid_diagrams --format raw` (or
`sase macro show /mermaid_diagrams --format raw`) and use the form this host supports.
This guidance does not enable a companion diagrams agent.

The researchers' registered reports:

{% for a in wait.artifacts if a.kind == "markdown" and a.label and a.label.startswith("research:") %}
- wait_name={{ a.wait_name }} label={{ a.label }} source_path={{ a.source_path }} path={{ a.path }} ref={{ a.ref }}
{% endfor %}

Month directory (create it if missing):

First run `sase repo open research -r "Write the swarm research reports"` and use
the path it prints as `<research checkout>`. The month directory is
`<research checkout>/202612`; create it if missing.

Steps:

1. From the registered reports above, identify exactly one report per expected suffix
   in cdx, grk, gem, belonging to this
   dispatch's `research.76.cdx`, `research.76.grk`, `research.76.gem` dependencies, matching by `wait_name` and the canonical research
   label's existing `__<suffix>.md` suffix. Never reassign suffixes from list order.
   Read each report through its canonical research reference (or the `ref` field's
   `file:<id>` reference if the original has
   moved) using `sase artifact read`. Do not read predecessor chat transcripts. If the
   records above do not identify exactly one report per expected suffix, stop and report
   the missing or ambiguous input instead of guessing.
2. Research the request yourself, prioritizing gaps, weak evidence, and disagreements
   between the reports.
3. Pick a descriptive stem `<name>` that collides with nothing in the month directory
   (do NOT end the name with `_consolidated` or `_<YYYYmmdd>` or anything similar unless
   it relates to the research topic), create `<month-dir>/<name>/`, and move each report
   inside it as `<name>__<suffix>.md`, preserving its existing suffix. Each report's
   `source_path` is provenance for where it lives in your own opened research checkout;
   resolve its canonical repo-relative path there before moving it. Never modify the
   other agents' checkouts or the stored snapshot recorded at `ref` — only the copy in
   your own checkout moves. Preserve every file and never overwrite: on any collision,
   pick a different stem first.
4. Write the consolidated report to `<name>/<name>__final.md`: merge the strongest findings
   from every report above and your own research, resolve conflicts, cut duplication,
   and add missing critical context without unnecessary length.

   Do not create `<name>/<name>.md`, not even as a placeholder, because the linker
   agent `research.76.linker` publishes it from your report.

5. After the write succeeds, register the consolidated report as a durable snapshot so
   the linker agent `research.76.linker` and planning
   agent `research.76.plan` can find it:

   sase artifact create -p "<absolute-report-path>" -l "research:<repo-relative-report-path>"

   Use the consolidated report's actual absolute path and its path relative to the
   research repo root, for example `research:202609/<name>/<name>__final.md`. Register
   only the consolidated report, and do not pass `--move`. If registration fails,
   report that failure; do not report the task as fully complete.

Final layout:

```text
<month-dir>/<name>/
├── <name>__cdx.md
├── <name>__grk.md
├── <name>__gem.md
└── <name>__final.md
```

## Response

**Verdict: BUILD.**

I consolidated the three independent studies ([usage_stats_view__cdx.md](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23/sase/repos/research/202612/usage_stats_view/usage_stats_view__cdx.md), [usage_stats_view__grk.md](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23/sase/repos/research/202612/usage_stats_view/usage_stats_view__grk.md), and [usage_stats_view__gem.md](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23/sase/repos/research/202612/usage_stats_view/usage_stats_view__gem.md)) with direct codebase, font, and live-state verification into [usage_stats_view__final.md](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23/sase/repos/research/202612/usage_stats_view/usage_stats_view__final.md) (`research:202612/usage_stats_view/usage_stats_view__final.md`, registered as `file:explicit:a76d47a4181702ff26a95d51`).

### Core Finding & Recommended Architecture

SASE currently retains **zero historical subscription-allowance samples** — `~/.sase/llm_provider_usage.json` ([store.rs](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23/sase/repos/linked/sase-core/crates/sase_core/src/provider_usage/store.rs#L302-L364)) overwrites each provider's `windows` map in place under a `512 KiB` cap, and `~/.sase/telemetry/metrics.sqlite` neither stores allowance percentages nor runs when `telemetry.enabled: false`. `^usage-stats-view` should therefore ship as two paired pieces:

1. **Fail-open Rust history store & query reducer in `sase-core` (`decisions:rust-core-required`):**
   - Extract **only per-window `merge_window` winners** inside `record_provider_usage_observation` ([store.rs](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23/sase/repos/linked/sase-core/crates/sase_core/src/provider_usage/store.rs#L1228-L1252)) so partial Claude stream events and out-of-order batches never fabricate duplicate timestamps or stale lows.
   - Commit `llm_provider_usage.json` under lock first, release `llm_provider_usage.lock`, and append winning observations fail-open to a dedicated WAL SQLite database (`~/.sase/provider_usage_history.sqlite`, `0600` permissions, reusing `rusqlite 0.32` `bundled` + `enable_wal_mode` from [telemetry/store.rs](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23/sase/repos/linked/sase-core/crates/sase_core/src/telemetry/store.rs#L527-L566)) with `90d` raw `WITHOUT ROWID` samples (`llm_provider.usage_metrics.history_days: 90`, `0` disables), `2y` `1h` min/max/first/last/resets rollups, `2y` materialized reset-cycle ledger, and sparse transition/anomaly events (`128 MiB` safety cap).
   - Serve read-only queries (`OpenFlags::SQLITE_OPEN_READ_ONLY`) with jitter-tolerant reset detection, precomputed width-variant bins (`120 / 60 / 30 / 15` cells), cumulative positive burn (`burned_pp`), noise-guarded single-cycle pace, and low-incident neighbour observations.
2. **Shared Textual-free loader & `FiraCode`-native renderer in `sase`:**
   - Power both **Admin Center `Statistics → Usage`** (appended as the 10th entry in [registry.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23/src/sase/stats/registry.py#L194-L441), glyph `▣`) and **`sase stats usage`** (`-D`, `-f {json,markdown,rich}`, `-g {all,session,weekly}`, `-j`, `-p PROVIDER`, `-r RANGE`, `-w WINDOW`, envelope `sase.stats.usage` v1) from one `sase.stats.usage.load_usage_stats` loader.

### Key Requirement Adjustments & Resolved Defaults for `research.76.plan`

- **Dual-polarity chart vs. badges:** Plot **`% used` (`0–100%`, `used_max` per bucket)** in aligned eighth-block (`▁..█`) small-multiple lanes so idle plans stay quiet at the baseline (`▁▁`) and `100% used` cap hits rise to the red top rail without erasing brief exhaustions before a reset — while displaying **`Left` (now)** and **`Low` (lowest remaining in range)** as `% left` in SASE's 10-bucket header capacity palette.
- **Never merge overlapping windows (`glossary:usage-window`):** Default Overview to `Weekly` headline lanes with inline secondary-window chips (flagging any `< 20% left` or in-range `0% low`), and bind `g` / `-g` to switch between `weekly`, `session`, and `all` window lenses in-memory.
- **"Enabled providers" = `eligible_usage_providers()`:** Keep routing-disabled providers visible with a `[disabled]` badge (so an exhausted provider at `0% left` is never hidden), ignore header `indicator` hiding (`muse/session` stays visible), and surface non-eligible providers with in-range samples under `History only` / `-D`.
- **Provider Drilldown is strongly justified (`Enter` / `-p <provider>`, `Backspace` up):** Hosts in-memory `j`/`k` window focus across all windows of that provider, an 8-row high-resolution hero chart, a Reset-Cycle & Low-Incident Ledger, collector/disable status, and a `"Local activity on <machine> (correlation, not billing)"` summary card (kept off Overview so Overview stays `< 10 ms` and independent of `telemetry.enabled`).
- **Scope, offline, picker, and font contracts:** Mark `Project` chip `not applied` in TUI; keep `r` and `sase stats usage` strictly offline/read-only; leave `STATISTICS_VIEW_DIGIT_MAP` strictly `1`–`9` (preserving empty-picker `0` literal/no-op tests in [test_statistics_view_picker_modal.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23/tests/ace/tui/test_statistics_view_picker_modal.py#L160-L175)); accept `k` as `prev_row` on `Usage`; and use native [FiraCode-Regular.ttf](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23/src/sase/ace/tui/fonts/FiraCode-Regular.ttf) glyphs (`▣`, `▁..█`, `╵`, `·`, `×`), avoiding Braille and `↻` (`U+21BB`), which are absent from `FiraCode`.
