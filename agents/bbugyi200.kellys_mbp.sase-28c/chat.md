# Chat History - ace-run (sase-28c)

- **TIMESTAMP:** 2026-12-29 19:53:00 EST
- **MODEL:** claude/opus
- **AGENT:** sase-28c

## Prompt

#gh:gh_sase-org__sase
%id(sase-28c, bead=sase-28c)
%m:@xlarge
Can you complete the work for task bead sase-28c by running the `sase bead read sase-28c -r "Need the task scope"` command,
reviewing the command's output, doing the work, and then closing the bead by running the
`sase bead close sase-28c --note "<what you verified>"` command? If SASE says your bead changed, read it
before you continue.

If the host notice says the task bead was already closed when this run started, the run is attached to the closed
bead. Only the host notice tells you that; if `sase bead read` shows a closed bead and no host notice said so, you
copied the wrong ID — re-copy `sase-28c` from this prompt before concluding anything. Check whether the
earlier work landed before redoing anything. Only when the host notice said the bead was already closed and the
work is genuinely unfinished, run `sase bead open sase-28c` first; otherwise never run `sase bead open` on
your own bead, and view it with `sase bead read sase-28c -r "<why you need this bead>"` instead.
The `sase bead close` step is then a safe no-op or the real close.
Make sure your report is concise, easy to understand, and contains great visuals. 
First run `sase repo open research -r "Write this research report"` and use the path it prints as `<research checkout>`. Write this research to a new markdown file under `<research checkout>/$(date +%Y%m)/`.


After the write succeeds, register the report as a durable snapshot:

sase artifact create -p "<absolute-report-path>" -l "research:<repo-relative-report-path>"

Use the report's actual absolute path under the opened research checkout and its path relative to the research repo root
(for example
`research:202609/topic.md`),
including any subdirectory the steps above put it in. Do not derive the label from
the current month, the clock, or a guessed name.
Do not pass `--move`; the source stays in the research repo for later reorganization. If
registration itself fails, report that failure — do not report the research task as
fully complete. %q(1.5x,w=0.3)

## Response

I'll load the guidance I need and look at the linked Bob task.

The "coder" role comes from `sase-286`, which is being built today. I'll read its bead and plan, plus the prior report.

Now I'll read the epic plan, its phase beads, and the autonomy roles module, then trace every place SASE classifies an agent by role.

The role now has a clear source: `queue.role_weights` with three fixed keys. Next I'll check how many separate "role" lists SASE already has, and what happened to earlier role-like features.

SASE already built "custom roles as data" once, in `sase-5g`. I need to know what happened to it, and what the session's "open-set role" is.

SASE already built user-defined roles and removed them ten days later. I'll find out why, and see what Bryan's own config uses in place of roles.

Two prior documents look directly relevant: the plan that removed custom roles, and a report titled "xprompt role binding". I'll read those plus the autonomy roadmap.

The picture is getting clear. Next I'll measure how often SASE could actually know an agent's role at launch, and check how comparable tools define roles.

Titles are cut off too early to settle this. The direct test: of the sessions that did become planners, how many said so in their launch prompt? I'll check the agent catalog.

SASE only gives an agent the planner role after it proposes a plan. This Mac has just 4 planners, too few to measure, so I'll take a read-only sample on athena, where most agents run.

Useful surprise: 57 turns carry the `plan` role label, but far fewer seem to have proposed a plan. I'll cross-check launch signal against outcome for every first turn on athena in the last two weeks.

The "planned" column is contaminated: phases and landers inherit the epic's plan path, so nearly all of them look like planners. I'll use only the field recorded when an agent submits its own plan.

Test confirmed: a per-project role value works for agent runs but is invisible to the TUI. Now the visuals. First the chart palette and a plotting tool.

I have what I need. I'll draw the chart first, then the design diagram.

Both visuals read clearly on their own. Writing the report now.

Every number matches. Two statements go a little further than my evidence, so I'll tighten them and check the roadmap citation before registering.

The report is written and registered. Next I'll put the answer on the Bob task, then close the bead.

The only change this turn is the research report, because the task was a question and no SASE code needed to change. I'll record that reason, then commit the report.

Making the "coder" role generic is a good direction, but I'd build a smaller version, and only after `sase-286.1` lands. The report is written and registered, the answer is on your Bob task, and `sase-28c` is closed.

**What to build:** save one role name on every agent turn. Macros can declare it (`#plan` means planner), and settings like `role_weights` look it up. Skip full roles that bundle a model, prompt and autonomy for now.

- **Your sase planner example needs no custom role.** Add a shared `planner` role, then give it a different number in the sase project's config.
- **Macros are the right place to declare roles.** On athena over the last two weeks, about 9 in 10 agents were started by SASE, a macro or a scheduled job, not a prompt you typed.
- **It won't change capacity much by itself.** You only want two weights today, 4 and 1. The gain is one consistent role name and per-project numbers.
- **You've removed two similar features already:** custom session roles in July, after 10 days, and the `@coder` model alias in August.

**Blockers**
1. `sase-286.1`, which adds the coder role, is still open and changes the same launch code.
2. The saved `plan` label can't be trusted: 264 of the 494 first turns that carry it never submitted a plan.
3. The TUI ignores project config on purpose, so the approval panel would show the wrong default weight for a project with its own number.
4. The same agent goes by different names in different places, such as `code` and `coder`.

**Questions for you**
1. Which custom role would you write first, and what would it change? I suggest `researcher`, which covers 24% of those agents.
2. Does a large epic phase count as a planner? I'd say yes, matching your note on `sase-286`.
3. Can a project's config loosen a role? I'd allow it for weights, but let autonomy only get stricter. Otherwise a repo you clone could approve its own agents' plans.
4. Should a role choose the model? I'd say no, and keep choosing by size.

The report has a chart, a design diagram and the build order: `research:202612/generic_agent_roles.md`. The agent counts come from athena only and are close, not exact.
