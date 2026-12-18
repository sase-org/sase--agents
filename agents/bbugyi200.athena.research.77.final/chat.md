# Chat History - ace-run (research.77.final)

- **TIMESTAMP:** 2026-12-18 08:29:04 EST
- **MODEL:** agy/gemini-4-carbon-high
- **AGENT:** research.77.final
- **PROMPT:** `~/.sase/multi_prompts/202612/gh_sase_org__sase-multiprompt-261218_075711.md`

## Prompt

%clan(research.77, tribe=research, summary=[[[bold]RESEARCH PROMPT:[/bold] I want to work the ^allow-l-and-xl-tales task in the ~/bob/sase.md file.

Can you do some research with the goal of helping me decide the best way to implement
this? Also, critique this plan in general. Is this a good idea? Would you take a
different approach? Make any adjustments to the requirements that you think are
justified but clearly call these out. End your analysis with a recommended solution.]]) %id:research.77.final %m:@xxl
%wait:research.77.cdx %wait:research.77.grk %wait:research.77.gem %q(1.5x, w=0.25)
#gh:gh_sase-org__sase 
You are the lead researcher: 3 independent researchers have reported on the request
below, and you will add your own research and merge every perspective into one
consolidated report.

SASE derives your plan's links from the artifacts you read this turn; use
`sase artifact read` for context you actually used.

Research request:

I want to work the ^allow-l-and-xl-tales task in the ~/bob/sase.md file.

Can you do some research with the goal of helping me decide the best way to implement
this? Also, critique this plan in general. Is this a good idea? Would you take a
different approach? Make any adjustments to the requirements that you think are
justified but clearly call these out. End your analysis with a recommended solution.

A planning agent, `research.77.plan`, will turn your report into an implementation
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
   dispatch's `research.77.cdx`, `research.77.grk`, `research.77.gem` dependencies, matching by `wait_name` and the canonical research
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
   agent `research.77.linker` publishes it from your report.

5. After the write succeeds, register the consolidated report as a durable snapshot so
   the linker agent `research.77.linker` and planning
   agent `research.77.plan` can find it:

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

Consolidated the three independent reports (`cdx`, `grk`, `gem`) and lead codebase/archive verification into `202612/tale_coder_model_routing_and_sizes/` and registered the durable snapshot (`file:explicit:6d50257f8fd0ef4d042bb283`, label `research:202612/tale_coder_model_routing_and_sizes/tale_coder_model_routing_and_sizes__final.md`).

### Verdict & Key Takeaways for `research.77.plan`

- **Verdict: BUILD (Option A recommended default — pure `sase`).**
  1. **Honor, validate, and display top-level `model:` on tales:** `sase-core` ([validate.rs](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_25/sase/repos/linked/sase-core/crates/sase_core/src/plan/validate.rs#L278-L287)) already defines and validates top-level `model` on tales, while [tale_followup_routing.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_25/src/sase/tale_followup_routing.py#L14-L31) hardcodes `phase_model_directive_value(None, size=plan.size)` and silently drops `plan.model` across every approval surface.
  2. **Keep tale `size` restricted to `xsmall | small | medium` (scope adjustment):** Routing user-requested flagship or pool coders through `model:` (`claude/opus@xhigh`, `"@large"`, `"@xlarge"`, `"@xxl"` / `"@xxlarge"`) preserves one universal meaning of `large | xlarge` (`#plan`, unstamped for commits) across tasks, epic phases, and tales; deterministically reaches Opus (whereas `@xlarge` rotates ~50% to Gemini 4 Neon) and ultra-tier aliases; avoids unrequested `%auto` size inflation (optional `model:` was set on only 0.25% of 6,027 post-cutover units vs 73.7% of tales picking the `medium` ceiling on required `size:`); and ships with zero `sase-core` release or revision-pin churn. A full Option B `sase-core` + `sase` delta is included in Section 5.2 of the report if literal `size: large | xlarge` on tales is still desired.
  3. **Six edge cases folded into the blueprint:** (a) strip epic top-level land `model` during cross-tier epic→tale conversion ([_plan_approval_protocol.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_25/src/sase/_plan_approval_protocol.py#L136-L166), [plan_archive.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_25/src/sase/sdd/plan_archive.py#L118-L123), [plan_archive_doctor.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_25/src/sase/bead/plan_archive_doctor.py#L473-L478)); (b) quote space-containing `%model(...)` selectors across follow-up emitters; (c) peel `@effort` in [approve_options_modal.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_25/src/sase/ace/tui/modals/approve_options_modal.py#L25-L74) and [model_alias_config.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_25/src/sase/llm_provider/model_alias_config.py#L256-L261); (d) validate `model:` via selector parsing + whitespace check + `classify_model_value` at authoring and approval preflight (when `plan.model` wins, never in `archived` mode); (e) surface `model:` in `PlanDisplay`, `sase plan show`, `PlanApprovalModal`, and live-gate dry runs; and (f) regenerate `sase/memory/sase_sizes.md` from [memory-sase-sizes.template.md](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_25/src/sase/main/init_memory/templates/memory-sase-sizes.template.md) under a frontmatter `memory: ["sase_sizes.md"]` decision.

### Organized Research Files

- Consolidated report: [tale_coder_model_routing_and_sizes__final.md](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_25/sase/repos/research/202612/tale_coder_model_routing_and_sizes/tale_coder_model_routing_and_sizes__final.md)
- Predecessor reports:
  - [tale_coder_model_routing_and_sizes__cdx.md](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_25/sase/repos/research/202612/tale_coder_model_routing_and_sizes/tale_coder_model_routing_and_sizes__cdx.md)
  - [tale_coder_model_routing_and_sizes__grk.md](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_25/sase/repos/research/202612/tale_coder_model_routing_and_sizes/tale_coder_model_routing_and_sizes__grk.md)
  - [tale_coder_model_routing_and_sizes__gem.md](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_25/sase/repos/research/202612/tale_coder_model_routing_and_sizes/tale_coder_model_routing_and_sizes__gem.md)
