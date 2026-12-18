# Chat History - ace-run (research.77.plan--plan)

- **TIMESTAMP:** 2026-12-18 08:43:02 EST
- **MODEL:** agy/gemini-4-neon-xhigh
- **AGENT:** research.77.plan--plan
- **PROMPT:** `~/.sase/multi_prompts/202612/gh_sase_org__sase-multiprompt-261218_075711.md`

**Plan:** /home/bryan/.sase/plans/202612/tale_explicit_model_routing.md


## Proposed Plan Preview

*Plan submitted for review.*

**Plan file:** `/home/bryan/.sase/plans/202612/tale_explicit_model_routing.md`

> <!-- sase:links:start -->
> ## Links
> | Relation | Artifact | Why |
> | --- | --- | --- |
> | derives-from | [research:202612/tale_coder_model_routing_and_sizes/tale_coder_model_routing_and_sizes__final.md][1] | Consolidated research report recommending Option A (explicit tale model routing, validation, and visibility) for ^allow-l-and-xl-tales. |
> [1]: https://github.com/sase-org/sase--research/blob/HEAD/202612/tale_coder_model_routing_and_sizes/tale_coder_model_routing_and_sizes__final.md
> <!-- sase:links:end -->
> # Plan: Explicit Tale Coder Model Routing, Validation, and Visibility
> ## Context and Baseline
> This epic implements **Option A** recommended by

*See full plan file for details.*

## Prompt

%id(plan, clan=research.77) %m:@xlarge
%wait:research.77.final %q(1.5x)
#gh:gh_sase-org__sase 
You are the planning agent for a research swarm. The request below was the swarm's
research brief; the lead researcher, `research.77.final`, has already answered it.
Plan the implementation its report recommends.

Original request (context; already researched):

I want to work the ^allow-l-and-xl-tales task in the ~/bob/sase.md file.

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

Staged the epic implementation plan `sase_plan_tale_explicit_model_routing.md` (derived from `research:202612/tale_coder_model_routing_and_sizes/tale_coder_model_routing_and_sizes__final.md`, read via `file:explicit:6d50257f8fd0ef4d042bb283`) for **Option A** (explicit tale `model:` routing, validation, and visibility in `sase` while keeping tale `size` restricted to `xsmall | small | medium`).

### Plan Summary (`tier: epic`, 4 phases)

