# Chat History - ace-run (research.7b.gem)

- **TIMESTAMP:** 2026-12-19 14:28:31 EST
- **MODEL:** agy/gemini-4-neon-xhigh
- **AGENT:** research.7b.gem
- **PROMPT:** `~/.sase/multi_prompts/202612/gh_sase_org__sase-multiprompt-261219_140020.md`

## Prompt

%id(gem, clan=research.7b)
%m:agy/gemini-4-neon-xhigh %q(1.5x, w=0.25)
#gh:gh_sase-org__sase 
You are researcher gem in a 3-researcher swarm.
The other researchers, `research.7b.cdx`, `research.7b.grk`, are independently investigating the same request and will write their own self-named reports ending in `__cdx.md` and `__grk.md`. Your report will end in `__gem.md`.

Conduct your research independently and form your own conclusions. Do NOT attempt to
locate, open, read, or otherwise consult the other researcher's report from this swarm,
even if it becomes available before you finish. Do not obtain that peer's findings
indirectly through its chat transcript, summaries, or requests to the peer. You may
independently use the same external sources, shared input material, and unrelated prior
research. You may check filenames or file existence to avoid overwriting your own
output, but do not inspect the peer's report contents. If you encounter its filename,
leave the report alone. The lead researcher will read every report and synthesize their
findings after you have all finished.

I want to work the ^fix-main-deck task in the ~/bob/sase.md file.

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

Research for `^fix-main-deck` is complete, written to [fix_main_deck_plans_decisions__gem.md](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_28/sase/repos/research/202612/fix_main_deck_plans_decisions__gem.md), registered as durable snapshot `file:explicit:743457dfee5dc5d5ec4600b2` (`research:202612/fix_main_deck_plans_decisions__gem.md`), and declared via `/sase_final`.

### Key Findings & Critique

- **Forensic root cause of `img/20261219_100242.png`:** Scrollbar geometry (`scroll_y == 0`) and missing macro chips on Row 2 of `SESSION` prove `DetailHeaderSummary` was `None` when the screenshot was taken on `sase-20s.w0`. Even though `plan_path.json` (`verify_beads_after_creation.md`) and `macros.json` were on disk for 11+ minutes, `SASE CONTEXT` disappeared at 150 ms and left only the redundant `AGENT PROMPT`, which falsely triggered `SPREAD` mode and pushed `1 --gate ▲` off the bottom of the viewport.
- **Two distinct failure modes conflated in the one-line prompt:**
  1. **Temporal (5 enrichment pipeline bugs):** On your live data, `plan-bead` + Plan Decisions resolves in **0.4 ms warm / 6–70 ms cold**, yet stalls for **2–4+ s** because:
     - `_update_display_impl` ([_agent_display_render_main.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_28/src/sase/ace/tui/widgets/prompt_panel/_agent_display_render_main.py#L155)) reads `get_cached_detail_header_summary` (`None`) at 150 ms instead of keeping `immediate_detail_header_summary`, dropping `SASE CONTEXT`.
     - `_AgentDetailHeaderEnrichmentService` ([_agent_display_header_worker.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_28/src/sase/ace/tui/widgets/prompt_panel/_agent_display_header_worker.py#L227)) runs a single `max_workers=1` thread, head-of-line blocking 1–17 ms Batch 1 behind uninterruptible **1.8–3.6 s Batch 2** scans across 122+ MB of audit stores.
     - `submit()` ([_agent_display_header_worker.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_28/src/sase/ace/tui/widgets/prompt_panel/_agent_display_header_worker.py#L100-L111)) compares `active.lanes == request.lanes` (self-cancelling after Batch 1 publishes and running Batch 2 twice) and `active.request.agent is request.agent` (livelocking every `refresh: 2s` reload).
     - `on_agent_detail_header_enriched` ([_display_detail_render.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_28/src/sase/ace/tui/actions/agents/_display_detail_render.py#L638)) imposes a second 150 ms debounce floor.
     - `warm_agent_session_plan_previews` ([agent_session_preview_cache.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_28/src/sase/ace/tui/models/agent_session_preview_cache.py#L211-L235)) *already* parses the plan and populates `_ASSOCIATED_PLAN_SHEET_CACHE` off-thread for list rows, then discards the `AgentPlanEnrichment` object instead of letting `Main` paint it at `t = 0 ms`.
  2. **Spatial & formatting:** Even with 0 ms enrichment, persisted `preferred_card = "reply"` hides `Context` the instant `SASE CONTEXT` flips `Main` from `SPREAD` to `PAGED`; pending `--gate` turns are buried below `0 --plan` chat chunks; `AGENT PROMPT` duplicates `RAW PROMPT`; and [_agent_context.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_28/src/sase/ace/tui/widgets/prompt_panel/_agent_context.py#L254-L275) bypasses `ResponsivePlanSection` on session containers, breaking `Goal:` wrapping and `Plan Decisions` indentation/newlines.

### Recommended Solution (Option B in the Report)

1. **Phase 1 — Instant Plan & Decision Pipeline (pure Python, `tui_perf.md`-compliant):**
   - Retain `AgentPlanEnrichment` in a zero-I/O peek cache fed by `warm_agent_session_plan_previews` and the detail worker, and read it in `immediate_detail_header_summary` (**0 ms warm**, zero-I/O stub when cold).
   - Keep `immediate_detail_header_summary` in `_update_display_impl` so `SASE CONTEXT` never disappears at 150 ms.
   - Split `_AgentDetailHeaderEnrichmentService` into **Fast Lane** (Batch 1: `plan-bead`, `questions`, `macros`, `workspaces`, `wait-beads`, `tool-runs`, `page-url`) and **Slow Lane** (Batch 2/3), fix the `<=` / `agent_identity` dedup bugs, and repaint directly on Fast-Lane arrival (no second debounce).
2. **Phase 2 — Main Deck Visibility & Rendering:**
   - Fix the session-container `ResponsivePlanSection` bypass in `_agent_context.py`.
   - Render a compact, zero-I/O **pending `GATE` decision callout** at the top of `Context` alongside `QUESTIONS` / `PLAN` (keeping full gate details in `Reply` and full plan prose in `Files`/`<enter>`).
   - Add a **non-sticky** initial `Context` landing for unsettled stopped rows without clobbering persisted `preferred_card = "reply"`.
   - Collapse redundant `AGENT PROMPT` (when `RAW PROMPT` is detached in `SESSION`) and default secondary telemetry lanes (`MEMORY`, `SKILLS`, `WORKSPACES`, `ARTIFACTS`, `GLOSSARY`) to compact 1-line counts at `FoldLevel.EXPANDED` so `Context` stays compact and `SPREAD` stays stable.
3. **Phase 3 (Optional Follow-Up in `sase-core`, per `decisions:rust-core-required`):** Incrementally index the 14–59 MB Batch 2 audit stores in Rust so secondary context lanes also resolve in < 50 ms.

### Two Quick Decisions Before Implementing

1. Should ordinary `j`/`k` selection onto unsettled stopped rows (`TALE`, `EPIC`, `LEGEND`, `QUESTION`, pending `GATE`) apply a **non-sticky** `Context` landing (returning to `Reply` for running/done rows), or keep that landing strictly on `,J`?
2. Are you happy collapsing `AGENT PROMPT` (when `RAW PROMPT` is already shown in `SESSION`) and secondary telemetry lanes to 1-line counts at default `FoldLevel.EXPANDED`, keeping `QUESTIONS`, pending `GATE`, `PLAN` (+ `Plan Decisions`), and `BEAD` open?
