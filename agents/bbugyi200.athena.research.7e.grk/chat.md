# Chat History - ace-run (research.7e.grk)

- **TIMESTAMP:** 2026-12-20 15:06:22 EST
- **MODEL:** grok/grok-4.7
- **AGENT:** research.7e.grk
- **PROMPT:** `~/.sase/multi_prompts/202612/gh_sase_org__sase-multiprompt-261220_145132.md`

## Prompt

%id(grk, clan=research.7e)
%m:grok/grok-4.7@xhigh %q(1.5x, w=0.25)
#gh:gh_sase-org__sase 
You are researcher grk in a 4-researcher swarm.
The other researchers, `research.7e.cdx`, `research.7e.cld`, `research.7e.gem`, are independently investigating the same request and will write their own self-named reports ending in `__cdx.md` and `__cld.md` and `__gem.md`. Your report will end in `__grk.md`.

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

I'll research the `^cached-repo-open` task independently and write a `__grk` report in the research checkout. First I'll open the research repo and read the task plus the repo-access rules.

The Bob task is to finish the `tailnet-3a.4.1` epic and judge whether a cached repo open is worth it. I'll open the research checkout and pull the bead, decisions, and repo code next.

The epic is on-demand Git history sharing plus a clone-space floor, and phase 3 never landed. I'll read the plan, the unfinished phases, and the current sharing code.

The plan is a protected bare-store design with a 10 GiB floor, and admission never landed. I'll check the parent incident, the current clone paths, and what sase-core already decided.

The identity repair is already on sase-core master, and admission never landed. I'll write the critique against that state and the measured Apollo disk numbers.

The protected-store design is the right way to finish `^cached-repo-open`. Change three requirements, and recover admission through `tailnet-3a.5` instead of relaunching `tailnet-3a.4.1`.

The report is `202612/cached_repo_open_git_sharing__grk.md` in the research repo, registered as `research:202612/cached_repo_open_git_sharing__grk.md` (`file:explicit:2dbc2611ecc26778b42a1bf9`).

On 2026-12-20 a four-member research fan-out wrote about 35 GB in ten minutes while those workspaces were still claimed. The sweeper cannot reap claimed workspaces. Across Apollo, 76 `gh/` clones of 39 repositories held 28.4 GB (19.3 GB of that in `.git`). Research sidecars are the standing cost: 26.5 GB across 58 clones in the round-12 survey. `workspace.share_git_objects` only shares the primary checkout. Research clones use `--reference-if-able` and then `--dissociate`, so they still store a full history. GitHub opens are full clones.

Keep one protected bare store per repository under `~/.sase/git-object-stores/v1`, and let each workspace clone with `--reference` so refs, the index, and the worktree stay independent. Do not point alternates at anything under `sase/repos`. The sweeper deletes those trees. Rust policy for this is already on sase-core master, including the identity repair `de84c0a6`. SASE is still pinned to `50ef7144`. Admission never committed. Phases `.4`–`.11` are waiting, and a full `sase bead work` retry would kill them.

Adjustments to the approved plans:

1. Set Apollo's `workspace.repo_clone_min_free_bytes` to 20 GiB (`21474836480`), the sweeper pressure line. A 10 GiB floor sits on the critical-latch clear line, and the audit showed builds swinging free space between 5.3 and 10.7 GB. The upstream default stays 0.
2. Let GitHub sharing depend only on the store, the pin, and repair (phases 4–6). Research and linked borrowing stays in the epic and must not block `gh:` opens.
3. Reap a store only when it is idle at least seven days and the disk is under that floor. A healthy disk should keep the cache.

Land the floor first, pin `de84c0a6` or a later commit after its CI is green, then publish stores and wire GitHub opens. Leave `tailnet-2` open until an isolated before/after measurement shows one history per repository.
