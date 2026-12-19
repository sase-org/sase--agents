# Chat History - ace-run (research.7b.plan--plan)

- **TIMESTAMP:** 2026-12-19 14:59:11 EST
- **MODEL:** agy/gemini-4-neon-xhigh
- **AGENT:** research.7b.plan--plan
- **PROMPT:** `~/.sase/multi_prompts/202612/gh_sase_org__sase-multiprompt-261219_140020.md`

**Plan:** /home/bryan/.sase/plans/202612/main_deck_fast_plans_and_decisions.md


## Proposed Plan Preview

*Plan submitted for review.*

**Plan file:** `/home/bryan/.sase/plans/202612/main_deck_fast_plans_and_decisions.md`

> <!-- sase:links:start -->
> ## Links
> | Relation | Artifact | Why |
> | --- | --- | --- |
> | derives-from | [research:202612/main_deck_fast_plans_and_decisions/main_deck_fast_plans_and_decisions__final.md][1] | Research report diagnosing ^fix-main-deck root causes and recommending the pure-Python fast-enrichment, session-presentation, and viewport-landing solution |
> [1]: https://github.com/sase-org/sase--research/blob/HEAD/202612/main_deck_fast_plans_and_decisions/main_deck_fast_plans_and_decisions__final.md
> <!-- sase:links:end -->
> # Fast, Stable Plans and Decisions on the ACE Main Deck (`^fix-main-deck`)
> ## Context & Governing Decisions
> - **Origin:** `~/bob/sase.md#^fix-main-deck` — _"Fix main deck so plans and decisions

*See full plan file for details.*

## Prompt

%id(plan, clan=research.7b) %m:@xlarge
%wait:research.7b.final %q(1.5x)
#gh:gh_sase-org__sase 
You are the planning agent for a research swarm. The request below was the swarm's
research brief; the lead researcher, `research.7b.final`, has already answered it.
Plan the implementation its report recommends.

Original request (context; already researched):

I want to work the ^fix-main-deck task in the ~/bob/sase.md file.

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

Staged an **epic plan** (`sase_plan_main_deck_fast_plans_and_decisions.md`, staged ref `d515219e-88e6-4ef6-b188-6d2721fada54`) deriving from `research:202612/main_deck_fast_plans_and_decisions/main_deck_fast_plans_and_decisions__final.md` (read via `file:explicit:ee1692b6aae23ee1bf37bbcb`) and governed by `decisions:rust-core-required`, `decisions:check-full-is-explicit`, and `decisions:handoffs-end-through-host-completion`.

### Plan Structure (3 Phases)

1. **`fast-enrichment`** (`medium`, no dependencies) — Keep `immediate_detail_header_summary` through the 150 ms render, unify session-container plan-target selection with a bounded zero-I/O peek cache, carry `PlanDecisionSheetSnapshot` in `AgentPlanEnrichment` and `DetailHeaderSummary`, split `_AgentDetailHeaderEnrichmentService` into independent Fast-Lane and Slow-Lane executors with semantic deduplication (`agent_identity` + subset `lanes`), per-lane TTL timestamps, warning logging on worker errors, and direct Fast-Lane repaints.
2. **`session-presentation`** (`small`, depends on `fast-enrichment`) — Preserve `ResponsivePlanSection`, `ResponsiveBeadSection`, and `ResponsiveBeadTouchesSection` in `responsive_ranges` on expanded session containers while keeping fold anchors intact, fix missing trailing decision newlines in logical text, render a compact zero-I/O `PENDING GATE` callout in `Context`, and apply the chosen secondary-context fold policy.
3. **`viewport-landing`** (`medium`, depends on `fast-enrichment`, `session-presentation`) — Fix `spread_block_card` fallthrough while preserving explicit block stepping and scroll cursor sync, keep `_MainContextLanding` armed until `plan-bead` and `questions` settle (releasing on explicit user actions), implement non-sticky `Context` landing on `j`/`k` for unsettled stopped rows across both initial delivery and post-layout mode redecisions, update [agents-main-deck.md](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_15/docs/reference/tui/agents-main-deck.md), add headless `_DetailApp` settlement and perf guardrail tests, and verify visual snapshots.

### Embedded Plan Decisions (4)

- **`jk_context_landing`** (default: `non_sticky`) — Non-sticky `Context` landing on `j`/`k` for unsettled stopped rows while keeping `,J` sticky and leaving running/done rows on sticky `preferred_card` (vs `sticky_only`).
- **`pending_gate_callout`** (default: `custom_only`) — Show top-of-`Context` `PENDING GATE` callout only for unsettled non-question, non-plan gates (vs `all_unsettled`).
- **`collapse_secondary_context`** (default: `keep_expanded`) — Keep `AGENT_SESSION_FOLD_SCALE` (`EXPANDED`) and `AGENT PROMPT` visible for `,/` deck search (vs `collapse_defaults`).
- **`batch2_sase_core_followup`** (default: `record_followup`) — Keep this epic pure-Python in `sase` and record a Phase 1 `PROPOSED FOLLOW-UP:` note for `sase-core` Batch 2 audit-log indexing (vs `defer_until_measured`).

### Code-Verified Refinements Included in the Plan

- Placed `PlanDecisionSheetSnapshot` on `AgentPlanEnrichment` and `DetailHeaderSummary` rather than modifying shared CLI `PlanDisplay` (`_agent_associated_plan_types.py`), retaining `_ASSOCIATED_PLAN_SHEET_CACHE` fallback and clearing the new peek cache in [tests/_conftest_runtime.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_15/tests/_conftest_runtime.py).
- Guarded `publish_opened_workspaces_cache` in [_agent_display_render_main.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_15/src/sase/ace/tui/widgets/prompt_panel/_agent_display_render_main.py#L155-L157) on `"workspaces" in summary.ready_lanes` so an immediate summary never overwrites cached workspaces with `()`.
- Wired the transient `j`/`k` preferred-card override into [panel_transitions.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_15/src/sase/ace/tui/widgets/decks/panel_transitions.py#L36-L52) (`_preferred_card_from_area`) in addition to `_deliver_main_document` and `show_deck` so post-layout `_refresh_document_mode_for_shown` transitions do not flip back to sticky `Reply`.
- Scoped `spread_block_card`'s no-fallthrough default (`fallback_to_any=False`) to initial landing/follow while explicitly passing `fallback_to_any=True` in `cycle_document_spread_block`, `select_document_spread_block`, and `sync_document_spread_block_cursor`.
- Extended the [_agent_context.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_15/src/sase/ace/tui/widgets/prompt_panel/_agent_context.py#L254-L289) fix to all three responsive lanes (`PLAN`, `BEAD`, `ARTIFACTS` beads) using `include_header=False` to preserve fold-anchor metadata, plus ensured trailing decision newlines in [_plan_display_rendering.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_15/src/sase/sdd/_plan_display_rendering.py#L248-L270).
