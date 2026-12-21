# Chat History - ace-run (research.7h.cld)

- **TIMESTAMP:** 2026-12-21 11:16:04 EST
- **MODEL:** claude/opus
- **AGENT:** research.7h.cld
- **PROMPT:** `~/.sase/multi_prompts/202612/gh_sase_org__sase-multiprompt-261221_104716.md`

## Prompt

%id(cld, clan=research.7h)
%m:claude/opus@xhigh %q(1.5x, w=0.25)
#gh:gh_sase-org__sase 
You are researcher cld in a 4-researcher swarm.
The other researchers, `research.7h.cdx`, `research.7h.grk`, `research.7h.gem`, are independently investigating the same request and will write their own self-named reports ending in `__cdx.md` and `__grk.md` and `__gem.md`. Your report will end in `__cld.md`.

Conduct your research independently and form your own conclusions. Do NOT attempt to
locate, open, read, or otherwise consult the other researcher's report from this swarm,
even if it becomes available before you finish. Do not obtain that peer's findings
indirectly through its chat transcript, summaries, or requests to the peer. You may
independently use the same external sources, shared input material, and unrelated prior
research. You may check filenames or file existence to avoid overwriting your own
output, but do not inspect the peer's report contents. If you encounter its filename,
leave the report alone. The lead researcher will read every report and synthesize their
findings after you have all finished.

I want to work the ^fix-toobig-split task in the ~/bob/sase.md file.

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

Reading the task and locating the `toobig_split` routine config and its run history next.

Found the routine config in chezmoi; now hunting for the `bugyi_chop_toobig_split` script, which isn't on PATH — a possible root cause.

Digging into the routine's run history (state files under `~/.sase/axe/...`) to see what each scan proposed and what happened to those proposals.

Found the script's home (the external `bugyi-chops` repo); reading the `toobig_split` chop implementation now.

Current master has 56 files over 700 lines (0 over the 1000 hard limit). Next: measuring how that count grew over time, and how long each split agent takes.

Key early finding: the first split agent of the 5-file clan died on a provider weekly usage limit. Now tracing each clan member's actual runtime.

Root cause is taking shape: a failed clan member leaves every later member waiting forever. Reading the documented `%wait` failure semantics to confirm it's by design.

Same poison-chain pattern is recurring right now in today's 61-file clan (member 6 failed on an infra error; member 7 parked, then was killed). Checking current clan state.

Today's chain is also stalled after the user's 10:35 kill. Checking how the admission coordinator decides a predecessor has finished.

Confirmed the mechanism. Now estimating the normal inflow rate of oversized files from historical split commits, to size the fix.

Checking whether SASE already has a "wait for any terminal outcome" primitive the chop could use instead of a success-gated `%wait`.

Key insight: the user's manual kills can't unwedge the chain — each kill makes the killed waiter the next failed blocker. Checking the chop's git history to see when chaining was introduced.

Primary checkout is fresh, so scan staleness isn't a factor. Verifying the chain's processing order (I suspect it's alphabetical, not largest-first).

Confirmed: processing order is alphabetical by path, so a 964-line test file sits at position 47 behind 700-line src files. Checking existing beads for related prior work.

Found related beads: `sase-20m` (toobig-bg waiter blocked on a dismissed *completed* predecessor), `sase-20n`, and `sase-21y` (split leftovers break symvision). Reading them.

Also found `sase-1gn`: the chop's own toobig_split tests have been failing since October. Quick check on whether SASE auto-retries usage-limit failures on another provider.

Evidence is complete. Per project rules, checking the decisions roster for anything governing chop/wait design before I recommend.

No decision directly governs chop waits; `size-alias-effort-ladder` and `rust-core-required` are relevant context. Checking the glossary for "Clan Wave" in case it's an existing primitive for this.

One more check: whether the same success-gated-chain hazard has hit the other chained chop (`refresh_docs`, update → polish).

Research done. Writing the report now.

Report written and registered. Finishing through `/sase_final`.

The routine isn't broken by a recent change; a weakness it has had since July finally showed. The chop hasn't changed since September. Each scan sets the files up as one chain in which every split agent waits for the previous one to **succeed**, though the files don't depend on each other. One failure parks every agent after it forever. Those parked agents count as an active `toobig-` clan, so new scans are blocked too.

**What happened**
- **12-16:** the first agent of a 5-file chain hit Claude's weekly usage limit. None of the 5 files got split, and the routine was blocked for 5 days 6 hours (12-16 01:17 → 12-21 07:12).
- **During the stall:** files over 700 lines went from 5 to 61. Files over 1000 lines reached master several times, and one of those breaches blocked the 0.19.1 Master Gate (`sase-20m`, `sase-20n`).
- **Your four manual kills couldn't fix it.** A killed agent counts as a failed predecessor, so each kill just let the next agent start and park.
- **It's happening again today.** In the 61-file chain, 5 splits succeeded, then the 6th failed on an agent-index error and the 7th parked. Since your 10:35 kill, the 8th hasn't started. My best guess is that the process running the chain has been alive since 07:13 and can't read the index after today's sase-core bump, but I haven't confirmed that.
- **Smaller defects:** files are processed in alphabetical order, not by size, so a 964-line test file was 47th in line. The chop's own tests have been failing since October (`sase-1gn`). Today's splits also left symvision lint leftovers (`sase-21y`).

**Changes I'd make to the requirements:**
- One failure may stall the routine for at most one cycle.
- Files over 1000 lines go first.
- No job run should outlive one agent.
- A file that keeps failing gets a cooldown instead of blocking everything.
- Fixing the chop's tests is part of the work.
- The 700/850/1000 limits stay as they are.

**Recommendation**
1. **Now:** in the TUI, kill the `toobig-bh` clan container itself, not individual members. That cancels the remaining 54 launches. If the 07:13 coordinator process (pid 3451766) is still running afterwards, stop it.
2. **`bugyi-chops`:** remove the chain (`wait_on`) and propose only the largest file per scan, with a `max_proposals` setting defaulting to 1. Add a per-file retry cooldown of 2 tries per 24 hours, and make the admission check `> 700` to match `toobig`.
3. **`sase_athena.yml`:** change `run_every` from 60m to 10m, keep the `toobig-` guard, and rewrite the job descriptions.

No sase or sase-core changes are needed. Successful splits took about 28 minutes on average this morning (5 samples), so one at a time handles roughly 40 files a day. New oversized files arrive at about 5–11 a day, so today's backlog should clear in 1.5–2 days.

The report also lists four platform follow-ups for sase:
- Skip a waiting agent once its predecessor has failed, instead of parking it forever. `sase-20m` should be pointed at this cause.
- Make long-running coordinators survive index schema bumps.
- Make killing a waiter offer to cancel the rest of the chain.
- Check `refresh_docs`, whose update → polish pair can get stuck the same way.

I didn't file these as beads, so the four researchers in the swarm don't create duplicates; the lead can file them.

The report is at `202612/toobig_split_poison_chain__cld.md` in the research repo and is registered as artifact `explicit:323b179df4ef8d8572939c4b`. The commit is declared and will land after this turn ends.
