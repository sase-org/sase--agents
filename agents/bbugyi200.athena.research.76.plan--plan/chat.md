# Chat History - ace-run (research.76.plan--plan)

- **TIMESTAMP:** 2026-12-18 08:33:17 EST
- **MODEL:** agy/gemini-4-neon-xhigh
- **AGENT:** research.76.plan--plan
- **PROMPT:** `~/.sase/multi_prompts/202612/gh_sase_org__sase-multiprompt-261218_074840.md`

**Plan:** /home/bryan/.sase/plans/202612/usage_stats_view.md


## Proposed Plan Preview

*Plan submitted for review.*

**Plan file:** `/home/bryan/.sase/plans/202612/usage_stats_view.md`

> <!-- sase:links:start -->
> ## Links
> | Relation | Artifact | Why |
> | --- | --- | --- |
> | derives-from | [research:202612/usage_stats_view/usage_stats_view__final.md][1] | Consolidated research design, storage architecture, visual mockups, and acceptance matrix for Statistics Usage and sase stats usage |
> [1]: https://github.com/sase-org/sase--research/blob/HEAD/202612/usage_stats_view/usage_stats_view__final.md
> <!-- sase:links:end -->
> # Usage Statistics View & `sase stats usage` Implementation Plan
> ## 1. Goal & Research Lineage
> Implement **Admin Center `Statistics → Usage`** (the 10th Statistics view) and its

*See full plan file for details.*

## Prompt

%id(plan, clan=research.76) %m:@xlarge
%wait:research.76.final %q(1.5x)
#gh:gh_sase-org__sase 
You are the planning agent for a research swarm. The request below was the swarm's
research brief; the lead researcher, `research.76.final`, has already answered it.
Plan the implementation its report recommends.

Original request (context; already researched):

I want to work the ^usage-stats-view task in the ~/bob/sase.md file. I want you to lead the design on this one. Make sure you design this feature so it is intuitive, reliable, and (last but not least) beautiful!

Can you do some research with the goal of helping me decide the best way to implement
this? Also, critique this plan in general. Is this a good idea? Would you take a
different approach? Make any adjustments to the requirements that you think are
justified but clearly call these out. End your analysis with a recommended solution.

Use this companion in either mode:

1. **Explicit report:** when the request includes one `@research:` reference, use exactly
   that report.
2. **Waited lead:** when launched with `%wait:` on a research lead, choose from the
   registered report records below. This supports both the swarm's `research.<id>.plan`
   segment and a standalone `%w:research.<id>.final #research/plan %m:@xlarge` follow-up.

Registered research report records from waited agents:

{% if wait is defined %}{% for a in wait.artifacts if a.kind == "markdown" and a.label and a.label.startswith("research:") %}
- wait_name={{ a.wait_name }} label={{ a.label }} source_path={{ a.source_path }} path={{ a.path }} ref={{ a.ref }}
{% endfor %}{% endif %}

Follow this contract:

1. **Find exactly one report.** An explicit `@research:` reference takes precedence and
   must identify the only report you use. Otherwise, select a record from the awaited
   lead `research.<id>.final` whose label is `research:<YYYYMM>/<name>/<name>__final.md`;
   this is the lead's source even if a linker publishes `<name>.md` while you work. If
   there is no `__final.md`, select a lead record labeled
   `research:<YYYYMM>/<name>/<name>.md` for a swarm without a linker. Ignore researcher
   drafts and every other producer. If the selected naming mode has zero or multiple
   matching reports, stop and report the missing or ambiguous input. Never guess from
   neighboring reports, use the newest file, or reconstruct the report from memory.
   Read the exact report with `sase artifact read`. Use its canonical `research:` label;
   if that label does not resolve from this project, use the record's `file:` `ref`
   snapshot instead. Derive `<YYYYMM>/<name>/` from the label, never today's date. Do
   not use another agent's absolute `source_path` as an edit target, and do not read
   researcher drafts or chat transcripts.
2. **The research is finished.** The original request was researched already. Do not
   repeat the research or write another report, and write nothing into the research
   sidecar.
3. **Go / no-go.** If the report recommends "don't build", "not yet", or says the work
   is blocked outside this repository, propose no plan. End with a short explanation
   citing the report. Use `/sase_questions` only if one answer would unblock a plan.
   This no-plan exit overrides the `#plan` instruction below.
4. **Requirements.** Adopt the report's recommended solution and explicitly called-out
   requirement adjustments as the baseline; do not relitigate them. Verify load-bearing
   claims against the target repository. Where the code contradicts the report, follow
   the code and say so in the plan. Never claim the user reviewed a report generated
   after launch.
5. **Open questions become plan decisions.** Add the report's open questions to the
   plan's `decisions:` frontmatter, with its recommendation or a defended default as
   each default, most important first. Ask now only if the answer changes the tier,
   phase graph, or architecture.
6. **Memory carve-out.** Memory or agent-instruction changes proposed by the report are
   out of scope unless the original request explicitly asked for them. For each such
   change, author a memory decision through `/sase_memory_write` that defaults to not
   making the change.
7. **Own the split.** Choose the plan tier, phases, and sizes. Treat the report's
   phasing as input. If it sequences several epics, plan the first independently
   landable one and list the rest as follow-ups.
