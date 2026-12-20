# Chat History - ace-run (research.9w.cld)

- **TIMESTAMP:** 2026-12-20 11:58:42 EST
- **MODEL:** claude/opus
- **AGENT:** research.9w.cld
- **PROMPT:** `~/.sase/multi_prompts/202612/gh_sase_org__sase-multiprompt-261220_111942.md`

## Prompt

%id(cld, clan=research.9w)
%m:claude/opus@xhigh %q(1.5x, w=0.25)
#gh:gh_sase-org__sase 
You are researcher cld in a 4-researcher swarm.
The other researchers, `research.9w.cdx`, `research.9w.grk`, `research.9w.gem`, are independently investigating the same request and will write their own self-named reports ending in `__cdx.md` and `__grk.md` and `__gem.md`. Your report will end in `__cld.md`.

Conduct your research independently and form your own conclusions. Do NOT attempt to
locate, open, read, or otherwise consult the other researcher's report from this swarm,
even if it becomes available before you finish. Do not obtain that peer's findings
indirectly through its chat transcript, summaries, or requests to the peer. You may
independently use the same external sources, shared input material, and unrelated prior
research. You may check filenames or file existence to avoid overwriting your own
output, but do not inspect the peer's report contents. If you encounter its filename,
leave the report alone. The lead researcher will read every report and synthesize their
findings after you have all finished.

Can you do some research with the goal of helping me determine how similar sase is to
paperclip? Also, can you find any other tools / GitHub projects that are even more
similar to sase? Give paperclip and every other similar project you think is worth
flagging a similarity score between 1-10. 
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

Status: I've pulled current checkouts of Paperclip, Gas Town and two curated "agent orchestrator" lists, and I'm now filtering those lists for projects that share sase's distinctive features.

Status: shortlist done. I'm sending three helper agents to check about 20 candidate projects against a fixed sase feature rubric, while I verify Paperclip and Gas Town/Gas City myself.

Status: the three helpers are back with evidence on 19 candidates. I'm now checking Paperclip and Gas Town/Gas City directly at today's commits, then spot-checking the helpers' top claims.

Status: Gas City is the reworked Gas Town core, with formulas, beads, orders, packs and many providers. I'm reading its formulas guide to settle who commits and how review gates work.

Status: the report is written. I'm fixing three wording overstatements I caught on re-read, checking Paperclip's commit rate, and then registering the artifact.

Now registering the report as a durable artifact.

Paperclip scores **4/10** for similarity to sase (4.2 before rounding). About ten other projects score higher, and none is a near-copy of sase.

**Paperclip.** It shares much of sase's machinery, scoring 6.3/10 on mechanics alone:
- it drives several vendors' coding CLIs without a UI;
- each time it wakes an agent, that run is bounded and the agent exits when it has to wait;
- it tracks issues with blockers and plan documents, runs scheduled routines, and keeps run and cost records.

But it is built as the opposite kind of product. Paperclip runs a "company" of agents with titles and reporting lines, from a web and mobile board, and stores its state in Postgres. Its agents commit and push their own changes, and its own README says it is "not a prompt manager". One recent change moves it toward sase: a December 19 commit adds a tool through which agents in its restricted low-trust mode propose pull requests via the server instead of pushing themselves. That applies only to that mode.

**Projects more similar than Paperclip:**

| Score | Project | Why |
|---|---|---|
| **8** | Atlas ADE | Closest in philosophy: the orchestrator does all commits and landing, records live in git, its "rulings" work like decision records, and questions have a default and deadline so they never stall work. But it is 5 weeks old with 27 stars. |
| **6** | Gas City / Gas Town | Steve Yegge's line, built on the same beads idea sase borrowed. Gas City, the successor, now pairs a workflow language with beads, schedules and per-task provider choice. It's the one to study if you look at only one. |
| **6** | YYLO | Git-based task ledger; you can reference a tracked task by ID inside a prompt (`##ID`). |
| **6** | Ordewell | Each task picks its own provider and model; the orchestrator writes the commits after checking evidence the task is done. |
| **6** | AWS CLI Agent Orchestrator | Broadest provider list after sase, a terminal UI, a review panel of several agents, memory, and schedules. |
| **6** | ai-devkit | Closest single-developer terminal setup, with a Telegram channel. |
| **6** | NEEDLE | The most beads-based: headless workers each claim a bead, plus an escalation ladder that ends with a human. |
| **6** | Claude Code's own multi-agent features | Covers most of the category itself, but only for Claude, and its agents commit for themselves. |
| **6** | Archon | The richest workflow language in the set. |
| **6** | maister | On mechanics alone it is the closest of all (9.2). It drops because it is a team web platform. |

**What only sase has.** I found no other project combining these four:
- macros and control directives written inside the prompt text;
- instructions rebuilt from curated memory for every agent run;
- one-turn agents whose long commands are handed to monitors that wake a follow-up;
- the host committing across several repos from an agent's declaration.

Each has a nearest equivalent somewhere, but no project has more than three.

**How I scored.** Each project was rated on 12 sase features, with the five defining ones (git-based tracking, the prompt language, host-owned landing, one-turn agents, memory) plus multi-provider support counted double. That result was then discounted when the project isn't built for one developer, terminal-first, with work state in git. Without that discount, nearly every mature tool in this crowded category would score 6–9. I checked Paperclip and Gas Town/Gas City myself at today's commits. Helper agents gathered the evidence for 19 other repos, and I re-checked the claims behind the top scores. Conductor, Claude Code and Codex are scored from their web docs only. Expect about ±1 point of noise on any single score. The report has all 25 scores, the full feature matrix and the sources.

The report is at `202612/sase_similarity_paperclip_and_closer_peers__cld.md` in the research repo and is registered as `research:202612/sase_similarity_paperclip_and_closer_peers__cld.md` (`explicit:157f7b46bfd1e107d4753eef`). The research-repo commit has been declared; the host makes it after this turn ends.
