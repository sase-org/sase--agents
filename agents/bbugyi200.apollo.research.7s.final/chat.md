# Chat History - ace-run (research.7s.final)

- **TIMESTAMP:** 2026-12-05 07:55:21 EST
- **MODEL:** claude/claude-fable-5
- **AGENT:** research.7s.final

## Prompt

%id(final, clan=research.7s)
%m:claude-fable-5
%wait:research.7s.cdx %wait:research.7s.cld %wait:research.7s.grk %wait:research.7s.mus %q(1.5x, w=0.25)
#gh:gh_sase-org__sase 
You are the lead researcher: 4 independent researchers (the 5h Gemini agent failed due to hitting a usage limit) have reported on the request
below, and you will add your own research and merge every perspective into one
consolidated report.

SASE derives your plan's links from the artifacts you read this turn; use
`sase artifact read` for context you actually used.

Research request:

I want to add `research.<id>.plan` agent and `plan=true` to `#research_swarm`. See the
^plans-in-research-swarms task in the ~/bob/sase.md file for context.

Can you do some research with the goal of helping me decide the best way to implement
this? Also, critique this plan in general. Is this a good idea? Would you take a
different approach? Make any adjustments to the requirements that you think are
justified but clearly call these out. End your analysis with a recommended solution.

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
   in cdx, cld, grk, mus, gem, belonging to this
   dispatch's `research.7s.cdx`, `research.7s.cld`, `research.7s.grk`, `research.7s.mus`, `research.7s.gem` dependencies, matching by `wait_name` and the canonical research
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
   agent `research.7s.linker` publishes it from your report.

5. After the write succeeds, register the consolidated report as a durable snapshot so
   the linker agent, `research.7s.linker`, can find it:

   `sase artifact create -p "<absolute-report-path>" -l "research:<repo-relative-report-path>"`

   Use the consolidated report's actual absolute path and its path relative to the
   research repo root, for example `research:202609/<name>/<name>__final.md`. Register
   only the consolidated report, and do not pass `--move`. If registration fails,
   report that failure; do not report the task as fully complete.

Final layout:

```text
<month-dir>/<name>/
├── <name>__cdx.md
├── <name>__cld.md
├── <name>__grk.md
├── <name>__mus.md
├── <name>__gem.md
└── <name>__final.md
```

## Response

I'll start by loading the memory-read skill, opening the research repo, and reading the task context from the Bob vault.

Now let me read the task context, the decisions roster plus macros memory, and the four researcher reports.

Let me read the full cdx report and fetch the other three reports.

Now let me read the swarm macro itself — the core evidence for this feature.

Now I'll draft the wait-graph figure and render-check it per the skill recipe.

The figure renders at 636.59×674 px with a 100% fit (mermaid-cli 12.0.0, no-sandbox fallback). Let me view the PNG to review it visually.

The figure reads cleanly from the image alone — the proposed dashed `.plan` branch is visibly independent of the publication path. Now I'll write the consolidated report.

Now let me register the consolidated report as a durable snapshot.

Registration succeeded. The report states the stale-lineage bug is filed as a task bead, so let me do that now through the required skill.

An existing bead `sase-15r` matches exactly. Let me read it to decide between corroboration and a new bead.

One repository obligation (the research sidecar). Let me submit the declaration.

Done. The consolidated report is written, registered, and declared for commit.

**What I produced:** `202612/research_swarm_plan_companion/research_swarm_plan_companion__final.md` in the research sidecar, merging the four researcher reports (moved alongside it as `__cdx`, `__cld`, `__grk`, `__mus`) with my own source verification. The Gemini researcher (`gem`) failed on a provider usage limit and never reported, so the directory holds five files instead of six. The report is registered as `research:202612/research_swarm_plan_companion/research_swarm_plan_companion__final.md` (ref `file:explicit:9236c05eb682f416a8c7be42`) for the linker.

**The recommendation:** build `plan=true` + `research.<id>.plan` as an opt-in companion, entirely in the `sase-research-artifacts` plugin. The planner waits only on `.final`, reads the lead's registered report (no `#fork`), and ends with `#plan` into the normal plan-gate lifecycle. All four researchers independently converged on that shape; cld's prompt-history analysis shows it automates a near-mechanical follow-up the user types after ~36% of swarms.

**Disagreements I resolved** (each verified against the code myself):

- **Companion macro** — extract `#research/plan` now (cld/grk over cdx/mus): the ~15% of genuinely custom follow-ups depend on research outcomes unknowable at launch, so only a standalone macro serves them.
- **`plan_model` default** — literal `@xlarge`, not mus's `lead_model` coupling: the motivating clip itself overrides `lead_model` while still planning at `@xlarge`.
- **Queue weight** — cld is right and the other three missed it: I verified gate members and re-execs inherit `queue_weight`, so the swarm's `w=0.25` would under-weight the planner's coder session. The planner gets its own `_plan_queue` at default weight.
- **No `plan_prompt` in v1** (against grk), no `plan_auto`, no pre-baked "I agree with all requirements" — the plan gate is the endorsement, with open questions mapped to plan `decisions:` and memory changes behind a default-no memory decision.

**Two traps confirmed in the macro source:** the lead's registration step exists only inside `if run_linker` (must widen to `run_linker or plan` — but only the registration, since the same block carries the "do not create `<name>.md`" prohibition), and the wording of that step needs to stop naming only the linker as its consumer.

**Side finding:** the stale `__a`/`__b` lineage derivation bug the researchers rediscovered is already tracked as bead `sase-15r` (READY), freshly corroborated today by cld, so I filed nothing new.
