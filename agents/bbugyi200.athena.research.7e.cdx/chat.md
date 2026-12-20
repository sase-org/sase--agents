# Chat History - ace-run (research.7e.cdx)

- **TIMESTAMP:** 2026-12-20 15:06:47 EST
- **MODEL:** codex/gpt-6.3-astra
- **AGENT:** research.7e.cdx
- **PROMPT:** `~/.sase/multi_prompts/202612/gh_sase_org__sase-multiprompt-261220_145132.md`

## Prompt

%id(cdx, clan=research.7e)
%m:codex/gpt-6.3-astra@xhigh %q(1.5x, w=0.25)
#gh:gh_sase-org__sase 
You are researcher cdx in a 4-researcher swarm.
The other researchers, `research.7e.cld`, `research.7e.grk`, `research.7e.gem`, are independently investigating the same request and will write their own self-named reports ending in `__cld.md` and `__grk.md` and `__gem.md`. Your report will end in `__cdx.md`.

Conduct your research independently and form your own conclusions. Do NOT attempt to
locate, open, read, or otherwise consult the other researcher's report from this swarm,
even if it becomes available before you finish. Do not obtain that peer's findings
indirectly through its chat transcript, summaries, or requests to the peer. You may
independently use the same external sources, shared input material, and unrelated prior
research. You may check filenames or file existence to avoid overwriting your own
output, but do not inspect the peer's report contents. If you encounter its filename,
leave the report alone. The lead researcher will read every report and synthesize their
findings after you have all finished.

I want to work the ^cached-repo-open task in the ~/bob/sase.md file.

Can you do some research with the goal of helping me decide the best way to implement
this? Also, critique this plan in general. Is this a good idea? Would you take a
different approach? Make any adjustments to the requirements that you think are
justified but clearly call these out. End your analysis with a recommended solution. 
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

I’ll use the SASE repository, memory, and Bob reference skills to open the research checkout, read `^cached-repo-open`, and trace the current implementation. I’ll write and register an independent `__cdx.md` report, then use the SASE final skill to close the turn.

The Bob task points to `tailnet-3a.4.1` and explicitly asks whether the work is justified. I’ll check what that bead proposed, what landed, and which costs still show up in `sase repo open`. I used the Bob query skill for the task lookup.

The approved plan combines a 10 GiB free-space check with shared Git history. In this checkout, the research worktree uses about 793 MB and Git objects use about 681 MB. I’ll test how much space sharing can save and whether a simpler design can keep each checkout recoverable.

I found that ordinary local clones already share most object bytes through hardlinks in the linked and registered checkouts I inspected. The research clone shares none. I’ll compare Git’s hardlink and alternate mechanisms on disposable fixtures, including what happens when the cache disappears.

In the four-checkout test, hardlinks and persistent alternates each used one history pack. After I deleted the disposable cache, all four hardlinked checkouts passed Git’s connectivity check and all four alternate-based checkouts failed. I also found that updating a cache in place can expose a commit the remote no longer advertises. I’ll account for that in the design.

I confirmed two details that affect rollout. Both external-repo checks accepted an empty directory inside a parent Git checkout, and the installed Rust binding exposed admission logic that the workspace virtual environment lacked. I’ll include both as verification steps and distinguish the existing recovery work from my proposed changes.

I’ve drafted the incident analysis and implementation map. The report separates the 10 GiB admission check, which can ship independently, from the cache experiment. It also identifies which proposed repair and retention work could be dropped if the hardlink approach passes on Apollo.

The report is drafted. I’ll check the figures and links, create the Markdown file with exclusive-write protection, and register the exact saved path as a durable snapshot.

The report was created and registered as `file:explicit:12cc27c118ac893eca74e4f5`. I’m checking the stored metadata and confirming that the source remains in the research checkout.

Completed the independent [research report](./sase/repos/research/202612/cached_repo_open_on_apollo__cdx.md) and verified its durable snapshot.

**Recommendation:** Finish the 10 GiB free-space guard first. Then pilot disposable Git caches using hardlinks before committing to persistent alternates.

In four-checkout experiments, hardlinks saved 50–74% of allocated space and kept every checkout usable after cache deletion. These tests ran on Athena. Apollo still needs a matched benchmark.

The report critiques the existing epic, identifies reusable work, and explicitly calls out proposed requirement changes.

**Snapshot:** `file:explicit:12cc27c118ac893eca74e4f5`
