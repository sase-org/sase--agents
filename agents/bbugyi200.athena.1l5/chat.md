# Chat History - ace-run (1l5)

- **TIMESTAMP:** 2026-12-07 08:51:32 EST
- **MODEL:** claude/opus
- **AGENT:** 1l5

## Prompt

#gh:gh_sase-org__sase Can you help me understand the current state of our attempts to improve the
`%auto` directive? See the auto_directive_autonomy_policy.md file in the research
sidecar repo for context. Make sure your report is concise, easy to understand, and
contains great visuals. 
First run `sase repo open research -r "Write this research report"` and use the path it prints as `<research checkout>`. Write this research to a new markdown file under `<research checkout>/202612/`.


After the write succeeds, register the report as a durable snapshot:

sase artifact create -p "<absolute-report-path>" -l "research:<repo-relative-report-path>"

Use the report's actual absolute path under the opened research checkout and its path relative to the research repo root
(for example
`research:202609/topic.md`),
including any subdirectory the steps above put it in. Do not derive the label from
the current month, the clock, or a guessed name.
Do not pass `--move`; the source stays in the research repo for later reorganization. If
registration itself fails, report that failure — do not report the research task as
fully complete. %m:@xlarge %q(1.5x,w=0.3)

## Response

Reading the October `%auto` research report, then I'll check what has actually shipped since.

Read the three October reports (policy → UX → epic roadmap). Now checking which epics actually shipped, using beads, git, and current code.

Found it: the safety fixes (P0) and E1 ("one autonomy record") shipped Oct 8–10, and three later user decisions changed the plan. Now pulling live data from `sase autonomy` and the decision log.

Decision log has 780 rows since E1 landed (Oct 9). Now measuring nesting depth and `%auto` prompt usage for the charts.

Open follow-ups checked. Last: what December's gate-algebra research says about `%auto`, and the decisions roster.

Gate data in hand. Quickly verifying today's `%auto` behavior live with `sase autonomy explain` across spellings.

Now building the charts. First, one more data pull: monthly gate answers split into human / auto-by-epic-worker / auto-by-other, so the main chart spans Jul–Dec.

Writing the chart script (matplotlib via `uv`, scratch dir outside the repo); figures go next to the report.

Three layout problems to fix: the legend covers a label in fig 1, and the source footnotes overlap the axis labels in figs 2 and 3. Re-rendering.

Charts look right. Now the Mermaid status diagram of the roadmap.

Global `mmdc` can't find Chrome on this host, so I'm trying the skill's pinned CLI.

Too wide (42% fit). Revising: stacking the two lower groups vertically and shortening labels.

Fits at 97%. One fix: the reversals are out of date order, so I'm pinning them chronologically.

Figures done. Before writing, checking one claim: the decision log almost never records `top_level`, so I'm looking at how `creator_role` is assigned.

Confirmed: human-launched agents carry a `workflow_name`, so the log files them as `workflow`. Checking an existing December report's header format, then writing.

Writing the report.

Fixing two claims I haven't fully verified: that every `bob-cli-an` batch closed, and the scope of the bead count.

Report written. Registering it as a durable artifact snapshot.

Registered (`file:explicit:1594f3a88671be369657be59`). I'm filing the one new defect I found (the `creator_role` misclassification) as a task bead, per project convention.

No duplicates. Sweeping the last week's task beads and the in-progress epics.

Nothing related or causal. Checking the `bug` task type's required fields, then creating the bead.

Bead `sase-1ws` filed and ready. Updating the report to reference it, then re-registering the snapshot so it matches.

Final snapshot registered (`file:explicit:d10f696ee845491084705b6c`). Finishing the turn through `/sase_final`.

I wrote the report and registered it as `research:202612/auto_directive_status/auto_directive_status.md` (latest snapshot `file:explicit:d10f696ee845491084705b6c`). It has four figures: a roadmap status diagram and three charts, each with its data table. The research repo commit is declared and the host makes it after this turn.

**Where `%auto` stands:**

- **The safety work shipped, Oct 8–10.** Two epics landed: "Truthful `%auto`" (`sase-1id`) and "One autonomy record" (`sase-1ip`).
  - `%auto(...)` and `%auto:off` no longer turn on full automation by mistake.
  - Turning auto off with `A` now actually sticks.
  - Every automatic decision comes from one Rust evaluator, and `sase autonomy explain | log` shows why each one happened.
  - Seven of the October report's eight defects are fixed or no longer apply. The eighth (epic workers launching nested epics) was moved into config, and you chose to keep the old default.
- **You then narrowed it three times:**
  - Oct 9: epic workers launch nested epics by default.
  - Oct 10: agents are never told their autonomy.
  - Oct 24: `%auto` never answers questions.
- **The "much more powerful" half never started.** E2 (a pause brake and alerts) and E3 (named profiles like `overnight`, and `%auto(q=ask)`) have no beads. Any spelling beyond the four built-in profiles is a launch error.
- **How you use it has changed.** Your typed prompts went from 76% `%auto` in early October to about 2% in November. Epic workers now account for 74% of automatic decisions, so `%auto` is mostly a machine setting now.
- **One roadmap trigger has fired.** Worker-launched epics were supposed to prompt action if they chained "more than about two deep". 17 root epics went three or more levels. Examples:
  - `sase-1lh`: a chain of "Finish…/Repair…" epics, 7 levels, to ship v0.18.0.
  - `bob-cli-an`: 16 levels, but a deliberate chain of backlog batches.

**Recommendations in the report:**
1. Drop E3 as planned, since its premise was you typing `%auto` on most prompts.
2. Decide how deep worker epics may nest. I'd recommend pulling just the `epic: approve(max_depth=N)` piece forward as a single small task.
3. Build E2 only if worker fan-out bothers you, and keep it to a pause brake plus an alert when a worker launches an epic.
4. Close the small leftovers: `sase-1j8`, `sase-1jh` and `sase-1ws`.

**New bead `sase-1ws`:** I filed it as a bug and marked it ready for triage. The decision log records your own agents as "workflow" agents, which it is supposed to keep separate from "top-level" ones. So the roadmap's planned human-vs-worker comparison can't be measured yet.

All the numbers come from athena only; apollo's data isn't included.
