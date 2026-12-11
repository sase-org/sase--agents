# Chat History - ace-run (research.90.plan--plan)

- **TIMESTAMP:** 2026-12-11 10:39:32 EST
- **MODEL:** claude/opus
- **AGENT:** research.90.plan--plan
- **PROMPT:** `~/.sase/multi_prompts/202612/gh_sase_org__sase-multiprompt-261211_100928.md`

**Plan:** /home/bryan/.sase/plans/202612/issue_intake_chooser.md


## Proposed Plan Preview

*Plan submitted for review.*

**Plan file:** `/home/bryan/.sase/plans/202612/issue_intake_chooser.md`

> # Issue intake chooser for sase-org/sase, plus the Out of Tokens claim
> ## Context
> The research lead's report
> (`research:202612/out_of_tokens_issue_intake_and_job_ask/out_of_tokens_issue_intake_and_job_ask__final.md`)
> returned **BUILD**. GitHub already has the "pick a type when you open an issue"
> behavior: the **issue template chooser**. Three YAML issue forms plus a `config.yml`
> with `blank_issues_enabled: false` in `.github/ISSUE_TEMPLATE/` on `master` turn
> `https://github.com/sase-org/sase/issues/new` into a three-card picker (Bug / Feature /
> Question). Each form stamps one label and one native org issue type on the reader's
> behalf. That matters because public readers cannot apply labels themselves. No GitHub

*See full plan file for details.*

## Prompt

%id(plan, clan=research.90) %m:@xlarge
%wait:research.90.final %q(1.5x)
#gh:gh_sase-org__sase 
You are the planning agent for a research swarm. The request below was the swarm's
research brief; the lead researcher, `research.90.final`, has already answered it.
Plan the implementation its report recommends.

Original request (context; already researched):

I need some help improving the claim that I use for the
~/bob/sase_blog_zettel/out_of_tokens.md sase_blog_zettel record note before I can use it
to write the end of (the last beat of) the "Conclusion" section.

- See the ^reader-act-something task in the ~/bob/sase_blog_v1_draft.md file for
  context.
- I want to create a list of GitHub labels that represent types of issues and start
  automatically prompting the user to select a type label when they create a new
  sase-org/sase issue. I'm pretty sure GitHub issues already support this somehow.
- The planner agent should do its best to set the repo up as necessary so this just
  works (i.e. create the labels, set up the automatic label prompt, etc...).
- We should support at least the following issue types (you can add more, but only if
  you are confident in them):
  - bug: A product defect / something not working the way I expected it to.
  - feature: A new feature request.
  - question: Used if someone has a question about SASE
- The claim should not mention any `type:poll` issues, since I don't plan to do this
  anymore. Instead, it should link to https://github.com/sase-org/sase/issues/new (to
  ask users to open issues if they run into any bugs or have any questions).
- We should also make it clearer that I am not abandoning this project, but will be
  dedicating myself to finding a job ~1 week after I make this post, so the time that I
  spend on it will soon be limited.
- On that note, the final beat of the conclusion should also serve as a (gentle) ask for
  a job recommendation from anyone that shares my thinking and works at a company
  seeking to hire a new (software) factory worker.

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

Now I'm cleaning up references to the decisions I cut and settling those questions in the plan body.

I've written and proposed the plan, and it's now waiting for your approval. I haven't changed any files or anything on GitHub yet; the coder does that once you approve.

**Verdict:** The research said to build it, and I agree. GitHub never asks someone opening an issue to pick a label, but it does have a template chooser that does the same job. You put three issue forms (Bug, Feature, Question) and a config file in `.github/ISSUE_TEMPLATE/` on `master`. After that, https://github.com/sase-org/sase/issues/new shows three cards, and each form adds its label and GitHub issue type automatically. That matters because people outside the project can't add labels themselves. No bot, Action or Discussions is needed.

**Checked against the live repo today**, and the report's facts hold:
- `bug`, `enhancement` and `question` labels exist; `feature` doesn't. No issues use `enhancement`, and nothing references it, so the plan renames it to `feature` rather than adding a duplicate.
- The org's issue types are Task, Bug and Feature. There's no Question type.
- The `gh` token lacks the `admin:org` scope, so the coder almost certainly can't create the Question type.
- There are no issue templates yet, and private vulnerability reporting is off.

**What the plan does**, as one small tale for one coder:
1. Rename `enhancement` to `feature` and rewrite the descriptions of all three labels so they make sense to readers.
2. Try to create the Question type. If that fails, the Question form ships without a type and a follow-up bead adds it later, so this can't block launch.
3. Turn on private vulnerability reporting.
4. Add the three forms plus the config file. Each form has one required field, and blank issues are turned off for the public (you keep a maintainer escape hatch).
5. Point CONTRIBUTING.md and the README's Support link at the chooser.
6. Replace the `out_of_tokens.md` claim. It drops the poll promise, links `/issues/new`, says SASE isn't being abandoned but your time shifts to the job search about a week after the post, and asks gently for job introductions. The old claims stay in the dated notes. It also rewrites the `^polls-preview` launch task into a checklist for checking the chooser.

The coder won't write the Conclusion beat itself; that's yours.

**Where I departed from the report:**
- **Form wording:** the forms just say "maintained by one person, replies can be slow." They don't mention the job search, because the forms are permanent and that text would go stale.
- **No "Hiring?" card on the chooser by default.** The job ask is temporary and meant to be gentle, so it lives in the post.
- **Vault edits are in scope:** the coder updates the vault notes instead of leaving that to you.

**Decisions you'll see in review (default first):**
- Update the vault notes: apply, or repo only.
- Hiring card on the chooser: omit, link to your GitHub profile, or a mailto link.
- Private vulnerability reporting: enable, or skip.
- Claim link: `/issues/new`, or `/issues/new/choose`.
- Doc pointers: add them, add them plus a dated README note about slower replies, or none.

The other open questions are settled in the plan body: the Question type, the job ask's contact route, the "software factory worker" wording and the note title.

**Optional before approving:** create the Question type yourself at https://github.com/organizations/sase-org/settings/issue-types (about 30 seconds). The coder will detect it and set it on the Question form in the same change.

After the files reach `master`, a few checks need you. Open `/issues/new` from an account that isn't a collaborator, because your admin view looks different. File one throwaway issue per form to confirm the label and type, then delete them. These steps become the rewritten `^polls-preview` task.

I had to drop the plan's link back to the research report because proposing failed on it. The plan body names the report's research label instead.
