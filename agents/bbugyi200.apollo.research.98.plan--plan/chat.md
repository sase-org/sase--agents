# Chat History - ace-run (research.98.plan--plan)

- **TIMESTAMP:** 2026-12-13 19:33:59 EST
- **MODEL:** claude/opus
- **AGENT:** research.98.plan--plan
- **PROMPT:** `~/.sase/multi_prompts/202612/gh_sase_org__sase-multiprompt-261213_185124.md`

**Plan:** /home/bryan/.sase/plans/202612/merge_future_into_how_i_use.md


## Proposed Plan Preview

*Plan submitted for review.*

**Plan file:** `/home/bryan/.sase/plans/202612/merge_future_into_how_i_use.md`

> <!-- sase:links:start -->
> ## Links
> | Relation | Artifact | Why |
> | --- | --- | --- |
> | derives-from | research:202612/future_work_merge_into_how_i_use/future_work_merge_into_how_i_use__final.md | Lead research report whose "build now" recommendation and requirement changes this plan implements. |
> <!-- sase:links:end -->
> # Plan: Merge "Future Work" into "How I use SASE"
> This does `^merge-future-into-how-i-use` in `~/bob/sase_blog_v1_draft.md`. The four
> Future Work records move to the end of section 2, after the worked example. The empty
> `## 5. Future work` section goes away, and the last two sections become §5 and §6.

*See full plan file for details.*

## Prompt

%id(plan, clan=research.98) %m:@xlarge
%wait:research.98.final %q(1.5x)
#gh:gh_sase-org__sase 
You are the planning agent for a research swarm. The request below was the swarm's
research brief; the lead researcher, `research.98.final`, has already answered it.
Plan the implementation its report recommends.

Original request (context; already researched):

I want to work the ^merge-future-into-how-i-use task in the ~/bob/sase_blog_v1_draft.md
file.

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

I'll load the planning skill and read the one matching report.

The report says build now. I'll check its load-bearing claims against the live vault and the bob CLI.

The merge window is still open. Next I'll read the vault conventions, the plan this supersedes, and the records involved.

The migration contract holds two details the report missed, on `placement` and host evidence. Next I'll check vault-write conventions, the bob CLI behaviour and the hygiene claims.

The report's "drop sitting 9" cleanup has nothing to edit in the vault. Before writing exact steps into the plan, I'll rehearse the merge in a throwaway vault copy. The live vault stays untouched.

The exact envelope works. Now the post edit, checking whether `bob prose format` renumbers headings on its own.

Everything's verified and the scratch copies are gone. Last, I'll check the bead-note flags, then write the plan.

`sase bead note` has no `-P` flag, though the report's coordination step assumes one. I'll check how a note reaches another project's bead.

Bead writes route by full ID, so notes work without `-P`. The report's flag would have failed. Now I'll write the plan.

The proposal is staged. I'll finish through `/sase_final`.

I've proposed a plan to merge Future Work into "How I use SASE", and it's waiting for your approval. Your vault hasn't changed; I rehearsed the merge on a throwaway copy, and it finished with 0 errors.

**It's best to approve this soon.** The report said no `bob-cli-xs` agents were running, but it only checked apollo. The epic is running on athena, and the phase that migrates your blog album (`.12`) is already queued. It could start within hours.

If that migration is already running when you approve, the agent waits up to 24 hours for a safe point. If none comes, it stops without changing anything.

**What the plan does:**
- **Moves one beat:** Bob Task Events and its three folds go to the end of section 2, right after the worked example.
- **Removes section 5:** "What's left for Software Engineers?" becomes §5 and the Conclusion becomes §6.
- **Writes no prose:** you get short cue notes on the four records, and section 2 stays a `TODO`.
- **Adds notes to the epic:** `bob-cli-xs` and its two migration phases get the new layout.

**What you can change when you approve:**

| Decision | Default |
| --- | --- |
| When to merge | Now, rather than after the epic finishes |
| Callout or prose | Ordinary paragraphs, with one open callout as the backup |
| Goals | Keep as one clause, first to cut if the beat runs long |
| Old "Review all post-blog tasks for the Future Work section" task | Cancel it |
| Share of launches that point at a Bob task | Mention it only after re-measuring on both apollo and athena |

If you choose the callout, `sase-1xw` has to be fixed first: callouts currently publish as literal `!!! note` text.

The report also suggested dropping a Dec 19 Future Work dictation session. I found no such schedule in your vault, so if you planned one, just skip it.