8. **Lineage.** Add a plan `links:` entry
   `{ref: <research label>, relation: derives-from, description: <why this report informs the plan>}`.
   The link is optional lineage. If `sase plan propose` fails because of the `links:`
   entry or the artifact-link store for any reason, such as an unresolvable label or a
   cutover or other link-store error, delete the `links:` entry, name the report's
   `research:` label in the plan body instead, revalidate, and propose again. The
   audited read already records a `read` link. Never run, or offer the user,
   artifact-link repair or migration commands such as
   `sase artifact link import-indexes`.
9. **Propose the plan.** Follow `/sase_plan`: validate it and run `sase plan propose`.
   On **Staged**, finish through `/sase_final`. Never wait on, poll, or reread the
   proposal, and never spawn a coder.

Think this through thoroughly and create a plan using your `/sase_plan` skill. Choose and author the appropriate
tier, validate and revalidate until it passes, then submit it with `sase plan propose` (as the skill instructs)
before making any file changes.


## Response

Validated and staged the epic implementation plan [sase_plan_usage_stats_view.md](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_21/sase_plan_usage_stats_view.md) (`tier: epic`, `0 warnings`, 5 plan decisions) derived from `research:202612/usage_stats_view/usage_stats_view__final.md` (read via `file:explicit:a76d47a4181702ff26a95d51`).

### Summary of the Staged Epic Plan

- **Phases (5 `medium` direct-implementation phases):**
  1. `core-history-store` (`sase-core`): Dedicated WAL-mode SQLite allowance history store (`~/.sase/provider_usage_history.sqlite`), exact `merge_window` winner extraction and sparse event hooks in `provider_usage/store.rs`, fail-open post-lock writer, opportunistic compaction with a `128 MiB` cap, and `prune_provider_usage_history`.
  2. `core-stats-query-bindings` (`sase-core`, depends on `core-history-store`): Strict `SQLITE_OPEN_READ_ONLY` query reducer (uniform bins with `120`/`60`/`30`/`15` pre-binned width variants, jitter-tolerant reset detection, `burned_pp`, noise-guarded single-cycle pace, cycle ledger, low-incident neighbours), additive `provider: Option<String>` filter on `AgentRunStatsRequestWire`, and registered PyO3 bindings with round-trip tests.
  3. `usage-config-loader` (`sase`, depends on `core-stats-query-bindings`): `sase-core-revision.txt` ratchet and `tools/validate_sase_core_rs` probes, `llm_provider.usage_metrics.history_days` in [default_config.yml](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_21/src/sase/default_config.yml) and [sase.schema.json](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_21/src/sase/config/sase.schema.json), Python facades, Textual-free `src/sase/stats/usage/` loader, `usage_stats_envelope`, early `view == "usage"` branch in [loader.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_21/src/sase/stats/loader.py), and unit tests.
  4. `usage-renderers-and-cli` (`sase`, depends on `usage-config-loader`): `FiraCode`-safe Rich Overview, Rich Drilldown, and Markdown renderers with wide/medium/narrow/ASCII breakpoints, `sase stats usage` CLI wiring, and renderer/CLI tests.
  5. `tui-statistics-usage-and-docs` (`sase`, depends on `usage-renderers-and-cli`): 10th Statistics view in [registry.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_21/src/sase/stats/registry.py) (keeping `STATISTICS_VIEW_DIGIT_MAP` strictly `1`–`9`), `StatisticsPane` integration with `Project · not applied` styling and in-memory `j`/`k`/`g`/`Enter`/`Backspace`/click/resize handling, `StatisticsHelpModal` Usage documentation, 9-view test and PNG golden updates plus new Usage visual snapshots, and reference doc updates.

- **Embedded Plan Decisions (5, ordered by importance):**
  1. `chart_y_axis` (default: `used_percent` vs `remaining_percent`)
  2. `overview_default_lens` (default: `weekly` vs `all`)
  3. `drilldown_local_activity` (default: `include` vs `omit`)
  4. `raw_retention_days` (default: `days_90` vs `days_14`)
  5. `view_glyph` (default: `square_meter` `▣` vs `half_circle` `◒`)

- **Verified Codebase Adjustments Incorporated:**
  - Added an additive `provider: Option<String>` filter to `sase-core`'s `AgentRunStatsRequestWire` so single-provider Drilldown can obtain per-provider run totals and `work.projects` through `query_run_stats`.
  - Sequenced `just ratchet-core-revision` in Phase 3 after Phases 1–2 land in `sase-core`.
  - Paired `default_config.yml` and `sase.schema.json` updates for `history_days`.
  - Accounted for explicit `k` → `prev_row` routing on `usage` alongside Footprint's `keep_feature: "k"`, rendering the 4 KPI cards in `#statistics-body` (hiding the 5-tile `#statistics-tiles` row), and the full set of 9-view tests and Statistics/picker PNG goldens.

No finalizer payload submission was required (`sase final context -f json` reported `submission_required: false`, `unscanned_writes: []`), and the staged plan proposal (`a3e12587-5acb-425c-a1c9-b0a3141d7cae`) is ready for host adoption.
