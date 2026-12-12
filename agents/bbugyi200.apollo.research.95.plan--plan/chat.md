# Chat History - ace-run (research.95.plan--plan)

- **TIMESTAMP:** 2026-12-12 12:51:19 EST
- **MODEL:** claude/opus
- **AGENT:** research.95.plan--plan
- **PROMPT:** `~/.sase/multi_prompts/202612/gh_sase_org__sase-multiprompt-261212_120932.md`

**Plan:** /home/bryan/.sase/plans/202612/not_ready_cue_cards.md


## Proposed Plan Preview

*Plan submitted for review.*

**Plan file:** `/home/bryan/.sase/plans/202612/not_ready_cue_cards.md`

> <!-- sase:links:start -->
> ## Links
> | Relation | Artifact | Why |
> | --- | --- | --- |
> | derives-from | [research:202612/sase_blog_why_not_ready/sase_blog_why_not_ready__final.md][1] | Lead report whose six cue cards, hide list, and mechanics this plan corrects and applies. |
> [1]: https://github.com/sase-org/sase--research/blob/main/202612/sase_blog_why_not_ready/sase_blog_why_not_ready__final.md
> <!-- sase:links:end -->
> # One cue card per not-ready zettel
> ## Goal
> Bryan is about to write §4 of the blog post, "Why SASE is still NOT ready?". The six

*See full plan file for details.*

## Prompt

%id(plan, clan=research.95) %m:@xlarge
%wait:research.95.final %q(1.5x)
#gh:gh_sase-org__sase 
You are the planning agent for a research swarm. The request below was the swarm's
research brief; the lead researcher, `research.95.final`, has already answered it.
Plan the implementation its report recommends.

Original request (context; already researched):

Can you help me add one or more new record note bullets to each
~/bob/sase_blog_zettel.md album note record in the "not_ready" section that summarizes
and consolidates the guidance of any other notes on that record and then hides the other
records by adding a `#hide` tag to them?

- The new note bullet(s) should include the fold/anchor heading, links to carries/folds,
  recommended changes (if any), and anything else useful I am not thinking of here.
- See how we did this for the records in the "close" (aka "Conclusion") section for
  context and inspiration.

Your research report should also include some general guidance on how you think I should
approach writing the "Why SASE is NOT ready?" section.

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

I'll start with the lead's report and the planning skill.

The `research:` label doesn't resolve from this workspace, so I'll use the registered `file:` snapshot, as the contract says.

The records and the close precedent match the report. Next I'll check the facts on the cards against the repos.

Bryan snapshotted this exact section as an annotatable reference today. If it holds annotations, they outrank the report, so I'm checking it now.

Every fact is settled now. I'll write the corrected cards and rehearse the whole pass on a throwaway copy of the album, leaving the live vault alone.

The `toobig_split` routine is still running on athena, so that claim holds. Now the rehearsal.

The rehearsal is clean: 6 visible cards, 23 hidden notes, 0 errors, and the live vault is untouched. I'll write the plan now, embedding exactly the card text I rehearsed.

Validation passes. One last check: extract the cards from the plan file itself, replay them on a fresh copy, and confirm the alternate-decision replacements match real text.

The plan is staged, and the replay of its own card text left exactly one visible note on each record. I'll clean up the scratch copies of the vault and close out the turn.

I've staged a plan to give each of the six not-ready records one new consolidated note and hide everything older on them. It's small enough for one agent, and nothing in your vault has changed yet.

Each new note is a cue card in the style of your Conclusion ones: anchor/fold heading, links, what to say, a recommended claim change with wording, what to skip, and what to verify. The plan includes the full text of all six. I rehearsed the pass on a copy of your vault: one visible note per record, 23 hidden, and no errors from `bob records check`.

The research report's approach holds up, but I corrected its card text:

- **File-size cap:** it's older than the report says. You added it on 2025-11-08, 19 days after the first commit of the prototype that became SASE. That strengthens the case for dropping "up-front" from the Too Complex claim.
- **"Dictate":** the report's cards kept telling you to dictate, which you'd already read a report debunking. I removed it and used that story as your prompt-debt example.
- **Proposed claims:** the cards now spell out the wording, because the notes that held it are about to be hidden.
- **Monorepos:** the cards now say §6 covers these, not the Conclusion.

The cards use short sub-bullets rather than one long paragraph, because they carry more than the Conclusion ones did.

You can answer three questions when you approve:

1. **Which fold should end the section?** The default is Mentors, your "don't use this" warning. The alternative is Fighting Slop, which also swaps two link lines in the article.
2. **Should your own three short notes be hidden too?** The default is yes, since each one is carried into a card.
3. **Should the one-note-per-record rule go into the album note now?** The default is to wait until you've written this section.

For how to write the section itself, use the report's guidance (`research:202612/sase_blog_why_not_ready/sase_blog_why_not_ready__final.md`), but type it instead of dictating and leave monorepos to §6.
