# Chat History - ace-run (research.9w.grk)

- **TIMESTAMP:** 2026-12-20 11:46:57 EST
- **MODEL:** grok/grok-4.7
- **AGENT:** research.9w.grk
- **PROMPT:** `~/.sase/multi_prompts/202612/gh_sase_org__sase-multiprompt-261220_111942.md`

## Prompt

%id(grk, clan=research.9w)
%m:grok/grok-4.7@xhigh %q(1.5x, w=0.25)
#gh:gh_sase-org__sase 
You are researcher grk in a 4-researcher swarm.
The other researchers, `research.9w.cdx`, `research.9w.cld`, `research.9w.gem`, are independently investigating the same request and will write their own self-named reports ending in `__cdx.md` and `__cld.md` and `__gem.md`. Your report will end in `__grk.md`.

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
`__grk` suffix, i.e. `<stem>__grk.md` (double underscore before the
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

I'll compare SASE with Paperclip and look for closer projects, starting by opening the research repo and reading the skills that govern that checkout and the report.

Paperclip is a control-plane cousin, not the nearest match. Gas Town and two personal workbenches sit closer. I’ll write that up with the scoring rubric and the source limits.

Paperclip scores **6 out of 10**. It is the same kind of tool at the first cut — a control plane over coding-agent CLIs you already run — and a different product after that. Paperclip runs a company (org chart, heartbeats, dollar budgets, a web board). SASE is one developer landing engineering work (numbered workspace clones, a terminal UI, beads, and host-owned commits).

Closer than Paperclip:

| Score | Project | Why it ranks there |
| ---: | --- | --- |
| 8 | Gas Town (`gastownhall/gastown`) | Beads, git worktrees, a coordinator, a capacity scheduler, and a merge queue. |
| 8 | Orchestrator (`OrchestratorInc/agent-orchestrator`) | One operator, one worktree and pull request per worker, CI and review routed back to that worker. |
| 7 | Orca (`stablyai/orca`) | A personal fleet of the same CLIs, a worktree per task, and an agents feed. Held at 7 because the checkout failed for disk space. |
| 7 | CLI Agent Orchestrator (`awslabs/cli-agent-orchestrator`) | A local supervisor with skills, memory, and scheduled flows. Git isolation is not the default. |

Multica, OpenAI Symphony, Claude Squad, and Vibe Kanban tie Paperclip at **6**, for different reasons. Nothing in the survey scores 9 or 10.

The report is `202612/sase_vs_paperclip_similarity__grk.md` in the research repo. Registered as artifact `file:explicit:68f0964b2add8abae9724f42`. The source file stayed in the research repo.
