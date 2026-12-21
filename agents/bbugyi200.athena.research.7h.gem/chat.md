# Chat History - ace-run (research.7h.gem)

- **TIMESTAMP:** 2026-12-21 11:04:04 EST
- **MODEL:** agy/gemini-4-neon-xhigh
- **AGENT:** research.7h.gem
- **PROMPT:** `~/.sase/multi_prompts/202612/gh_sase_org__sase-multiprompt-261221_104716.md`

## Prompt

%id(gem, clan=research.7h)
%m:agy/gemini-4-neon-xhigh %q(1.5x, w=0.25)
#gh:gh_sase-org__sase 
You are researcher gem in a 4-researcher swarm.
The other researchers, `research.7h.cdx`, `research.7h.cld`, `research.7h.grk`, are independently investigating the same request and will write their own self-named reports ending in `__cdx.md` and `__cld.md` and `__grk.md`. Your report will end in `__gem.md`.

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

I completed the independent investigation for `^fix-toobig-split` and wrote the full report to [fix_toobig_split_root_causes_and_design__gem.md](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_25/sase/repos/research/202612/fix_toobig_split_root_causes_and_design__gem.md), registered as durable artifact `file:explicit:fb6e66c274693637cc6065b7` (`research:202612/fix_toobig_split_root_causes_and_design__gem.md`).

### Headline Findings

1. **Primary Root Cause #1 — Legacy `%wait` Re-Injection After Settlement ([_chop_typed_admission_dispatch.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_25/src/sase/axe/_chop_typed_admission_dispatch.py#L100-L110)):** Commit `40490f4b33` (Dec 12) moved same-plan waits to settle before dispatch (`require_settled_waits=True`), and ordinary typed launches already strip `%wait`, but AXE typed chop dispatch still unconditionally re-injects `%wait:<predecessor>`. Whenever one member fails or is dismissed, the next member launches with `%wait:<failed-or-dismissed-agent>` and deadlocks forever in `WAITING`; dismissing it triggers the same deadlock for the following member—cascading across the entire clan (`toobig-bg` was locked out for **5 full days**, Dec 16–21, skipping 1,413+ ticks while the backlog grew from 5 to 61 files; `toobig-bh` hit the same cascade at `unit-6` → `unit-7` today). It also splices `%wait` mid-sentence after inline `#gh:` tags and runs unnecessary `resolve_wait_chat_paths()` lookups (which crashed `unit-6`).
2. **Primary Root Cause #2 — Detached Coordinator Ignores Code Swaps & Silently Spins on `newer_schema` ([launch_admission_coordinator.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_25/src/sase/agent/launch_admission_coordinator.py), [launch_producer_settlement.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_25/src/sase/agent/launch_producer_settlement.py#L106-L138)):** Unlike AXE routines, `launch_admission_coordinator` never uses `long_lived_swap_guard()` ([code_swap_epoch.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_25/src/sase/core/code_swap_epoch.py)). Right now on `athena`, PID `3451766` still maps the deleted pre-upgrade `sase_core_rs.abi3.so`, hits `AgentNamedLookupUnavailable(availability=newer_schema; schema_version=40)` every second, and silently swallows it as `None`—freezing the remaining 54 `toobig-bh` units with 0 bytes in `coordinator.log` and 0 visible rows in the Agents tab.
3. **Secondary Bugs Found:** `<defunct>` zombie child accumulation under long-lived coordinators (6 live on PID `3451766` from single-fork `spawn_prepared_detached_process`), garbled `202026-...` `artifacts_timestamp` in [_chop_batch_recovery_resume_ordinary_history.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_25/src/sase/axe/_chop_batch_recovery_resume_ordinary_history.py#L83-L94), and no CLI/TUI escape hatch to inspect or cancel an open pending typed batch once its active member is dismissed.
4. **Critique & Recommended Requirement Adjustments:**
   - Fix SASE's shared typed-admission layer first (both P0 bugs affect all typed chops and LaunchApproval multi-unit batches, not just `toobig_split`).
   - In `bbugyi200/bugyi-chops` ([toobig_split.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_25/sase/repos/external/gh/bbugyi200/bugyi-chops/src/bugyi_chops/toobig_split.py#L546)): sort emitted proposals **worst-first** (not alphabetical), bound clans to **`max_files: 5`** so fresh scans run every ~1.5–2.5 hours instead of freezing 61 files for ~28 hours, and add optional git-blob-SHA failure demotion (avoiding stateless `max_files=1` poison-pill retry loops).
   - Keep sequential execution (`concurrency=1`, which easily held steady-state at 0–7 files before Dec 16), and decide explicitly whether to keep the 700-line trigger for `tests/` (currently 39 of 56 files are 700–850 FYIs and 64% are tests) or raise `tests/` to 850.
