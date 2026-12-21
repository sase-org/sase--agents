# Chat History - ace-run (research.7g.plan--plan)

- **TIMESTAMP:** 2026-12-21 08:49:20 EST
- **MODEL:** claude/opus
- **AGENT:** research.7g.plan--plan
- **PROMPT:** `~/.sase/multi_prompts/202612/gh_sase_org__sase-multiprompt-261221_075450.md`

**Plan:** /home/bryan/.sase/plans/202612/agents_tab_auto_refresh.md


## Proposed Plan Preview

*Plan submitted for review.*

**Plan file:** `/home/bryan/.sase/plans/202612/agents_tab_auto_refresh.md`

> <!-- sase:links:start -->
> ## Links
> | Relation | Artifact | Why |
> | --- | --- | --- |
> | derives-from | [research:202612/agents_tab_auto_refresh/agents_tab_auto_refresh__final.md][1] | Lead-consolidated research for the Bob task sase.md#^fix-auto-refresh-issue; its verified root causes, requirement adjustments R1-R7, and phased recommendation are this epic's baseline. |
> [1]: https://github.com/sase-org/sase--research/blob/HEAD/202612/agents_tab_auto_refresh/agents_tab_auto_refresh__final.md
> <!-- sase:links:end -->
> # Agents tab auto-refresh converges without `rr`
> This plan works the Bob task `sase.md#^fix-auto-refresh-issue`: the user wants the
> Agents tab to stay fresh without `rr`, and without hurting performance. It follows the

*See full plan file for details.*

## Prompt

%id(plan, clan=research.7g) %m:@xlarge
%wait:research.7g.final %q(1.5x)
#gh:gh_sase-org__sase 
You are the planning agent for a research swarm. The request below was the swarm's
research brief; the lead researcher, `research.7g.final`, has already answered it.
Plan the implementation its report recommends.

Original request (context; already researched):

I want to work the ^fix-auto-refresh-issue task in the ~/bob/sase.md file.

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

The research label doesn't resolve from this project; falling back to the record's `file:` ref snapshot.

Checking the sase-core index storage schema for the Phase 2 cursor design.

Verification's done: every load-bearing claim in the report I checked holds against the code. I'm checking a few test-harness and schema-migration details, then I'll write the epic plan.

Validation passes. Next I'm updating the body so it matches the five remaining decisions, and recording the other five open questions as settled defaults.

Now I'm applying the body edits.

The plan validates. Proposing it now.

I've proposed the Agents-tab auto-refresh plan as a 10-phase epic, and it is staged for your review. Nothing starts until you approve it.

**Input.** I used the lead research report `research:202612/agents_tab_auto_refresh/agents_tab_auto_refresh__final.md`. Its label didn't resolve from this project, so I read it through its `file:` snapshot ref. The report says build it, at high priority, so there was no reason to stop.

**Checked against the code.** The report's main claims all hold at `7291e039ce`:
- The delta fast path gives up whenever any dismissed rows exist (`_loading_delta_scaled.py`).
- The watcher thread can die without a log line, and `_watcher_active()` still reports it as running.
- The index token check ignores the SQLite `-wal` file.
- Watch pruning drops WAITING, QUEUED, QUESTION and plan-review rows.
- The automatic broad load clears pending row updates unconditionally and never hands queued work to a runner.
- Refresh is skipped entirely while the prompt is open.
- The index schema in sase-core can take the new cursor columns additively, without a rebuild.

**Phases.** Every phase is medium except `live-verify`, which is small.

| Group | Phases | What they do |
|---|---|---|
| Measure | `rr-witness` | Logs every row a manual refresh fixes, with the likely cause attached |
| Mechanical fixes | `delta-fastpath`, `scheduler-ownership`, `watcher-integrity`, `delta-latency`, `watch-coverage`, `self-heal` | The verified sase-only bugs, in the report's order |
| Change cursor | `core-cursor` (in sase-core), `cursor-adapter` | The artifact index records content changes in order, and the TUI turns them into exact row updates |
| Verify | `live-verify` | Benchmarks against the targets; no commit expected |

The report's final "simplify" phase only makes sense once the witness shows `rr` fixing nothing, so it's a follow-up rather than part of this epic. So are remote fleet rows and stand-alone named-proc rows.

**Where the plan departs from the report:**
- **No fallback for older sase-core builds.** The report wanted the adapter to keep today's behaviour when the new binding is missing. The `rust-core-required` decision forbids that kind of fallback, and CI already fails when sase calls a binding the pinned core lacks. The adapter calls the binding directly and moves `sase-core-revision.txt`.
- **`core-cursor` runs alongside the mechanical fixes.** It only adds storage in sase-core and changes no TUI behaviour. `cursor-adapter`, which does change behaviour, still waits for all of the fixes.
- **One report item split in two.** The report's fifth fix became `watch-coverage` and `self-heal`. Phases that edit the same refresh files run one after another rather than in parallel.

**Your decisions at review.** The plan format allows five, so I took the five open questions that matter most:
1. Ship the change cursor in this epic now (default) or defer it.
2. Freshness target: 95% of changes visible within 3 s and none later than 15 s (default), or within 2 s.
3. Keep applying small updates while you're typing a prompt (default yes).
4. How long a finished row stays watched: 10 minutes (default) or 30.
5. `.sase` RUNNING-claim routing: defer (default) or include.

The plan settles the report's other five open questions at the report's own defaults:
- **Remote fleet rows:** out of scope.
- **Named-proc rows:** out of scope.
- **300 s safety reload:** stays unchanged.
- **Cursor tuning:** about 10,000 deletion records kept, query limit of 257.
- **Batched index writes:** not added.

No memory notes change, so there are no memory decisions. Checking the live TUI after a restart, and any global reinstall, is left to you in a checklist from the last phase.
