# Chat History - ace-run (research.7h.final)

- **TIMESTAMP:** 2026-12-21 11:33:43 EST
- **MODEL:** agy/gemini-4-carbon-high
- **AGENT:** research.7h.final
- **PROMPT:** `~/.sase/multi_prompts/202612/gh_sase_org__sase-multiprompt-261221_104716.md`

## Prompt

%clan(research.7h, tribe=research, summary=[[[bold]RESEARCH PROMPT:[/bold] I want to work the ^fix-toobig-split task in the ~/bob/sase.md file.

Can you do some research with the goal of helping me decide the best way to implement
this? Also, critique this plan in general. Is this a good idea? Would you take a
different approach? Make any adjustments to the requirements that you think are
justified but clearly call these out. End your analysis with a recommended solution.]]) %id:research.7h.final %m:@xxlarge
%wait:research.7h.cdx %wait:research.7h.cld %wait:research.7h.grk %wait:research.7h.gem %q(1.5x, w=0.25)
#gh:gh_sase-org__sase 
You are the lead researcher: 4 independent researchers have reported on the request
below, and you will add your own research and merge every perspective into one
consolidated report.

SASE derives your plan's links from the artifacts you read this turn; use
`sase artifact read` for context you actually used.

Research request:

I want to work the ^fix-toobig-split task in the ~/bob/sase.md file.

Can you do some research with the goal of helping me decide the best way to implement
this? Also, critique this plan in general. Is this a good idea? Would you take a
different approach? Make any adjustments to the requirements that you think are
justified but clearly call these out. End your analysis with a recommended solution.

A planning agent, `research.7h.plan`, will turn your report into an implementation
plan, so state your verdict (build, don't build, or not yet) plainly and give every
open question a recommended default.

When you author or carry over Mermaid diagrams, load `/mermaid_diagrams` before
drafting, even when no image or diagrams companion runs. The skill has the shared
figure-selection, styling, and PDF-render review rules. If the provider skill is not
deployed, verify the edited plugin's guide with `sase macro show skill/mermaid_diagrams --format raw` (or
`sase macro show /mermaid_diagrams --format raw`) and use the form this host supports.
This guidance does not enable a companion diagrams agent.

The researchers' registered reports:

{% for a in wait.artifacts if a.kind == "markdown" and a.label and a.label.startswith("research:") %}
- wait_name={{ a.wait_name }} label={{ a.label }} source_path={{ a.source_path }} path={{ a.path }} ref={{ a.ref }}
{% endfor %}

Month directory (create it if missing):

First run `sase repo open research -r "Write the swarm research reports"` and use
the path it prints as `<research checkout>`. The month directory is
`<research checkout>/202612`; create it if missing.

Steps:

1. From the registered reports above, identify exactly one report per expected suffix
   in cdx, cld, grk, gem, belonging to this
   dispatch's `research.7h.cdx`, `research.7h.cld`, `research.7h.grk`, `research.7h.gem` dependencies, matching by `wait_name` and the canonical research
   label's existing `__<suffix>.md` suffix. Never reassign suffixes from list order.
   Read each report through its canonical research reference (or the `ref` field's
   `file:<id>` reference if the original has
   moved) using `sase artifact read`. Do not read predecessor chat transcripts. If the
   records above do not identify exactly one report per expected suffix, stop and report
   the missing or ambiguous input instead of guessing.
2. Research the request yourself, prioritizing gaps, weak evidence, and disagreements
   between the reports.
3. Pick a descriptive stem `<name>` that collides with nothing in the month directory
   (do NOT end the name with `_consolidated` or `_<YYYYmmdd>` or anything similar unless
   it relates to the research topic), create `<month-dir>/<name>/`, and move each report
   inside it as `<name>__<suffix>.md`, preserving its existing suffix. Each report's
   `source_path` is provenance for where it lives in your own opened research checkout;
   resolve its canonical repo-relative path there before moving it. Never modify the
   other agents' checkouts or the stored snapshot recorded at `ref` — only the copy in
   your own checkout moves. Preserve every file and never overwrite: on any collision,
   pick a different stem first.
4. Write the consolidated report to `<name>/<name>__final.md`: merge the strongest findings
   from every report above and your own research, resolve conflicts, cut duplication,
   and add missing critical context without unnecessary length.

   Do not create `<name>/<name>.md`, not even as a placeholder, because the linker
   agent `research.7h.linker` publishes it from your report.

5. After the write succeeds, register the consolidated report as a durable snapshot so
   the linker agent `research.7h.linker` and planning
   agent `research.7h.plan` can find it:

   sase artifact create -p "<absolute-report-path>" -l "research:<repo-relative-report-path>"

   Use the consolidated report's actual absolute path and its path relative to the
   research repo root, for example `research:202609/<name>/<name>__final.md`. Register
   only the consolidated report, and do not pass `--move`. If registration fails,
   report that failure; do not report the task as fully complete.

Final layout:

```text
<month-dir>/<name>/
├── <name>__cdx.md
├── <name>__cld.md
├── <name>__grk.md
├── <name>__gem.md
└── <name>__final.md
```

## Response

Consolidated the four swarm reports (`cdx`, `cld`, `grk`, `gem`) and lead codebase verification into [toobig_split_stall_and_queue_redesign__final.md](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_15/sase/repos/research/202612/toobig_split_stall_and_queue_redesign/toobig_split_stall_and_queue_redesign__final.md) and registered it as durable snapshot `file:explicit:ad04de8ad472496cb5e7ff0d` (`research:202612/toobig_split_stall_and_queue_redesign/toobig_split_stall_and_queue_redesign__final.md`).

