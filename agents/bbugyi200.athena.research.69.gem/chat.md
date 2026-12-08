# Chat History - ace-run (research.69.gem)

- **TIMESTAMP:** 2026-12-08 14:07:13 EST
- **MODEL:** agy/gemini-4-neon-xhigh
- **AGENT:** research.69.gem
- **PROMPT:** `~/.sase/multi_prompts/202612/gh_sase_org__sase-multiprompt-261208_134921.md`

## Prompt

%id(gem, clan=research.69)
%m:agy/gemini-4-neon-xhigh %q(1.5x, w=0.25)
#gh:gh_sase-org__sase 
You are researcher gem in a 5-researcher swarm.
The other researchers, `research.69.cdx`, `research.69.cld`, `research.69.grk`, `research.69.mus`, are independently investigating the same request and will write their own self-named reports ending in `__cdx.md` and `__cld.md` and `__grk.md` and `__mus.md`. Your report will end in `__gem.md`.

Conduct your research independently and form your own conclusions. Do NOT attempt to
locate, open, read, or otherwise consult the other researcher's report from this swarm,
even if it becomes available before you finish. Do not obtain that peer's findings
indirectly through its chat transcript, summaries, or requests to the peer. You may
independently use the same external sources, shared input material, and unrelated prior
research. You may check filenames or file existence to avoid overwriting your own
output, but do not inspect the peer's report contents. If you encounter its filename,
leave the report alone. The lead researcher will read every report and synthesize their
findings after you have all finished.

I want to complete the work associated with the ^improve-research task in the
~/bob/sase.md file.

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

Research for `^improve-research` is complete, verified, registered as an artifact, and declared for host commit.

- **Report:** [improve_research_swarm_plan_weight_and_linker_waits__gem.md](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_18/sase/repos/research/202612/improve_research_swarm_plan_weight_and_linker_waits__gem.md) (SHA-256 `dbfd08ce636d20e453a5c9548f3a643b4a3793b26f798952839589d723bca646`)
- **Registered artifact:** `research:202612/improve_research_swarm_plan_weight_and_linker_waits__gem.md` (`file:explicit:fcd41e6906dca6c11d505eee`)
- **Final declaration:** Accepted (`commit` on `sdd:research`).

### Key Conclusions & Recommended Design

**Overall verdict:** Both requirements are sound and worth implementing, subject to four explicit requirement adjustments detailed in the report.

1. **Quarter-weight `.plan` without coder weight leakage (`sase-core` -> `sase` -> `sase-research-artifacts`):**
   - **Verified leak across 5 layers:** Today, `w=0.25` leaks from `.plan` to the coder through both human-approved gates (`_add_agent_session_metadata`) and `%auto` follow-ups (`create_followup_artifacts`), and Rust `sase-core` (`inherited_lineage_weight` / `lineage_record_weight_inner` in `crates/sase_core/src/runner_capacity/claims.rs`) independently re-imposes `0.25` from ancestors even if Python stops copying it. (`1.5x` multiplier, `priority`, and epic phase agents do **not** leak.)
   - **Recommended fix (Adjustments A1 & A2):** Treat `agent_session_role == "code"` as a weight-inheritance boundary in `sase-core` (`RunnerCapacityRecordWire` already includes `agent_session_role`, requiring **no wire schema bump**) and in `sase`'s Python metadata assembly, terminating ancestor walks at `"code"` so coder follow-ups keep `1.0` while feedback rounds (`--plan-0`) still inherit `0.25`. On `%auto` synchronous tale approvals where `coder_weight > planner_weight`, detach/re-gate through `wait_for_runner_slot` so the `0.25 -> 1.0` jump undergoes admission control.
   - **Release sequence:** Ship `sase-core` and `sase` first, then remove `_plan_queue` in `sase-research-artifacts`, switch `.plan` to `#_queue`, and raise the `sase` / `sase-core-rs` dependency floors.

2. **Removing redundant `.final` dependency from `.linker` when a companion runs (`sase-research-artifacts` + optional `sase` hardening):**
   - **Critical trap (Adjustment A4):** `wait.artifacts` only queries direct `%wait` targets (`run_agent_refs.py`, `crates/sase_core/src/artifact_file/context.rs`). Simply dropping `%wait:research.{@1}.final` empties `#_report_records` and causes `.linker` Step 1 to fail closed on every companion run.
   - **Recommended fix:** Since `sase 0.18.0`, `sase artifact create` populates `agents["<name>"].artifacts`, and multi-prompt launches already pass `.final` to `.linker` in `SASE_AGENT_VAR_UPSTREAMS_JSON`. Read `.final`'s report from `agents["research.{@1}.final"].artifacts` whenever a companion runs, paired with a fail-closed `sase artifact list --agent research.{@1}.final --kind markdown --explicit --json` fallback in `.linker` Step 1 for `.final` reruns or `.linker` relaunches (plus optional `sase` upstream-refresh hardening in `output_variable_context.py`).
   - **Symmetry extension (Adjustment A3):** Drop `%wait:research.{@1}.final` whenever `run_visual or audio` (covering `image=true`, `diagrams=true`, and `audio=true`), keeping `%wait:research.{@1}.final` only for bare `linker=true`.
