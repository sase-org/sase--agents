# Chat History - ace-run (research.7s.grk)

- **TIMESTAMP:** 2026-12-05 07:40:14 EST
- **MODEL:** grok/grok-4.6
- **AGENT:** research.7s.grk
- **PROMPT:** `~/.sase/multi_prompts/202612/gh_sase_org__sase-multiprompt-261205_072346.md`

## Prompt

%id(grk, clan=research.7s)
%m:grok/grok-4.6@xhigh %q(1.5x, w=0.25)
#gh:gh_sase-org__sase 
You are researcher grk in a 5-researcher swarm.
The other researchers, `research.7s.cdx`, `research.7s.cld`, `research.7s.mus`, `research.7s.gem`, are independently investigating the same request and will write their own self-named reports ending in `__cdx.md` and `__cld.md` and `__mus.md` and `__gem.md`. Your report will end in `__grk.md`.

Conduct your research independently and form your own conclusions. Do NOT attempt to
locate, open, read, or otherwise consult the other researcher's report from this swarm,
even if it becomes available before you finish. Do not obtain that peer's findings
indirectly through its chat transcript, summaries, or requests to the peer. You may
independently use the same external sources, shared input material, and unrelated prior
research. You may check filenames or file existence to avoid overwriting your own
output, but do not inspect the peer's report contents. If you encounter its filename,
leave the report alone. The lead researcher will read every report and synthesize their
findings after you have all finished.

I want to add `research.<id>.plan` agent and `plan=true` to `#research_swarm`. See the
^plans-in-research-swarms task in the ~/bob/sase.md file for context.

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

I'll start by opening the research repo and gathering the task context, memory, and skills this report depends on.

I’ll open the research checkout, record the skill uses, and pull the task note plus the memory this design depends on.

The repo-open command is still running; I’ll wait for it and pull the clip files the task points at.

Research checkout is open. Next I’ll read the cited clips, the relevant memory, and the current research-swarm implementation.

The glossary selector needed quoting. I’ll reread memory with the right selectors and open the cited clip files.

The example clips show a manual `#plan` follow-up after the swarm. I’ll inspect the current `#research_swarm` and `#plan` implementations next.

`#research_swarm` lives in the research-artifacts plugin. I’ll open that repo and the current `#plan` / wait wiring next.

The swarm already has image, linker, and audio companions. I’ll map wait/plan semantics and the follow-up prompt so the new `.plan` agent can sit on that same contract.

The changelog mentions an opt-in critique agent and special plan-wait rows. I’ll inspect those patterns and the plugin’s swarm tests next.

I’ll read the prior companion-layout and wait-directive research, plus plan-approval wait semantics, so the recommendation sits on existing contracts.

I’ll render-check two compact figures, then write the report around the wait graph and the `plan=true` decision.

I’ll tighten both figures once: label the linker wait, and rephrase the second decision so Yes leads to `plan=true`.

Both figures still answer their questions at 100% fit. I’ll write the report from those sources, then register it.

**Add an opt-in `plan=true` companion.** It is a good idea. Encode the follow-up you already type, and leave endorsement to the plan-approval gate.

The full report is `research:202612/plans_in_research_swarms__grk.md` (artifact `explicit:e1a2ebeb3b43da8bcf801cb8`). The source file remains in the research repo.

**Recommended solution**

Ship this in `sase-research-artifacts`, not sase core:

- `plan=true` launches `research.<id>.plan` (`%id(plan, clan=research.{@1})`)
- Default `plan=false`
- Wait only on `research.<id>.final` (matches the 2026-12-05 clip, even with `image=true`)
- No fork, no `%auto`, do not imply the linker
- `plan_model` default `@xlarge`, optional `plan_prompt`
- Read the lead report with `wait.artifacts` + `sase artifact read`, then `#plan`
- Treat the report’s recommended solution as the **default**, not as “I agree with all requirements”
- Memory edits stay behind memory decisions
- If research says stop, author a small tale or a decision, not a fake epic
- Extract `#research/plan` in the same PR so `plan=false` swarms still get a one-line follow-up

**Why this, and what I would change**

The wait-directive research already found that most of your `%wait` prompts are “plan once that research lands.” Image/linker/audio are the same companion pattern. Copying the clip’s “I agree with all of the requirements” into a launch-time agent is the wrong part of the current workflow: that sentence is a human endorsement of a report that does not exist yet. Waiting on `.linker` would also stall planning behind TTS and PDF polish the linker is forbidden to change.

**Justified adjustments** (called out in the report): default off; wait on `.final`; no fork; no auto-approve; add `plan_model` and `plan_prompt`; do not write plans into the research sidecar; extract `#research/plan`. Keep the agent id `.plan` even though the gate will show as `research.<id>.plan--plan`.
