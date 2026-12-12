# Chat History - ace-run (research.6f.plan--plan)

- **TIMESTAMP:** 2026-12-11 20:24:05 EST
- **MODEL:** claude/opus
- **AGENT:** research.6f.plan--plan
- **PROMPT:** `~/.sase/multi_prompts/202612/gh_sase_org__sase-multiprompt-261211_194358.md`

**Plan:** /home/bryan/.sase/plans/202612/escalation_floors.md


## Proposed Plan Preview

*Plan submitted for review.*

**Plan file:** `/home/bryan/.sase/plans/202612/escalation_floors.md`

> <!-- sase:links:start -->
> ## Links
> | Relation | Artifact | Why |
> | --- | --- | --- |
> | derives-from | research:202612/escalation_floors/escalation_floors__final.md | Consolidated escalation-floors research; this epic implements its recommended host-enforced design and requirement adjustments. |
> <!-- sase:links:end -->
> # Plan: Escalation floors for questions, plan proposals, and stranded work
> This epic implements the recommended solution of the research report
> `research:202612/escalation_floors/escalation_floors__final.md` (the Bob task
> `~/bob/sase.md#^escalate-stranded-and-qs`). The report's requirement adjustments are the

*See full plan file for details.*

## Prompt

%id(plan, clan=research.6f) %m:@xlarge
%wait:research.6f.final %q(1.5x)
#gh:gh_sase-org__sase 
You are the planning agent for a research swarm. The request below was the swarm's
research brief; the lead researcher, `research.6f.final`, has already answered it.
Plan the implementation its report recommends.

Original request (context; already researched):

I want to work the ^escalate-stranded-and-qs task in the ~/bob/sase.md file.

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

Reading the research report done; now verifying its load-bearing claims in sase and sase-core before writing the epic plan.

Still verifying the report's claims in code (pipe handler, stranded chop, hijack modal) so the plan cites real seams.

Verifying how agent_meta records pinned-model provenance and the helper guard, then I'll write the plan.

Checking the stranded-work wire facts and wait_checks hold path, then reading the relevant memory notes.

Checking a couple of remaining facts (pinned-model metadata, sase-1x3 bead, revision-pin process) before drafting the epic.

Claims verified. Now loading the memory-write guidance so the plan's memory decisions are authored correctly.

Memory scan found no note the epic would falsify, so only the two report-proposed memory changes become off-by-default decisions. Fetching the epic plan schema before drafting.

Writing the epic plan now.

The plan validates cleanly. Proposing it now.

I've proposed the epic plan, and it's staged for your review. The research report recommended building this, so I didn't take the no-plan exit.

**What I planned.** I took the report's recommended design and its nine requirement changes as given. Size floors are enforced in `sase questions` and `sase plan propose` and in stranded-work recovery, not left to agents. Floors are questions `@xlarge`, plan proposals `@large`, and `kept`/`unclosed` strands `@xlarge`. A below-floor agent hands off once to a same-session successor at the floor. When no floor target exists, the question goes to you with the reason stated. Every escalation records its outcome, and the `/sase_escalate` skill and CLI come last as a thin optional layer.

**Phases (10):**
1. `rung-policy-core`: shared capability ranking and floor decision in sase-core. This also fixes bug `sase-1x3`, where hijack "Escalate" downgrades `opus@max` and Fable runs.
2. In parallel after that:
   - `incident-ledger-core`: escalation records and stranded-work eligibility in sase-core.
   - `floor-facts-config`: a new `escalation:` config section and model facts read from agent metadata.
3. `question-escalation`, then `plan-escalation`.
4. In parallel after those:
   - `escalation-chop`: background recovery for stranded work, off by default.
   - `agents-tab-surfaces`: escalation markers in the Agents tab.
   - `stranded-modal-escalate`: a manual Escalate action for stranded beads.
   - `escalate-cli-skill`: the `sase agent escalate` command and the skill.
   - `outcomes-report`: per-trigger outcome counts.

**Where the code changed the report's design:**
- **Ranking takes the highest source, not the first match.** In `models.yml`, `@large` and `@xlarge` list the same codex and grok models. Checking the alias first would "escalate" those runs to the identical model.
- **The "never switch providers" rule has a gap.** The `@small`, `@medium` and `@xsmall` pools include muse (and `@xsmall` includes agy), which have no `@large` or `@xlarge` model. Strictly applied, the rule means those runs never escalate. I made this a decision.
- **Pinned models aren't recorded today.** Agent metadata can't tell a typed concrete `%model:` from a concrete default model, so the plan adds a launch-metadata field for it.
- **A plan proposal can't carry a successor as-is.** Plan handoffs don't hand over the workspace, so conversion swaps in a pipe handoff instead.

**Decisions for your review.** The validator allows five, so I picked the three with the most impact, plus the two memory ones:
- `pinned_exemption`: default yes.
- `cross_provider`: default is same provider first, otherwise the floor alias, which may switch provider.
- `epic_plan_floor`: default `@large`.
- Two memory decisions, both off by default: a `decisions:` record and a glossary term.

The report's other open questions are fixed at its recommendations and listed in the plan body. These are the question floor, the successor finishing the work, no auto-escalation of crashed strands, manual handling of the stranded backlog, no "human-only" question shortcut, and no beta flag.

The report's `research:` label didn't resolve from this project, so I read it through its `file:` reference. The plan still links to the research label, and the proposal went through without error.
