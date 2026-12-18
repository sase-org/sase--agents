# Chat History - ace-run (research.78.plan--plan)

- **TIMESTAMP:** 2026-12-18 09:59:52 EST
- **MODEL:** agy/gemini-4-neon-xhigh
- **AGENT:** research.78.plan--plan
- **PROMPT:** `~/.sase/multi_prompts/202612/gh_sase_org__sase-multiprompt-261218_085256.md`

**Plan:** /home/bryan/.sase/plans/202612/legend_plan_tier.md


## Proposed Plan Preview

*Plan submitted for review.*

**Plan file:** `/home/bryan/.sase/plans/202612/legend_plan_tier.md`

> <!-- sase:links:start -->
> ## Links
> | Relation | Artifact | Why |
> | --- | --- | --- |
> | derives-from | [research:202612/legend_plan_tier/legend_plan_tier__final.md][1] | Consolidated critique, architecture, and UX design report recommending tier: legend |
> [1]: https://github.com/sase-org/sase--research/blob/HEAD/202612/legend_plan_tier/legend_plan_tier__final.md
> <!-- sase:links:end -->
> # Legend Plan Tier (`tier: legend`)
> ## Context & Baseline
> This plan implements the design recommended by

*See full plan file for details.*

## Prompt

%id(plan, clan=research.78) %m:@xlarge
%wait:research.78.final %q(1.5x)
#gh:gh_sase-org__sase 
You are the planning agent for a research swarm. The request below was the swarm's
research brief; the lead researcher, `research.78.final`, has already answered it.
Plan the implementation its report recommends.

Original request (context; already researched):

I want to work the ^legend-tier task in the ~/bob/sase.md file. I want you to lead the design on this one. Make sure you design this feature so it is intuitive, reliable, and (last but not least) beautiful!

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

Staged an 8-phase **epic** implementation plan (`sase_plan_legend_plan_tier.md`, archived and staged as `947dcab4-04c4-456e-ae80-5cc151b886c4`) derived from `research:202612/legend_plan_tier/legend_plan_tier__final.md` (read via snapshot `file:explicit:c9f285808eebdfe78c96a767`, with a `derives-from` lineage link published to `research:202612/legend_plan_tier/legend_plan_tier__final.md`).

### Plan Summary
- **Architecture:** Adds `tier: legend` as a third plan-file tier (`tale | epic | legend`) layered over existing `IssueType.PLAN` + `BeadTier.EPIC` storage and `EpicApproval` / `epic_plan` gate transport (`payload.authored_tier = "legend"`, `action_data.plan_tier = "legend"`), with human-only autonomy (`legend_plan` in `PRIVILEGED_KINDS`), an `@xlarge` capability floor (`escalation.floors.legend_plan`), required `>= 2` `xlarge` phases + `phases[].description` + pre-existing non-plan `research:`, a phase-nesting ban, the `sase-core` `IssueTypeWire::Phase` `Done`-only delegated auto-close guard, and the `#FF8700` / `✵` / `📜 [legend]` UX language.
- **Phase DAG (4 waves):**
  1. **Wave 1 (`sase-core`, parallel):** `core-plan-schema` (`medium`) and `core-policy-runtime` (`medium`).
  2. **Wave 2 (`sase` foundation):** `host-tier-foundation` (`medium`) — ratchets `sase-core-revision.txt`, wires shared tier/presentation/validation/archive/config/status primitives, and syncs `src/sase/footprint/catalog.jsonl`.
  3. **Wave 3 (`sase`, 4 parallel disjoint slices):** `proposal-gates-autonomy` (`medium`), `beads-archive-links` (`medium`), `tui-review-and-panes` (`medium`), and `cli-stats-skills-docs` (`small`).
  4. **Wave 4 (integration & goldens):** `e2e-integration-snapshots` (`small`) — `sase-1yx`-shaped end-to-end tests and host-independent TUI visual snapshot checks.
- **Embedded Plan Decisions (5 total, including 1 opt-in memory decision):**
  1. `research_locators` (default: `refs_and_paths`) — accept non-plan artifact refs + safe repo-relative paths, reject URLs.
  2. `research_enforcement` (default: `strict`) — error on same-turn created/dirty research and require an audited read in agent turns.
  3. `non_xl_child_epic` (default: `park_review`) — allow child `epic` proposals from non-`xlarge` legend phases outside the promised XL epic count, parked for human review.
  4. `modal_research_preview` (default: `true`) — include `R` quick-preview via `PreviewPanelModal` inside `PlanApprovalModal`.
  5. `update_plan_memory` (memory toggle for `sase_sizes.md` and `sase_beads.md`, default: `false`) — opt-in per the memory carve-out so reviewers can enable it in one toggle.
- **Independent Follow-Ups (outside this epic):** Optional plugin updates in `sase-research-artifacts` (`xprompts/research_plan.md` rule 7) and `sase-telegram` (`📜 Legend Review` wording), plus post-land `sase skill init --force` from canonical `master`.

`sase final context -f json` confirmed `submission_required: false` and no repository obligations; the staged `EpicApproval` review handoff is ready for host adoption.
