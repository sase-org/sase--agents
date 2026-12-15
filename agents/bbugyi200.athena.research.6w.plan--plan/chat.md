# Chat History - ace-run (research.6w.plan--plan)

- **TIMESTAMP:** 2026-12-15 12:59:19 EST
- **MODEL:** claude/opus
- **AGENT:** research.6w.plan--plan
- **PROMPT:** `~/.sase/multi_prompts/202612/gh_sase_org__sase-multiprompt-261215_121823.md`

**Plan:** /home/bryan/.sase/plans/202612/expected_commit_policy.md


## Proposed Plan Preview

*Plan submitted for review.*

**Plan file:** `/home/bryan/.sase/plans/202612/expected_commit_policy.md`

> <!-- sase:links:start -->
> ## Links
> | Relation | Artifact | Why |
> | --- | --- | --- |
> | derives-from | research:202612/expected_commit_policy/expected_commit_policy__final.md | Lead research report for ^coders-must-commit-or-var; this epic implements its recommended observe-first design, requirement adjustments A1-A8, and rollout phases A-C. |
> <!-- sase:links:end -->
> # Expected-commit policy
> Implements Bob task `^coders-must-commit-or-var` following the lead research report
> `research:202612/expected_commit_policy/expected_commit_policy__final.md` (verdict:
> **build**, observe-first, warn-only). The report's recommended solution and its

*See full plan file for details.*

## Prompt

%id(plan, clan=research.6w) %m:@xlarge
%wait:research.6w.final %q(1.5x)
#gh:gh_sase-org__sase 
You are the planning agent for a research swarm. The request below was the swarm's
research brief; the lead researcher, `research.6w.final`, has already answered it.
Plan the implementation its report recommends.

Original request (context; already researched):

I want to work the ^coders-must-commit-or-var task in the ~/bob/sase.md file.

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

I've read the research report (verdict: build, observe-first). Now I'm checking its key claims against the code before writing the epic plan.

Drafting decisions now — checking whether any memory note would become false after this work (which would need a `corrects:` decision).

Verification done; no memory note becomes false. Writing the epic plan file now.

Now adding the phase list to the frontmatter.

Validation passed with one warning. The validator's guidance also says each phase description should be a short `<id>: ` summary with details in the plan body, so I'm restructuring the plan that way.

Now adding per-phase body sections carrying the details, placed before the Follow-ups section.

Validation passes cleanly. Proposing the plan.

I've proposed an epic plan for `^coders-must-commit-or-var`. It is staged for your approval, and nothing runs until you approve it.

**The gap.** Agents can't currently end with uncommitted work: the host either commits a dirty tree or records a typed deferral. The silent case is a clean finish. A coder that committed nothing shows the same plain DONE as one that landed three commits. The plan follows the research report's verdict: build it, start with warnings only, and type the outcome. Typing matters because about 80% of these no-commit sessions turn out to be fine, so an untyped badge would just become noise.

**What the plan does (9 phases):**
- **Which agents it applies to.** The host marks an agent at launch, based only on how it was launched: tale coders, epic-phase workers and task workers. Landers, planners and research agents are never marked. The mark carries over to monitor, gate and successor turns and is cleared on retry.
- **One shared check in sase-core.** It counts only real commits, never the bead-close bookkeeping rows. It also validates the reason variable, `NO_COMMIT_REASON='<kind>: <detail>'`, and returns `met`, `explained`, `optional_none`, `unexplained` or `unavailable`.
- **When it runs.** Once per piece of assigned work, when that work actually finishes, in both completion paths. That includes a monitor that stops with nothing after it. The check can never block or fail a commit.
- **Where you see it.**
  - An amber or dim chip on the Agents row.
  - A line on the FINAL receipt and in the `sase agent show` / `sase final status` text.
  - A notification only for `blocked`, `incomplete` or `unexplained`.
  - A `NO COMMIT (<kind>): <detail>` note on the assigned bead.
- **Agent instructions** (your task asked for these). Marked agents see a block in `sase final context` with the ladder: fix it now if that's safe, otherwise use a gate or `/sase_questions`, and give a typed reason only as a last resort. The `/sase_var` and `/sase_final` skills document this, and `/sase_plan` tells planners about the opt-out.
- **Opt-out.** An `expect_commit: false` field on epic phases and tales, built last. An agent can't opt itself out; only the plan can.

**Where I departed from the report:**
- **Flag lifecycle.** The report wanted the beta flag off by default with a soak period. Your flag rules in `sase/memory/sase_flags.md` say an epic's beta flag is temporary and the epic removes it before landing. So by default the last phase removes the flag, and the choice is a decision you can flip.
- **No two-week soak between rollout steps.** Phases in one epic land back to back, so the soak happens after the epic lands.
- **No memory note is edited.** I dropped the report's extra instruction paragraph for marked agents. The `sase final context` block already reaches those agents at the right moment.

**Decisions on the approval sheet:**

| Decision | Default |
| --- | --- |
| `flag_lifecycle` | `scaffold` — remove the flag when the epic lands |
| `notify_loud` | on |
| `bead_note` | on |
| `stamp_task_workers` | on |
| `land_epic_audit` | off — you didn't ask for it |

Plans allow only five decisions, so the report's other open questions are fixed in the plan body at the report's recommendations.

**Follow-ups, not in this epic:**
- Turning `unexplained` into a real failure, only if data after landing shows real misses getting through.
- A line in Telegram completion messages.
- The `#commit`/`#pr`/`#propose` macros.
- Carrying the reason in the final declaration instead of a variable.

I checked the report's key claims against the code first and they held, including the closed set of plan phase fields in sase-core.
