# Chat History - ace-run (research.7e.gem)

- **TIMESTAMP:** 2026-12-20 15:11:41 EST
- **MODEL:** agy/gemini-4-neon-xhigh
- **AGENT:** research.7e.gem
- **PROMPT:** `~/.sase/multi_prompts/202612/gh_sase_org__sase-multiprompt-261220_145132.md`

## Prompt

%id(gem, clan=research.7e)
%m:agy/gemini-4-neon-xhigh %q(1.5x, w=0.25)
#gh:gh_sase-org__sase 
You are researcher gem in a 4-researcher swarm.
The other researchers, `research.7e.cdx`, `research.7e.cld`, `research.7e.grk`, are independently investigating the same request and will write their own self-named reports ending in `__cdx.md` and `__cld.md` and `__grk.md`. Your report will end in `__gem.md`.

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
`__gem` suffix, i.e. `<stem>__gem.md` (double underscore before the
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

Completed independent research on `^cached-repo-open` (`tailnet-3a.4.1`) and saved the full report to [cached_repo_open_tailnet_3a_4_1_critique__gem.md](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_20/sase/repos/research/202612/cached_repo_open_tailnet_3a_4_1_critique__gem.md) (registered as durable snapshot `file:explicit:fae5fb04412dbe26f8365bb4`, label `research:202612/cached_repo_open_tailnet_3a_4_1_critique__gem.md`).

### Key Takeaways

- **Goal is justified; `tailnet-3a.4.1` as written is not.** Deduplicating `.git` history across concurrent `sase repo open` calls is worthwhile for both disk-burst safety (a 4-member research swarm wrote ~35 GB in 10 minutes on Apollo while workspaces were claimed) and latency/GitHub load (`sase repo open research` took 51 s on Athena solely because `_store_clone_remote.py` runs `--reference-if-able ... --dissociate` over 652 MiB). However, extending `objects/info/alternates` into ephemeral nested clones (`sase/repos/`) forces an over-engineered 11+5 phase architecture (pin files, cross-device reservation manifests, nested borrower repair/dissociation, a host-wide admission lock held across 10-minute network clones, ~2,200 LOC of local-I/O policy in `sase-core`, and 7-day un-evictable bare stores that actually *worsen* Apollo's steady-state disk use after one-off research bursts).
- **Audit of landed work (`^verify-tailnet-3a-4`):** Nothing shipped is broken (`sase` is still pinned at `50ef7144`, `plan.rs` schema v3 is untouched). Keep `sase-github` `v0.2.26` (`006c810`, optional `ws_external_git_source` hook); revert the unpinned `sase-core` commits (`8263c2a2` + `de84c0a6`), which also have an unreachable dead-code branch in `lender.rs` (`uses_protected_store()` short-circuits before `LENDER_REASON_SASE_REPOS`).
- **Empirical surprises:**
  1. `linked` and `external/projects` clones **already hardlink packfiles** on `ext4` (`st_nlink = 4–29` observed live on Athena); they only break sharing later because `gc.auto=0` / `maintenance.auto=false` is not set before `git fetch` and primaries rewrite their base pack on full GC.
  2. **56% of `sase--research`** (~820 MiB, including 697 MB across 655 `.png` files) is working tree, not `.git` (652 MiB), capping `.git`-only deduplication at ~44% for `research`.
  3. **`tailnet-3e`** currently causes `apollo-disk-sweep` v1.3.0 to restore 36 idle external clones (**16.2 GB**) because `sase repo list` drops the external repo row when the last copy moves to trash — fixing it is a high-ROI companion task.
- **Recommended solution:** Cancel `tailnet-3a.4.1` (and the sharing phases `.5.2`/`.5.3` of `tailnet-3a.5`, letting sweeper rollout `.5.5` finish), revert `8263c2a2`/`de84c0a6` in `sase-core`, keep `sase-github` `006c810`, prioritize `tailnet-3e`, and implement a **Hardlinked Bare Mirror Cache** (`~/.cache/sase/git-mirrors/v1`, `git clone --local` + `git repack --geometric=2`, `LOCK_EX` fetch / `LOCK_SH` clone, size-capped LRU + pressure eviction) plus a **lock-free `statvfs` free-space floor** and `gc.auto=0` on local clones as a focused **3-phase epic in `sase`** (~500–700 LOC) followed by a small Apollo `chezmoi` config update.
