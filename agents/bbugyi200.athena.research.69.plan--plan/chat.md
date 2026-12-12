# Chat History - ace-run (research.69.plan--plan)

- **TIMESTAMP:** 2026-12-08 14:35:50 EST
- **MODEL:** claude/opus
- **AGENT:** research.69.plan--plan
- **PROMPT:** `~/.sase/multi_prompts/202612/gh_sase_org__sase-multiprompt-261208_134921.md`

**Plan:** /home/bryan/.sase/plans/202612/plan_coder_weight_boundary.md


## Proposed Plan Preview

*Plan submitted for review.*

**Plan file:** `/home/bryan/.sase/plans/202612/plan_coder_weight_boundary.md`

> # Plan: plan-to-code weight boundary, then a quarter-weight research-swarm planner
> ## Context
> `^improve-research` in `~/bob/sase.md` asks for two `#research_swarm` changes:
> 1. Give the `.plan` agent weight `0.25` like the rest of the swarm, and make sure the
>    coder does not inherit the planner's weight. The task says this may already be true.
> 2. Stop making the `.linker` wait for `.final` when an image agent runs.
> This plan implements the recommendation in the lead research report,
> `research:202612/research_swarm_planner_weight_and_linker_wait/research_swarm_planner_weight_and_linker_wait__final.md`.
> That label does not resolve from this project, so this plan was read from the report's
> audited `file:` snapshot and names the label here instead of in a `links:` entry. The

*See full plan file for details.*

## Prompt

%id(plan, clan=research.69) %m:@xlarge
%wait:research.69.final %q(1.5x)
#gh:gh_sase-org__sase 
You are the planning agent for a research swarm. The request below was the swarm's
research brief; the lead researcher, `research.69.final`, has already answered it.
Plan the implementation its report recommends.

Original request (context; already researched):

I want to complete the work associated with the ^improve-research task in the
~/bob/sase.md file.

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

I've read the research report and the size guidance. Next I'm checking the report's main claims against the sase, sase-core, and plugin code before writing the plan.

Still verifying: the Python copy sites match the report. Now checking the admission-record and candidate code, then sase-core.

Now opening sase-core and the research plugin to check the Rust lineage walk and the plugin line numbers.

The Rust lineage walk matches the report, with one extra detail: core's claim-lineage resolution also needs a boundary. Next, checking whether the in-process successor path re-enters admission.

Confirmed: the staged path also runs the coder in-process with no re-admission. Now checking the plugin's macro lines and version floor.

Verified the release lane: a sase release is blocked until a sase-core release contains its pinned revision. Next, checking which launch paths get the `code` session role.

Plan shape is settled. Checking whether any memory note or the plugin's AGENTS.md would become false after the change.

No sase memory note claims the coder inherits weight. The plugin's AGENTS.md does state the `sase>=0.18.0` floor, which would go stale. Loading the memory-write skill to handle that decision.

The plugin's AGENTS.md is hand-written, so the floor-line fix goes in as a plan decision that defaults to off. Next, finding an existing epic plan to copy the format from.

I've verified the main claims; the plan's shape is settled. Writing the epic plan file now.

Validation limits a plan to 5 decisions with short labels. I'll keep the five that matter for review and settle the other three in the plan body.

The plan validates. Proposing it now.

Staged. Finishing the turn through `/sase_final`.

I've proposed an epic plan; it is waiting for your review, and nothing starts until you approve it. The research report recommended building item 1, the planner weight, but not item 2, dropping the linker's wait. I checked its claims against the sase, sase-core and plugin code, and they hold.

**Item 1, the planner's weight.** The task's guess that the coder might already be independent is wrong. Today the coder takes the planner's weight in three places in sase, and sase-core's lineage logic would put it back even if sase stopped. So the host fix has to land before the plugin moves `.plan` to `w=0.25`. The epic has four phases, in order:

| Phase | Repo | What it does |
| --- | --- | --- |
| `core-code-boundary` | sase-core | Approved-plan coders stop inheriting weight and get their own capacity claim. No wire schema change. |
| `host-code-boundary` | sase | Moves the core pin, stops copying the planner's weight and claim key into the coder on every approval route, updates docs and tests. |
| `inprocess-coder-admission` | sase | Coders that run in the same process (the `%auto` path, staged or not) wait for a free slot before starting, so they can't overcommit. |
| `plugin-plan-weight` | sase-research-artifacts | `.plan` uses the shared `w=0.25` queue, the `sase>=` floor goes up in the same commit, and the linker's wait gets an explanatory comment. |

The plan corrects the report in two places:
- **The fix needs more in sase-core.** Simply not copying the planner's claim key isn't enough. Core would still link the coder back to the planner's claim while that claim is live. So the core phase also gives a coder its own claim.
- **The plugin can't publish right away.** The new floor has to name a sase release that's already on PyPI. Until that sase release ships, the existing floor check will block the plugin's release PRs. That's by design, and plugin master isn't affected.

**Item 2, the linker's wait.** Kept, as the report recommended. The wait is how the linker receives the lead's report, so dropping it would break publishing on every image run and wouldn't speed anything up. The "2 waiting" display you noticed will be proposed as a follow-up: a TUI change that hides waits already implied by another wait.

**Decisions for you to answer in review (defaults in brackets):**
- What to do about the linker wait [keep it and document it; the other choice also proposes removing it in a later epic].
- What a coder that sets no weight of its own runs at [reset to 1.0; a planner heavier than 1.0 no longer passes its weight on].
- How the in-process coder gets capacity [wait for a slot; alternatives are launching it separately or accepting brief over-use].
- Whether to add a config key for the coder's weight now [no; your `^plan-coder-weights` task covers that].
- Whether to update the plugin's AGENTS.md floor sentence [off, because you didn't ask for instruction-file edits; the floor bump will make it outdated].

Three of the report's other open questions are settled in the plan body, because a plan can only carry five decisions:
- The plan gate keeps its inherited weight.
- Feedback replans and planning-phase questions keep the planner's weight.
- No live research swarm runs during the epic; checking one by hand is listed as a follow-up.

I couldn't attach the research report as a link: the report's label didn't resolve from this project, and the propose step rejected the file snapshot as a link. The plan names the report's label in its text instead.
