# Chat History - ace-run (research.9w.cdx)

- **TIMESTAMP:** 2026-12-20 11:35:57 EST
- **MODEL:** codex/gpt-6.3-astra
- **AGENT:** research.9w.cdx
- **PROMPT:** `~/.sase/multi_prompts/202612/gh_sase_org__sase-multiprompt-261220_111942.md`

## Prompt

%id(cdx, clan=research.9w)
%m:codex/gpt-6.3-astra@xhigh %q(1.5x, w=0.25)
#gh:gh_sase-org__sase 
You are researcher cdx in a 4-researcher swarm.
The other researchers, `research.9w.cld`, `research.9w.grk`, `research.9w.gem`, are independently investigating the same request and will write their own self-named reports ending in `__cld.md` and `__grk.md` and `__gem.md`. Your report will end in `__cdx.md`.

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
`__cdx` suffix, i.e. `<stem>__cdx.md` (double underscore before the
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

I’ll use the SASE repository, memory, artifact, and finalization skills to open the research checkout, compare the projects against SASE’s documented behavior, and register my independent report.

Paperclip supports per-issue Git worktrees, but its docs say isolation requires both an instance setting and project opt-in. I’ll distinguish what each project does by default from what it can do with configuration, especially around review and who commits the work.

I found several closer matches for day-to-day engineering. Shep follows features through CI and pull requests, Ordewell runs dependency plans across agents, and Gas Town has a persistent work queue. I’ll check how each handles evidence and handoffs before assigning scores.

Source checks turned up two differences that affect the ranking. Shep delegates its commit and PR steps to an agent, while SASE’s host verifies completion. Bernstein’s workflow runner can release dependent steps as soon as an agent starts, before its result is verified. I’ll make those limits explicit in the report.

I found a qualification to Paperclip’s setup guide. Its source also supports an instance-wide isolation default for projects without their own policy. Both isolation settings ship off. I’ll show how turning them on changes the score so you can judge Paperclip in the setup you’d actually use.

The comparison now covers 13 projects. Kraft leads overall, while Ordewell is the closest match for host-controlled Git integration. I’m checking the score totals and source links before saving the report and registering its snapshot.

The report is saved and the durable snapshot registered successfully. All 13 scores add up, and I checked 68 pinned repository links against the local revisions. I’ll verify the snapshot against the report before finalizing.

Completed the independent research report comparing SASE with 13 agent orchestration projects.

**Paperclip scores 6.5/10**, rising to **7.5/10** with [isolated execution workspaces](https://docs.paperclip.ing/experimental/isolated-workspaces/) enabled.

The closest matches were:

| Project | Similarity |
|---|---:|
| [Kraft](https://kraft-sdlc.dev/how-it-works) | 9/10 |
| [Ordewell](https://ordewell.ai/docs) | 8.5/10 |
| [Shep](https://shep.bot/) | 8.5/10 |
| [Gas City with Gastown](https://docs.gascity.com/getting-started/coming-from-gastown) | 8.5/10 |
| [Bernstein](https://docs.bernstein.run/en/stable/) | 8/10 |
| [Gas Town](https://github.com/steveyegge/gastown) | 8/10 |

The scores reflect documented workflows and source-code inspection, without hands-on benchmarking.

**[Full research report](sase/repos/research/202612/sase-paperclip-engineering-orchestrators__cdx.md)**

The durable snapshot was registered and verified successfully.

- Artifact ID — `file:explicit:4d9d7de548527b2c41f392da`
- [Stored snapshot](/home/bryan/.sase/artifacts/agents/gh_sase-org__sase/20261220111942/sase-paperclip-engineering-orchestrators__cdx-412c85f56675.md)