1. **`routing` (`medium`, `depends_on: []`)** — Wire `plan.model` into [tale_followup_routing.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_27/src/sase/tale_followup_routing.py) (`phase_model_directive_value(plan.model, size=plan.size)`), strip epic top-level land `model` during cross-tier epic-to-tale validation/archiving ([_plan_approval_protocol.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_27/src/sase/_plan_approval_protocol.py), [plan_archive.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_27/src/sase/sdd/plan_archive.py), [plan_archive_doctor.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_27/src/sase/bead/plan_archive_doctor.py)), remove the direct-approval `@medium` fallback swallow ([plan_direct_approval_placement.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_27/src/sase/main/plan_direct_approval_placement.py)), extract shared safe `%model` directive formatting ([_directive_edit_model.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_27/src/sase/macro/_directive_edit_model.py)), and fix `@effort` handling in `format_model_directive_value` ([model_alias_config.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_27/src/sase/llm_provider/model_alias_config.py)).
2. **`validation` (`small`, `depends_on: [routing]`)** — Add host-side `plan.model` / `phases[].model` validation via `classify_model_value` + `model_validity_snapshot()` during `sase plan validate` ([plan_validate_handler.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_27/src/sase/main/plan_validate_handler.py)), `sase plan propose` ([_plan_propose_validation.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_27/src/sase/main/_plan_propose_validation.py)), live-gate preflight ([adapter.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_27/src/sase/notification_gates/adapter.py), [executor.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_27/src/sase/notification_gates/executor.py), [plan_approve_pending.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_27/src/sase/main/plan_approve_pending.py)), and direct approval ([plan_direct_approval_resolve.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_27/src/sase/main/plan_direct_approval_resolve.py)), leaving archived-mode validation ([committed_plan_validation.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_27/src/sase/sdd/committed_plan_validation.py)) untouched.
3. **`surfaces` (`medium`, `depends_on: [routing, validation]`)** — Surface top-level `model` in `PlanDisplay` ([_plan_display_models.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_27/src/sase/sdd/_plan_display_models.py), [_plan_display_loading.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_27/src/sase/sdd/_plan_display_loading.py), [_plan_display_rendering.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_27/src/sase/sdd/_plan_display_rendering.py)), `sase plan show` ([plan_show_render.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_27/src/sase/main/plan_show_render.py), keeping `SHOW_SCHEMA_VERSION = 1` JSON unchanged), `ApproveOptionsModal` ([approve_options_modal.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_27/src/sase/ace/tui/modals/approve_options_modal.py), with `@effort` splitting and `Plan model — ...` labeling), `PlanApprovalModal` ([plan_approval_modal_view.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_27/src/sase/ace/tui/modals/plan_approval_modal_view.py), cached per content), and live-gate `sase plan approve --dry-run` ([plan_approve_render.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_27/src/sase/main/plan_approve_render.py)).
4. **`docs` (`small`, `depends_on: [validation]`, parallel with `surfaces`)** — Update `TALE_PLAN_EXPLANATION` ([plan_explain.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_27/src/sase/main/plan_explain.py)), five reference docs under `docs/reference/`, and the two decision-gated updates below.

### Embedded Plan Decisions (both default `false`)

- `update_sase_plan_skill` (`default: false`): whether to add tale `model:` guidance to [sase_plan.md](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_27/src/sase/macros/skills/sase_plan.md) and [test_init_skills_sources.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_27/tests/main/test_init_skills_sources.py).
- `update_sase_sizes_memory` (`memory: [sase_sizes.md]`, `default: false`): whether to add tale `model:` guidance to [memory-sase-sizes.template.md](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_27/src/sase/main/init_memory/templates/memory-sase-sizes.template.md) and run `sase memory init`.

### Codebase-Verified Deviations from the Report

1. **Inline `|` / `||` selectors rejected by host validation:** Runtime `%model` parsing ([_directive_values.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_27/src/sase/macro/_directive_values.py#L208-L224)) and alias resolution ([model_alias_resolution_resolve.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_27/src/sase/llm_provider/model_alias_resolution_resolve.py#L169-L313)) do not evaluate inline selectors on raw `%model` values; host validation therefore rejects inline `|` / `||` expressions with a hint to use a configured `@alias` or single `[provider/]model[@effort]` token.
2. **Actual validate handler path:** `sase plan validate` lives in [plan_validate_handler.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_27/src/sase/main/plan_validate_handler.py), not `plan_command_handler.py`.
3. **Preflight signature extension:** `GateAdapter.preflight_decision` ([adapter.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_27/src/sase/notification_gates/adapter.py#L78-L95)) takes only `selected_option_ids` today and is extended with optional keyword args (`envelope`, `bundle_path`, `input_data`, `option_inputs`) passed from [executor.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_27/src/sase/notification_gates/executor.py#L232).
4. **Memory decision default:** Under Option A, the existing claim in `sase_sizes.md` stays accurate, so `update_sase_sizes_memory` defaults to `false` with no `corrects:` quote per `/sase_memory_write` and the research-plan memory carve-out.

### Status

- Validated with `sase plan validate --explain` and `sase plan validate` (0 errors, 0 warnings).
- Proposed via `sase plan propose` (`Staged plan proposal`; `links:` lineage entry published).
- Checked `sase final context -f json` (`submission_required: false`, `unscanned_writes: []`, `staged_ref: 68d0d038-e490-4131-8b2b-14af4385c145`).
