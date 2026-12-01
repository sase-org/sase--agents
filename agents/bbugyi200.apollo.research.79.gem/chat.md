# Chat History - ace-run (research.79.gem)

- **TIMESTAMP:** 2026-12-01 18:16:44 EST
- **MODEL:** agy/gemini-4-neon-xhigh
- **AGENT:** research.79.gem
- **PROMPT:** `~/.sase/multi_prompts/202612/gh_sase_org__sase-multiprompt-261201_175750.md`

## Prompt

%id(gem, clan=research.79)
%m:agy/gemini-4-neon-xhigh %q(1.5x, w=0.25)
#gh:gh_sase-org__sase 
You are researcher gem in a 5-researcher swarm.
The other researchers, `research.79.cdx`, `research.79.cld`, `research.79.grk`, `research.79.mus`, are independently investigating the same request and will write their own self-named reports ending in `__cdx.md` and `__cld.md` and `__grk.md` and `__mus.md`. Your report will end in `__gem.md`.

Conduct your research independently and form your own conclusions. Do NOT attempt to
locate, open, read, or otherwise consult the other researcher's report from this swarm,
even if it becomes available before you finish. Do not obtain that peer's findings
indirectly through its chat transcript, summaries, or requests to the peer. You may
independently use the same external sources, shared input material, and unrelated prior
research. You may check filenames or file existence to avoid overwriting your own
output, but do not inspect the peer's report contents. If you encounter its filename,
leave the report alone. The lead researcher will read every report and synthesize their
findings after you have all finished.

I would like to start showing the model of the agent that is running that corresponds
with each row in the capacity panel.

- See the ~/tmp/screencasts/20261201_175454.mp4 screencast for context.
- I want you to lead the design on this one. Make sure you design this feature so it is intuitive, reliable, and (last but not least) beautiful!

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

Research and design analysis are complete and written to [capacity_panel_agent_model_display__gem.md](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_16/sase/repos/research/202612/capacity_panel_agent_model_display__gem.md), registered as durable artifact `explicit:c37cd3a6a2f5a51c1cff49e5` (stored snapshot: [capacity_panel_agent_model_display__gem-6fde249e9fbf.md](file:///home/bryan/.sase/artifacts/agents/gh_sase-org__sase/20261201175754/capacity_panel_agent_model_display__gem-6fde249e9fbf.md), label `research:202612/capacity_panel_agent_model_display__gem.md`).

### Key Takeaways & Critique

- **Strong yes on the feature — with zero extra I/O:** The Rust `capacity_only=True` scan (`sase-core/crates/sase_core/src/agent_scan/scanner.rs`) already hydrates full `AgentMetaWire` (`model`, `llm_provider`, `reasoning_effort`, `model_alias`) and `RunningMarkerWire` for every retained record; `_record_inputs()` in [\_machine_capacity.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_16/src/sase/core/runner_slots/_machine_capacity.py) currently drops them.
- **Critical adjustments to the literal requirements:**
  1. **Never display inherited parent models on non-LLM turns (`verify monitor`, `wait monitor`, `gate`).** Those turns copy parent `model`/`llm_provider`/`reasoning_effort` into `agent_meta.json` solely for future follow-up inheritance (which `sase_core::agent_models::summarize_agent_models` explicitly filters out). Showing `agent_meta.model` blindly would falsely render `sase-1w8.2--mon` from the screencast as an active LLM.
  2. **Fix the latent `%q(w=0)` kind bug.** `_holding_kind()` in [\_capacity_view_rows.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_16/src/sase/core/runner_slots/_capacity_view_rows.py) labels any `explicit_zero` claim `"wait monitor"` even for user `%q(w=0)` LLM workers; gating non-LLM suppression on `turn_kind`/`turn_role` (and checking `turn_kind == "monitor"` before `"wait monitor"`) avoids misclassifying them.
  3. **Unify `kind` + `model` into one `Model / Role` column with data-driven clamped widths.** Adding a 6th column crushes `note` to ~5 cells at 120×40; replacing the repetitive cyan `worker`/`waiter` labels with `<emoji> <model>[@<effort>]` for LLM turns and `⚙ verify monitor` / `⚙ wait monitor` / `⋔ gate` for non-LLM turns (moving rare `parallel` into `note`) actually *gives more width* to `QUEUED` blockers and `rider` notes.
  4. **Expand scope beyond charged rows:** Show recessive/planned models on `QUEUED` rows, active models on `RUNNING AT ZERO WEIGHT` LLM workers/riders, full untruncated `PROVIDER(model) @ effort ← @alias` in the 3-line detail strip at all widths, compact `<emoji> <model>` on narrow `<88`-cell panes (never using lossy `short_model_name()`), plus consistent `MODEL` support in `sase agent load`, `sase agent load -j` / `y copy JSON`, and the `cap` chip hover tooltip.
  5. **Keep the top capacity gauge dedicated to capacity pressure + selection highlight** (do not rainbow-color segments by provider), and **fix selection-bar contrast** by giving `#capacity-inspector-options > .option-list--option-highlighted` a translucent `$primary 25%` tint (matching `#agents-list`) with dark/light-theme-aware provider foregrounds.

### Recommended Solution

Carry normalized recorded model fields (`model`, `llm_provider`, `reasoning_effort`, `model_alias`, with `running.json` fallback and `sase_core::agent_models::recorded_identity` normalization rules — never re-resolving aliases on render) on `MachineCapacityRecordInputs` → `MachineCapacityView` (keeping `sase_core::runner_capacity`'s `#[serde(deny_unknown_fields)]` admission wire pure until a non-Python frontend needs the inspector), render them through a shared Textual-free formatter in the unified `Model / Role` column and 3-line detail strip, and propagate the same fields cleanly to `sase agent load`, `-j` / `y copy JSON`, and `AgentLoadIndicator` tooltips.