### Verdict: **BUILD**

Keep `toobig_split` as an automated scheduled job launching `%auto #split_file:<path>` agents (leaving `toobig` out of `just check` and `just check-full`), and implement the fix across **two coordinated deliverables** plus a **one-time cancellation** of today's wedged `toobig-bh` batch:

1. **Why it stalled (two interacting SASE platform bugs + queue chaining):**
   - **Dual-wait poison chain (`toobig-bg`, 126h lockout):** Since `40490f4b33` (`require_settled_waits=True`), the coordinator advances once a predecessor finishes in *any* terminal state, while [_chop_typed_admission_dispatch.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_15/src/sase/axe/_chop_typed_admission_dispatch.py#L100-L116) still re-injects runtime `%wait:<predecessor>`, which only unblocks on `completed`. One quota failure (`Dec 16 01:19`) parked `unit-2` in `WAITING`; four manual dismissals each turned the killed waiter into the next failed blocker, keeping `inhibit_if` armed for 5 days (`5 → 61` oversized files, `>1,000` violations hitting `master` and blocking `0.19.1` Master Gate `sase-20n`).
   - **Stale detached coordinator spin on `newer_schema` (`toobig-bh`, `PID 3451766`):** [launch_admission_coordinator.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_15/src/sase/agent/launch_admission_coordinator.py#L75-L83) never consults [code_swap_epoch.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_15/src/sase/core/code_swap_epoch.py#L130-L143), and [launch_producer_settlement.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_15/src/sase/agent/launch_producer_settlement.py#L124-L126) silently catches `IndexLookupUnavailable(availability="newer_schema")` and returns `None` every second forever with `0` bytes logged to `coordinator.log` and `0` visible `toobig` rows in the TUI Agents tab.

2. **Key researcher conflicts resolved:**
   - **`wait_on` contract (`gem` vs. `cdx`/`cld`):** Do **not** strip `%wait` unconditionally for all local typed `wait_on` edges (`gem`), because [run_agent_runner_launch.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_15/src/sase/axe/run_agent_runner_launch.py#L376-L383) uses `%wait` to pass `wait_context` and `sase_var` namespaces for true pipeline dependencies. Instead, fail fast (`dependency_failed` skip) in AXE typed admission when a `wait_on` predecessor settled unsuccessfully (`sase-20m`), fix mid-sentence `%wait:` splicing after inline `#gh:` tags, and remove `wait_on` from `toobig_split`.
   - **Queue shape (`cld` vs. `cdx`/`gem`/`grk`):** Adopt **`max_proposals: 1`** + **`run_every: 10m`** + **`(path, sha256)` cooldown** (2 proposals per 24h, fallback if all cooled) + **worst-first sorting** `(severity_rank, tree_rank, -line_count, path)` in [toobig_split.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_15/sase/repos/external/gh/bbugyi200/bugyi-chops/src/bugyi_chops/toobig_split.py#L517-L561) and [sase_athena.yml](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_15/sase/repos/linked/chezmoi/home/dot_config/sase/sase_athena.yml#L41-L61). Because inhibited ticks do not advance `last_run` ([_lumberjack_chop.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_15/src/sase/axe/_lumberjack_chop.py#L70-L81)) and `inhibit_if` checks `list_running_agents()` only ([chop_policy_snapshots.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_15/src/sase/axe/chop_policy_snapshots.py#L293-L310)), this matches ~40–45 splits/day with zero detached coordinator process, `<60s` idle gap after normal splits, and a single-cycle blast radius on failure. Prefix bare `%wait\n` before `%if::` only when `max_proposals > 1` is explicitly configured.
   - **Thresholds & split hygiene:** Keep the `700` floor default (configurable via `vars.min_floor`, strict `> floor` in `%if`), repair the four broken `bugyi-chops` tests (`sase-1gn`), and harden [split_file.md](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_15/src/sase/macros/split_file.md#L1-L21) so test-only module helpers stay `_`-prefixed and `sase-bob` is opened before `just _lint-symvision` (preventing `sase-21y` Master Gate breakages).

### Consolidated Report Directory Layout

- [toobig_split_stall_and_queue_redesign__cdx.md](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_15/sase/repos/research/202612/toobig_split_stall_and_queue_redesign/toobig_split_stall_and_queue_redesign__cdx.md)
- [toobig_split_stall_and_queue_redesign__cld.md](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_15/sase/repos/research/202612/toobig_split_stall_and_queue_redesign/toobig_split_stall_and_queue_redesign__cld.md)
- [toobig_split_stall_and_queue_redesign__grk.md](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_15/sase/repos/research/202612/toobig_split_stall_and_queue_redesign/toobig_split_stall_and_queue_redesign__grk.md)
- [toobig_split_stall_and_queue_redesign__gem.md](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_15/sase/repos/research/202612/toobig_split_stall_and_queue_redesign/toobig_split_stall_and_queue_redesign__gem.md)
- [toobig_split_stall_and_queue_redesign__final.md](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_15/sase/repos/research/202612/toobig_split_stall_and_queue_redesign/toobig_split_stall_and_queue_redesign__final.md) (`file:explicit:ad04de8ad472496cb5e7ff0d`)
