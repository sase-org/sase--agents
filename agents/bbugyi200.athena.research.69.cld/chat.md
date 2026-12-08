# Chat History - ace-run (research.69.cld)

- **TIMESTAMP:** 2026-12-08 14:07:59 EST
- **MODEL:** claude/opus
- **AGENT:** research.69.cld
- **PROMPT:** `~/.sase/multi_prompts/202612/gh_sase_org__sase-multiprompt-261208_134921.md`

## Prompt

%id(cld, clan=research.69)
%m:claude/opus@xhigh %q(1.5x, w=0.25)
#gh:gh_sase-org__sase 
You are researcher cld in a 5-researcher swarm.
The other researchers, `research.69.cdx`, `research.69.grk`, `research.69.mus`, `research.69.gem`, are independently investigating the same request and will write their own self-named reports ending in `__cdx.md` and `__grk.md` and `__mus.md` and `__gem.md`. Your report will end in `__cld.md`.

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

Found the task (two items: `.plan` weight 0.25 without coder inheriting it, and `.linker` waiting only on `.image`). Now reading the `#research_swarm` macro definition.

Tracing how queue weight is inherited from a planner into its coder session in sase's runner-slot code.

Now checking which planner metadata is copied into or stripped from the coder's starting metadata.

Checking how often the user actually authors weights on planning prompts, which decides whether a default change or an opt-in is the safer generalization.

Checking one more possible motivation for item 2: whether `%wait` on `.final` injects the lead's chat into the linker's prompt, which would make the wait costly rather than just cluttering the UI.

Verifying the claim that matters most for item 2: that `wait.artifacts` covers only agents waited on directly.

I have enough on mechanics. Quickly sizing the payoff: how long research planners actually run and how many exist, to quantify what 0.75 extra capacity units costs today.

Verifying two load-bearing precedents myself before writing: gate-member weight inheritance and the monitor continuation's host-authored explicit weight.

Both precedents confirmed. Last check on item 1: whether the planner itself does anything heavy (builds or tests) that would make 0.25 the wrong weight for the planner.

The planner only reads and verifies (it never builds), so 0.25 fits it. Checking the format of a prior `__cld` report so mine matches house conventions, then writing.

Research is complete. Writing the report now.

Verifying the line numbers I cited that came from the sub-agent traces rather than my own reads.

Most citations check out; one line reference needs a fix (the "fresh context window" comment is at lines 606–607, not 603–604).

The report is written and registered. Now finishing the turn through `/sase_final`.

I've written the report and registered it (`research:202612/research_swarm_plan_weight_and_linker_wait__cld.md`). In short: item 1 is worth doing but needs a sase change first, and item 2 would break the linker as written.

**Item 1: planner at `w=0.25`, coder at full weight.** It is not "already the case": a plan's coder inherits the planner's weight in three separate places.
- **Gate:** the plan gate copies the weight and claims capacity at it, so the coder can take that claim over.
- **Session metadata:** the coder's metadata copies the planner's weight and its capacity claim.
- **Rust admission:** sase-core puts the inherited weight back on any coder that doesn't set one explicitly, and rejects an explicit weight that differs from a claim still held by the planner's chain.

So just deleting `_plan_queue` would run every research-plan coder at 0.25 while it builds and tests. Fixing only the Python side doesn't work either, because the Rust side restores or rejects the change.

The problem is also wider than the swarm. Your prompt history has 54 hand-set weights, and 50 of them are 0.3 or lower, mostly on question and research prompts. Any of those can end in a plan whose coder quietly runs light.

I recommend one sase-wide rule instead of a research-only opt-out:
- **The rule:** a plan's coder never runs below a configurable minimum weight (proposed setting `runner_slots.plan_coder_min_weight`, default 1.0), unless the coder's own prompt sets a weight.
- **Mechanics:** when the minimum raises the weight, the host writes it on the coder's prompt explicitly and gives the coder a new capacity claim of its own.
- **Scope:** this needs no sase-core change.
- **Main risk:** the auto-approve path, where the coder continues inside the planner's process and skips admission. That path needs to re-admit the coder.

The order matters: sase ships the rule first. Then the plugin drops `_plan_queue` and raises its `sase>=` requirement in the same commit.

**Item 2: linker waiting only on `.image`.** I'm recommending against this as written. The wait is redundant for ordering, since `.image` already waits on `.final`. But it is the only way the lead's report reaches the linker. `wait.artifacts` holds only the artifacts of agents waited on directly, and `.image` registers nothing under a `research:` label. Without the wait, the report list renders empty and the linker stops at step 1, so no swarm with image, diagrams or audio would publish.

Keeping the wait costs nothing except the TUI showing a two-target count instead of a single "image" badge. I suggest keeping it and adding a macro comment explaining why. If the display is what bothers you, hide waits that another waited-on agent already covers in the TUI, as a separate task; that would help every workflow with this shape.

The report also lists every place I departed from the task, the alternatives I rejected and why, and open questions with defaults. The research repo commit was handed to the host and runs after this turn ends.
