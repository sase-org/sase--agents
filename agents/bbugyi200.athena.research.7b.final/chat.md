# Chat History - ace-run (research.7b.final)

- **TIMESTAMP:** 2026-12-19 14:45:11 EST
- **MODEL:** agy/gemini-4-carbon-high
- **AGENT:** research.7b.final
- **PROMPT:** `~/.sase/multi_prompts/202612/gh_sase_org__sase-multiprompt-261219_140020.md`

## Prompt

%clan(research.7b, tribe=research, summary=[[[bold]RESEARCH PROMPT:[/bold] I want to work the ^fix-main-deck task in the ~/bob/sase.md file.

Can you do some research with the goal of helping me decide the best way to implement
this? Also, critique this plan in general. Is this a good idea? Would you take a
different approach? Make any adjustments to the requirements that you think are
justified but clearly call these out. End your analysis with a recommended solution.]]) %id:research.7b.final %m:@xxl
%wait:research.7b.cdx %wait:research.7b.grk %wait:research.7b.gem %q(1.5x, w=0.25)
#gh:gh_sase-org__sase 
You are the lead researcher: 3 independent researchers have reported on the request
below, and you will add your own research and merge every perspective into one
consolidated report.

SASE derives your plan's links from the artifacts you read this turn; use
`sase artifact read` for context you actually used.

Research request:

I want to work the ^fix-main-deck task in the ~/bob/sase.md file.

Can you do some research with the goal of helping me decide the best way to implement
this? Also, critique this plan in general. Is this a good idea? Would you take a
different approach? Make any adjustments to the requirements that you think are
justified but clearly call these out. End your analysis with a recommended solution.

A planning agent, `research.7b.plan`, will turn your report into an implementation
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
   dispatch's `research.7b.cdx`, `research.7b.grk`, `research.7b.gem` dependencies, matching by `wait_name` and the canonical research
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
   agent `research.7b.linker` publishes it from your report.

5. After the write succeeds, register the consolidated report as a durable snapshot so
   the linker agent `research.7b.linker` and planning
   agent `research.7b.plan` can find it:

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

**Verdict: BUILD** — implement a two-phase pure-Python fix in `sase` (with Batch 2 Rust audit-log indexing deferred as an optional `sase-core` follow-up under `decisions:rust-core-required`).

### Consolidated Research & Artifact Registration

All three researcher reports were audited via `sase artifact read`, moved into the `202612/main_deck_fast_plans_and_decisions/` folder, and merged with lead-researcher codebase, screenshot, and test-suite verification into the consolidated report (leaving `main_deck_fast_plans_and_decisions.md` uncreated for `research.7b.linker`):

- Consolidated report: [main_deck_fast_plans_and_decisions__final.md](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_25/sase/repos/research/202612/main_deck_fast_plans_and_decisions/main_deck_fast_plans_and_decisions__final.md)
  - Registered label: `research:202612/main_deck_fast_plans_and_decisions/main_deck_fast_plans_and_decisions__final.md`
  - Snapshot ref: `file:explicit:ee1692b6aae23ee1bf37bbcb`
- Companion reports:
  - [main_deck_fast_plans_and_decisions__cdx.md](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_25/sase/repos/research/202612/main_deck_fast_plans_and_decisions/main_deck_fast_plans_and_decisions__cdx.md)
  - [main_deck_fast_plans_and_decisions__grk.md](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_25/sase/repos/research/202612/main_deck_fast_plans_and_decisions/main_deck_fast_plans_and_decisions__grk.md)
  - [main_deck_fast_plans_and_decisions__gem.md](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_25/sase/repos/research/202612/main_deck_fast_plans_and_decisions/main_deck_fast_plans_and_decisions__gem.md)

### Key Findings & Conflict Resolutions

