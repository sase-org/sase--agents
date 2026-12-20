# Chat History - ace-run (research.7e.cld)

- **TIMESTAMP:** 2026-12-20 15:08:55 EST
- **MODEL:** claude/opus
- **AGENT:** research.7e.cld
- **PROMPT:** `~/.sase/multi_prompts/202612/gh_sase_org__sase-multiprompt-261220_145132.md`

## Prompt

%id(cld, clan=research.7e)
%m:claude/opus@xhigh %q(1.5x, w=0.25)
#gh:gh_sase-org__sase 
You are researcher cld in a 4-researcher swarm.
The other researchers, `research.7e.cdx`, `research.7e.grk`, `research.7e.gem`, are independently investigating the same request and will write their own self-named reports ending in `__cdx.md` and `__grk.md` and `__gem.md`. Your report will end in `__cld.md`.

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

I'm gathering context on the tailnet-3a.4.1 epic (plan, beads, phase status). Next I'll look at the current SASE code paths and what has already landed in sase-core and sase-github.

I'm now reading the SASE clone paths (`repo_open_external.py`, `_linked_repo_workspaces.py`, the git-objects helpers) to see what actually exists today versus what the epic plans to add.

The report is written and registered as an artifact. I'm now submitting the final declaration so the host commits the new research file.

I'd finish tailnet-3a.4.1 in a much smaller form. The free-space floor is worth landing, but the plan's way of sharing Git history creates its own maintenance burden. A simpler mechanism gives the same disk savings. The report is written and registered (`research:202612/cached_repo_open_mirror_hardlinks__cld.md`, artifact `explicit:731fbfd67c72641488cc7345`), and the host will commit it when this turn ends.

**What the measurements showed**
- **Two of the four clone types already share disk.** A `git clone` from a local path hardlinks the pack files (Git's compressed history) by default. On Athena, the linked `sase-core` clones share their pack files across about 28 workspaces. On Apollo, the 3.26 GB pack of `external/projects/sase` is shared with the primary checkout. The earlier "3.85 GB per copy" figure was most likely counting that shared file once per copy.
- **The real full copies come from two places:**
  - `gh:` clones, which download from GitHub.
  - The research sidecar, which uses `--dissociate` (about 680 MB per sase workspace).
- **Apollo has little duplication right now.** It holds 37 `gh:` clones (12.0 GB, 8.0 GB of it history), almost all distinct repos. The problem is bursts during research fan-outs.
- **Offline test of the alternative.** Three workspace clones made from a bare mirror took 14.8 MB on disk, versus about 31 MB as standalone clones. After I deleted the mirror, all three still passed `git fsck` with full offline history. A clone made the plan's way (pointing at a shared store) broke as soon as the store was deleted.

**My critique of the plan**
- **The free-space floor is the part that prevents a full disk.** Keep it; its Rust decision has already landed.
- **The sharing mechanism is the problem.** Having each workspace clone point at a protected shared store means a deleted or damaged store breaks every clone using it. Phases .4 (pins and reservations), .5 (repair) and .6 (retention) exist only to manage that risk. Hardlinked clones save the same bytes and depend on nothing. The shared copy becomes a cache you can delete at any time. Cargo uses this pattern for its git cache.
- **Phase .7 is mostly redundant.** Only the research sidecar needs fixing there.
- **The admission lock is heavier than it needs to be.** It serializes every new clone on the host while a floor is set, for limited extra safety.

**Current state: the epic has no runners.** The eight waiting phase agents and the land agent were killed from the ACE TUI at 14:44, so phases .3 through .11 have no owner. The recovery epic's phase tailnet-3a.5.3 still plans to "release" those agents. As written, it will wait on an epic nobody is working.

**Recommended path**
1. Let tailnet-3a.5.1 (store identity fix, now watching CI) and tailnet-3a.5.2 (the floor) finish. If 3a.5.2 hasn't started editing yet, simplify its lock first.
2. Replace phases .4–.8 with a smaller plan:
   - A per-host bare mirror cache that `gh:` opens and the research sidecar clone from with hardlinks.
   - Eviction that is always safe, because no clone depends on the mirror.
   - Deletion of the Rust policy code that would then have no caller.
3. Keep a slimmed Apollo rollout and the before/after measurement (.10/.11).
4. Re-scope tailnet-3a.5.3, and close .4–.8 as superseded.
5. Don't rerun `sase bead work tailnet-3a.4.1` until the orphan monitor (`^sase-bead-work-failure`) is fixed.

The report lists nine proposed requirement changes (ADJ-1 to ADJ-9) for you to accept or reject. It also covers the alternatives I ruled out, plus one you can still choose: a DigitalOcean volume at about $10/month per 100 GiB. That would complement the floor, not replace it.
