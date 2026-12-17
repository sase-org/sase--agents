# Chat History - ace-run (research.9m.cld)

- **TIMESTAMP:** 2026-12-17 06:30:18 EST
- **MODEL:** claude/opus
- **AGENT:** research.9m.cld
- **PROMPT:** `~/.sase/multi_prompts/202612/gh_sase_org__sase-multiprompt-261217_060722.md`

## Prompt

%id(cld, clan=research.9m)
%m:claude/opus@xhigh %q(1.5x, w=0.25)
#gh:gh_sase-org__sase 
You are researcher cld in a 3-researcher swarm.
The other researchers, `research.9m.cdx`, `research.9m.grk`, are independently investigating the same request and will write their own self-named reports ending in `__cdx.md` and `__grk.md`. Your report will end in `__cld.md`.

Conduct your research independently and form your own conclusions. Do NOT attempt to
locate, open, read, or otherwise consult the other researcher's report from this swarm,
even if it becomes available before you finish. Do not obtain that peer's findings
indirectly through its chat transcript, summaries, or requests to the peer. You may
independently use the same external sources, shared input material, and unrelated prior
research. You may check filenames or file existence to avoid overwriting your own
output, but do not inspect the peer's report contents. If you encounter its filename,
leave the report alone. The lead researcher will read every report and synthesize their
findings after you have all finished.

I'm thinking about migrating how I orchestrate agents from sase to paperclip (see the
https://paperclip.ing/ site and the corresponding GitHub repo). Can you do some research
to help me understand what that migration would look like? Also, what are the highest
value features of sase that would be difficult / impossible to migrate to paperclip
(i.e. What are the sase features I would miss the most)? 
First run `sase repo open research -r "Write this research report"` and use the path it prints as `<research checkout>`. Write this research to a new markdown file under `<research checkout>/202612/`.
Choose a descriptive filename stem yourself, but the filename MUST end with the
`__cld` suffix, i.e. `<stem>__cld.md` (double underscore before the
suffix). Create the report without overwrite: if the exact file already exists, pick a
different stem instead of replacing it.


After the write succeeds, register the report as a durable snapshot:

sase artifact create -p "<absolute-report-path>" -l "research:<repo-relative-report-path>"

Use the report's actual absolute path under the opened research checkout and its path relative to the research repo root
(for example
`research:202609/topic__a.md`),
including any subdirectory the steps above put it in. Do not derive the label from
the current month, the clock, or a guessed name.
Do not pass `--move`; the source stays in the research repo for later reorganization. If
registration itself fails, report that failure — do not report the research task as
fully complete.

## Response

I've opened the research repo and the Paperclip GitHub checkout. Next I'll read Paperclip's docs and code alongside sase's own docs.

The Paperclip deep-dive is back. Now I'm pulling sase's own usage data (footprint and stats) so that "what you'd miss most" rests on what you actually use.

I'm still mining your local sase usage data. The map view came back empty, so I'm pulling the hot list for your own actions instead.

I'm counting which macros and directives you actually use in your saved prompts.

I'm reading sase's concept docs so I can map each of its core nouns onto the closest Paperclip equivalent.

I've gathered the scale numbers: about 20k commits, 9.2k beads, 10 projects and 8 linked repos. Now I'm pulling precise glossary definitions for the sase features I'll compare.

I have the usage numbers I need: 95% of the prompts you type use a named macro and 66% pick a model per prompt. Now I'm writing the report.

Report written and registered. Now finalizing the turn.

I wouldn't migrate wholesale. Paperclip runs the agents fine, but it is built around running a company: org charts, approvals across several people, dollar budgets, connectors to business apps and a web dashboard. It also leaves git and PRs to the agents themselves, which goes against how sase lands changes.

The report is at `202612/sase_to_paperclip_migration__cld.md` in the research repo and is registered as `research:202612/sase_to_paperclip_migration__cld.md`. The host will commit it after this turn. I read Paperclip's code and docs but did not install or run it, so nothing on the Paperclip side was tested hands-on.

**What Paperclip is:** about 9 months old, MIT-licensed, ~122.6k GitHub stars, and changing very fast (1,247 commits so far this month). Its execution model is close to sase's: each wake is one headless run of the agent's CLI, and work continues by resuming the session on a later wake. That makes swapping the runtime the easy part.

**What you'd miss most**, ranked by your own usage (Footprint and prompt history, Sep–Dec):
1. **Macros and per-prompt directives.** 95% of the prompts you typed use a named macro, and 66% choose a model per prompt. Paperclip has nothing like this, and it has already removed two workflow features (Pipelines and Cases). Models are fixed per agent, so changing model means hiring or reassigning an agent.
2. **sase owning commits and landing.** Agents call `sase final submit` ~4.3k times and `stitch create` ~4.2k times per 90 days. In Paperclip the agents run `git`/`gh` themselves, and Claude runs with permission prompts skipped by default.
3. **The plan → epic → phase → land pipeline.** It covers 9,171 beads. Paperclip's plan documents, approvals and child tasks are the closest match, but there is no land step, no git-backed history, and moving the beads would need an import script.
4. **Memory.** Agents read sase memory ~11.9k times per 90 days. Paperclip offers one `AGENTS.md` per agent plus skills, and its memory feature is still in progress.
5. **The TUI.** You open leader mode about 56 times a day. Paperclip is web-only; its desktop app is only planned.
6. **Multi-provider research swarms.** Muse Code, which wrote 1,173 of your agent commits, has no Paperclip adapter.
7. **Monitors, tool runs and sudo gates.** Paperclip's "monitors" are timers that re-wake the agent to poll, not a wake when a command finishes.

**What you'd gain:**
- Steering or interrupting a live agent turn, instead of kill-and-edit.
- A web and mobile board.
- Sandbox and SSH runners.
- Connectors with approval rules.
- Webhook-triggered routines.
- Someone else maintaining the platform.

Budgets won't help much: usage on a Claude or ChatGPT subscription is recorded as $0, so it never counts toward a budget.

**How a move would go:**
- **Start with a bridge.** Install Paperclip on apollo and hire one agent whose command is a small script. The script reads the task, runs `sase run`, waits with `sase agent wait`, and posts the result back. You get Paperclip's board and mobile access while sase still does the landing, memory and macros. Try it for 2–3 weeks, then either go further or drop it.
- **A full migration** is a 6-phase plan in the report. I estimate 6–12 weeks, mostly writing TypeScript plugins and adapters against that fast-changing codebase. You'd come out better at web and mobile oversight but worse at writing prompts, landing safety, memory and keyboard-speed supervision.
- **Staying on sase:** if maintenance burden is the real reason, the report suggests pruning instead. Footprint shows you used 192 of 3,801 catalogued features in 90 days.
