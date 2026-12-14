# Chat History - ace-run (research.6l.plan--plan)

- **TIMESTAMP:** 2026-12-13 19:10:36 EST
- **MODEL:** claude/opus
- **AGENT:** research.6l.plan--plan
- **PROMPT:** `~/.sase/multi_prompts/202612/gh_sase_org__sase-multiprompt-261213_182431.md`

**Plan:** /home/bryan/.sase/plans/202612/multi_project_tags.md


## Proposed Plan Preview

*Plan submitted for review.*

**Plan file:** `/home/bryan/.sase/plans/202612/multi_project_tags.md`

> <!-- sase:links:start -->
> ## Links
> | Relation | Artifact | Why |
> | --- | --- | --- |
> | derives-from | [research:202612/multi_project_tag_fanout/multi_project_tag_fanout__final.md][1] | Lead report whose recommended design, requirement changes, and phasing this plan implements. |
> [1]: https://github.com/sase-org/sase--research/blob/main/202612/multi_project_tag_fanout/multi_project_tag_fanout__final.md
> <!-- sase:links:end -->
> # Plan: Run one prompt in several projects with side-by-side tags
> ## The rule
> > **Project tags side by side at the start of a prompt run the whole prompt once in each

*See full plan file for details.*

## Prompt

%id(plan, clan=research.6l) %m:@xlarge
%wait:research.6l.final %q(1.5x)
#gh:gh_sase-org__sase 
You are the planning agent for a research swarm. The request below was the swarm's
research brief; the lead researcher, `research.6l.final`, has already answered it.
Plan the implementation its report recommends.

Original request (context; already researched):

I want to work the ^multiple-project-tags task in the ~/bob/sase.md file. I want you to lead the design on this one. Make sure you design this feature so it is intuitive, reliable, and (last but not least) beautiful!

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

I'll start by loading the planning skill and reading the lead report.

The canonical `research:` label doesn't resolve from this workspace. The contract's fallback for that is the recorded `file:` snapshot, so I'll use it.

The report says build. Before planning I'll read the governing decisions and domain memory, and open `sase-core`, so I can check its load-bearing claims against the code.

Core side is clear. Next is the Python launch pipeline, because where the cluster gets split is the decision everything else in the plan depends on.

Probes confirm the report's key claims, and show one it missed: the approval preview undercounts any multi-segment prompt that contains an alternation. Next I'll check the composer side.

I have what I need: I've verified the report's load-bearing claims and found three places where the code or environment contradicts it. Writing the plan now.

The plan validates with no warnings. Proposing it now.

Staged. I'll finish through the final-declaration skill.

I've proposed an epic plan for `^multiple-project-tags`, and it's waiting for your approval. The lead report said to build this, and I ran today's planners (without launching anything) to check its main claims. No code has changed.

**The rule:** project tags side by side at the start of a prompt run the whole prompt once in each project. `+bob-cli +sase do x` starts two agents, with names like `audit.bob_cli` and `audit.sase`. Ctrl+F still replaces the project, and a new key adds one instead.

There are eight phases. The syntax is switched on in the seventh, after history, recent projects and the pre-launch agent count all handle it. The add key comes last.

**Where the plan differs from the report:**
- **Add key:** the report chose Ctrl+A, but tmux on this machine uses Ctrl+A and Alt+A as prefixes. The plan defaults to Alt+F.
- **Existing Ctrl+F bug:** accepting a project or model after `%m:%{opus | sonnet}` garbles the model directive today. The new model add key writes exactly that form, so this gets fixed first.
- **Prompt replay:** `sase prompt run -P "+bob-cli"` puts its tag in front of an existing one. Today that's an error, but with this feature it would silently start two agents, so it's also fixed first.

The plan also fixes `sase-1xv`: with `%{+bob-cli | +sase} #research_swarm`, every swarm agent after the first runs in home.

**Decisions for you in the review:**
1. **`%m` support:** your task asks for an equivalent, but you removed repeated `%m` in June. By default the add key turns `%m:opus` into `%m:%{opus | sonnet}`, and typing `%m:a %m:b` stays an error. You can choose to allow the typed form too.
2. **Add key:** Alt+F, Ctrl+A or a plain `+`.
3. **Mixed refs:** whether a Patch can sit beside a tag (default no).
4. **Large launches:** whether to always confirm above 8 agents (default no).
5. **Glossary:** whether to update the Project Tag entry, which this work makes inaccurate (default yes).

A bare `%wait` after side-by-side tags will still wait only for the last agent. The plan documents that and lists waiting for all of them as a follow-up.