1. **Screenshot forensics overrule pre-propose draft streaming (`cdx` & `gem` overrule `grk`):** In [20261219_100242.png](file:///home/bryan/bob/img/20261219_100242.png), `sase-20s.w0` is already `Stopped (TALE)` (`0 --plan ✓`, `1 --gate ▲`, `<enter> review tale plan`) 11+ minutes after `sase plan propose`. Scrollbar geometry (`scroll_y == 0`) and absent `SESSION` macro chips prove `DetailHeaderSummary` dropped to `None` at the 150 ms full render ([_agent_display_render_main.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_25/src/sase/ace/tui/widgets/prompt_panel/_agent_display_render_main.py#L155)), erasing `SASE CONTEXT` and flipping `Main` into false `SPREAD`. Publishing `live_plan.json` from `sase plan validate` fixes none of the stopped-review failure and is rejected.
2. **Temporal + cache bottlenecks (`0.2–70 ms` Batch 1 stalled for `1.8–3.6 s`):**
   - [_agent_display_header_worker.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_25/src/sase/ace/tui/widgets/prompt_panel/_agent_display_header_worker.py#L99-L227) puts fast `plan-bead`/`questions` lookups behind `1.8–3.6 s` Batch 2 scans of 122+ MB append logs on one thread, self-cancels when Batch 1 narrows `lanes` (`active.lanes == request.lanes`), and livelocks under `refresh: 2s` (`active.request.agent is request.agent`).
   - [agent_session_preview_cache.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_25/src/sase/ace/tui/models/agent_session_preview_cache.py#L211-L265) resolves and discards `AgentPlanEnrichment`, while [agent_associated_plan.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_25/src/sase/ace/tui/models/agent_associated_plan.py#L86-L149) inspects only the session root — missing or showing stale `v1` plans on native plan-chain sessions whose question-first continuation (`2 --plan`) or `--2` feedback turn authored the active plan.
   - [_agent_display_header_summary_cache.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_25/src/sase/ace/tui/widgets/prompt_panel/_agent_display_header_summary_cache.py#L64-L85) omits the Plan Decisions sheet state from `_LANE_FIELDS["plan-bead"]` digests and resets a single `cached_monotonic` across partial merges.
3. **Viewport displacement + session-container rendering (`cdx` + `gem` + spec audit):**
   - **Both `SPREAD` and `PAGED` lose `Context`:** In `SPREAD`, `spread_block_card(document, "context")` ([card_documents.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_25/src/sase/ace/tui/widgets/decks/card_documents.py#L57-L72)) falls through from blockless `Context` to `Reply`, scrolling `PLAN` off screen even after `,J`; in `PAGED`, sticky `preferred_card = "reply"` flips away from `Context` as soon as `SASE CONTEXT` overflows 1.5 viewports.
   - **Session-container formatting bug:** [_agent_context.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_25/src/sase/ace/tui/widgets/prompt_panel/_agent_context.py#L254-L289) hits `continue` on session containers before registering `responsive_ranges["PLAN"]`, breaking `Goal:` wrapping and `Plan Decisions` indentation.
   - **Spec preservation:** Keep `,J` sticky per [agents-main-deck.md](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_25/docs/reference/tui/agents-main-deck.md#L107) and [test_deck_context_landing.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_25/tests/ace/tui/widgets/decks/test_deck_context_landing.py#L105), and keep `AGENT PROMPT` + secondary `SASE CONTEXT` lanes expanded by default so `,/` prompt search continues to work ([agents-main-deck.md](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_25/docs/reference/tui/agents-main-deck.md#L161)).

### Recommended Solution & Open-Question Defaults for `research.7b.plan`

- **Phase 1 (Pipeline & Cache):** Unify session-container plan target resolution with a zero-I/O `AgentPlanEnrichment` + frozen `PlanDecisionSheetSnapshot` peek cache; use `immediate_detail_header_summary` in `_update_display_impl`; split `_AgentDetailHeaderEnrichmentService` into Fast (Batch 1) and Slow (Batch 2/3) single-flight executors with semantic identity + subset (`<=`) dedup and per-lane timestamps; and repaint Fast-Lane content changes directly without a second 150 ms debounce.
- **Phase 2 (Viewport & Presentation):** Stop `spread_block_card` from falling through when `preferred` names a blockless card present in `document`; hold `_MainContextLanding` until `"plan-bead"`/`"questions"` settle; preserve `ResponsivePlanSection` ranges on session containers; and surface unsettled custom gates cleanly.
- **Recommended defaults for open questions:**
  - **Q1 (`j`/`k` landing on unsettled stopped rows):** **Non-sticky `Context` override on `j`/`k`** for unsettled stopped review/question/gate rows (keeping `,J` sticky and preserving sticky `"reply"` on running/done rows).
  - **Q2 (Default folding of `AGENT PROMPT` & secondary lanes):** **Keep expanded (`AGENT_SESSION_FOLD_SCALE` unchanged)** so `,/` finds prompt text and `PLAN` renders above `AGENT PROMPT`.
  - **Q3 (Top-of-`Context` pending gate callout):** **Unsettled custom/sudo/launch gates only** (`QUESTIONS` and `SASE CONTEXT → PLAN` already cover question and plan gates).
  - **Q4 (`sase-core` Batch 2 store indexing):** **Defer to a separate follow-up task** after Phase 1 isolates Fast-Lane.
