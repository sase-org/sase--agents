# Chat History - ace-run (research.9b.plan--plan)

- **TIMESTAMP:** 2026-12-14 19:16:18 EST
- **MODEL:** claude/opus
- **AGENT:** research.9b.plan--plan
- **PROMPT:** `~/.sase/multi_prompts/202612/gh_sase_org__sase-multiprompt-261214_183216.md`

**Plan:** /home/bryan/.sase/plans/202612/tool_runs_expanded_header_parity.md


## Proposed Plan Preview

*Plan submitted for review.*

**Plan file:** `/home/bryan/.sase/plans/202612/tool_runs_expanded_header_parity.md`

> <!-- sase:links:start -->
> ## Links
> | Relation | Artifact | Why |
> | --- | --- | --- |
> | derives-from | research:202612/tool_runs_expanded_header_parity/tool_runs_expanded_header_parity__final.md | Lead research report for ^fix-sase-tool-typ-runtime. This plan adopts its recommendation to render the expanded `Tool runs:` field with the collapsed chip's formatter, plus its sibling-bug fixes, test requirements, and open questions. |
> <!-- sase:links:end -->
> # Typical runtime in the expanded `Tool runs:` header field (chip parity)
> ## Problem
> The Bob task `^fix-sase-tool-typ-runtime` says the typical runtime "only seems to show
> when the deck header is collapsed". The bug is not in the `sase tool` CLI:

*See full plan file for details.*

## Prompt

%id(plan, clan=research.9b) %m:@xlarge
%wait:research.9b.final %q(1.5x)
#gh:gh_sase-org__sase 
You are the planning agent for a research swarm. The request below was the swarm's
research brief; the lead researcher, `research.9b.final`, has already answered it.
Plan the implementation its report recommends.

Original request (context; already researched):

I want to work the ^fix-sase-tool-typ-runtime task in the ~/bob/sase.md file.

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

Read the research report (verdict: BUILD, unify the expanded `Tool runs:` field onto the collapsed chip's formatter). Next I'll check its claims against the code and write the plan.

Report claims check out against the code so far. Now checking the visual goldens, docs, and the in-flight `sase-1ih` epic for collisions.

Claims verified (one small deviation: `view_vocabulary.py` likely needs no change if entries reuse `header_chip_text()` verbatim). Writing the plan now.

Now I'll reference the remaining decisions in the body and record the two report questions that didn't fit the 5-decision limit.

The plan passes validation with 0 warnings. Proposing it.

I've written and proposed a plan for `^fix-sase-tool-typ-runtime`; it's staged for your review and nothing runs until you approve it. It's a single-agent plan of medium size. It follows the research report's recommendation: the expanded `Tool runs:` field becomes the same text as the collapsed chip plus the run's short id. I only read code and ran the existing tests; nothing has been implemented yet.

**The bug, confirmed in the code:** it isn't in the `sase tool` CLI, which already has a TYPICAL column. It's in the Agents-tab header. Pressing `d` switches from the collapsed chip to the expanded `Tool runs:` field, and that field has its own separate formatter that drops `typ`. It still turns the line amber past the typical runtime, with nothing on the line saying why.

**Why not just append `typ`:** the expanded formatter has three other differences from the chip, and fixing only `typ` would leave a second formatter to drift again:
- **Waiting runs:** they show as red `⚠ silent`, which contradicts the docs.
- **Disappearing runs:** a run visible collapsed can vanish when expanded, because the expanded field ignores one of the two live-run sources.
- **Settled runs:** they lose their duration and finish time.

**What the plan does:**
- **Same text in both states:** every expanded entry becomes the chip's text for that run plus ` · {short id}{handoff note}`. A test covering every run state enforces this, so the two can't drift apart again. The reported case would read:
  `Tool runs: ⚒ check · test (scoped) 21/21 · 10m56s / typ 21m00s · 6cbe7e43 → proc cwp3j0h4pty4`
- **Sibling bugs:** the three differences above are fixed, and a silent run now shows its stage.
- **Multiple tools:** a node that ran several tools shows one per line, indented under `Tool runs: `.
- **Screenshots:** the 10 existing collapsed-header screenshot goldens must stay pixel-identical. One new golden covers the expanded header, which has had no screenshot coverage at all until now.
- **Docs:** one sentence in `docs/reference/tui/agents-deck-panels.md` is updated.
- **Python-only:** no changes to `sase-core`.

**Where I departed from the report, after checking the code:**
- **Keep the `⚒` glyph:** the report's invariant says to strip it, but its own example output keeps it. The plan keeps the chip text exactly as is.
- **Probably no `view_vocabulary.py` change:** the existing chip formatter can be reused as it is.

**Decisions in the plan for you to confirm:**

| Decision | Default |
|---|---|
| `typ` on finished runs | Leave it out (the Runs card already shows it) |
| Remove the repeated age in `⚒ check · 2m · 2m13s` | Defer; file a small follow-up task |
| Admin Center Runs-detail live bug | Leave to the existing task `sase-1yp` |
| `typ` on waiting, silent, starting or stopping runs | No |
| Refresh the header on structural changes | Out of scope; times stay as of the last redraw |

A plan allows at most five decisions, so two of the report's open questions are written into the body at its defaults: no sample count (`n=`) in the header, and narrow-pane clipping is out of scope.

**Watch for collisions with epic `sase-1ih`:** it still has three phases in progress that touch this area. Its bead records an October full-CI failure in the header screenshot test file that the new golden goes into, though nothing has touched these files since the October 31 fix. The plan has the implementer run that test on the unchanged tree first, and report a failure rather than fix it.

No memory changes were proposed, and there was nothing to commit this turn.
