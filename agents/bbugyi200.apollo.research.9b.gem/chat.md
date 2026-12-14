# Chat History - ace-run (research.9b.gem)

- **TIMESTAMP:** 2026-12-14 18:49:57 EST
- **MODEL:** agy/gemini-4-neon-xhigh
- **AGENT:** research.9b.gem
- **PROMPT:** `~/.sase/multi_prompts/202612/gh_sase_org__sase-multiprompt-261214_183216.md`

## Prompt

%id(gem, clan=research.9b)
%m:agy/gemini-4-neon-xhigh %q(1.5x, w=0.25)
#gh:gh_sase-org__sase 
You are researcher gem in a 5-researcher swarm.
The other researchers, `research.9b.cdx`, `research.9b.cld`, `research.9b.grk`, `research.9b.mus`, are independently investigating the same request and will write their own self-named reports ending in `__cdx.md` and `__cld.md` and `__grk.md` and `__mus.md`. Your report will end in `__gem.md`.

Conduct your research independently and form your own conclusions. Do NOT attempt to
locate, open, read, or otherwise consult the other researcher's report from this swarm,
even if it becomes available before you finish. Do not obtain that peer's findings
indirectly through its chat transcript, summaries, or requests to the peer. You may
independently use the same external sources, shared input material, and unrelated prior
research. You may check filenames or file existence to avoid overwriting your own
output, but do not inspect the peer's report contents. If you encounter its filename,
leave the report alone. The lead researcher will read every report and synthesize their
findings after you have all finished.

I want to work the ^fix-sase-tool-typ-runtime task in the ~/bob/sase.md file.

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

Research for `^fix-sase-tool-typ-runtime` is complete and saved to [sase_tool_typical_runtime_header_parity__gem.md](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_18/sase/repos/research/202612/sase_tool_typical_runtime_header_parity__gem.md).

### Artifact Registration
- **Artifact ID:** `explicit:a5b71f88a702f89d714de1e3` (`file:explicit:a5b71f88a702f89d714de1e3`)
- **Label:** `research:202612/sase_tool_typical_runtime_header_parity__gem.md`
- **Stored path:** [sase_tool_typical_runtime_header_parity__gem-fd8da40bd527.md](file:///home/bryan/.sase/artifacts/agents/gh_sase-org__sase/20261214183223/sase_tool_typical_runtime_header_parity__gem-fd8da40bd527.md)

### Key Findings & Recommendation
1. **Pure Python presentation bug — zero `sase-core` changes needed:** Rust already projects `typical_ms` onto both `ToolRunGlanceWire` and `ToolRunBriefWire` ([shared.rs](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_18/sase/repos/linked/sase-core/crates/sase_core/src/tool_run/projection/shared.rs#L953-L1024)), and Python already parses it onto both `ToolRunGlance` and `ToolRunBrief` ([tool_run_views.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_18/src/sase/core/tool_run_views.py#L172-L280)).
2. **Root cause:** The collapsed chip (`header_chip_for_node`) delegates to `header_chip_text()` in [view_vocabulary.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_18/src/sase/tool/view_vocabulary.py#L232-L290) (`⚒ check · test (scoped) 21/21 · 10m36s / typ 21m00s`), whereas the expanded `Tool runs:` field (`tool_runs_field_entries` in [header_chip.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_18/src/sase/ace/tui/tool_runs/header_chip.py#L352-L492)) hand-rolls `_live_progress()` and `_settled_fragment()` — reading `typical_ms` solely to switch the line color to amber (lines 413–419) while dropping `stage`, `elapsed`, and `typ` from the rendered text.
3. **Critique & justified adjustments:** Just appending `typ` in isolation is insufficient because typical runtime needs elapsed runtime as its denominator, and the same function harbors four sibling parity bugs:
   - Admission-queue `waiting` runs miss `run_waiting_ahead()` and turn red as `⚠ silent` after 60 s.
   - `tool_runs_field_entries()` omits the `summary.live` merge that `header_chip_for_node()` performs.
   - Settled entries in the expanded header drop `duration_ms`, `typical_ms`, and absolute `HH:MM` settle time.
   - Silent runs omit `current_stage.description` in both collapsed and expanded headers.
4. **Recommended solution (Option B):** Unify both header views on a single live-merge helper and shared state-body formatter in [view_vocabulary.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_18/src/sase/tool/view_vocabulary.py), render expanded `Tool runs:` with full live (`stage · k/n · elapsed / typ`) and settled (`verdict · duration (typ ...) · HH:MM`) parity plus dim `· <8hex><handoff>` tails and aligned per-label rows ([_agent_display_header_metadata_sections.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_18/src/sase/ace/tui/widgets/prompt_panel/_agent_display_header_metadata_sections.py#L202-L234)), and add expanded-header PNG snapshots to [test_ace_png_snapshots_tool_runs_header.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_18/tests/ace/tui/visual/test_ace_png_snapshots_tool_runs_header.py) (all 10 existing collapsed PNGs remain unchanged).
5. **Separate follow-up candidate:** Admin Center → Tools → Runs detail ([tool_runs_pane_render.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_18/src/sase/ace/tui/modals/tool_runs_pane_render.py#L176-L181)) calls `render_tool_run_block()` without `now_s` or live glance overlay, causing live runs there to lose stage, elapsed, waiting, and `typ` as well.
