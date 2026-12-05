# Chat History - ace-run (research.7x.cld)

- **TIMESTAMP:** 2026-12-05 11:16:12 EST
- **MODEL:** claude/opus
- **AGENT:** research.7x.cld
- **PROMPT:** `~/.sase/multi_prompts/202612/gh_sase_org__sase-multiprompt-261205_110045.md`

## Prompt

%id(cld, clan=research.7x)
%m:claude/opus@xhigh %q(1.5x, w=0.25)
#gh:gh_sase-org__sase 
You are researcher cld in a 4-researcher swarm.
The other researchers, `research.7x.cdx`, `research.7x.grk`, `research.7x.mus`, are independently investigating the same request and will write their own self-named reports ending in `__cdx.md` and `__grk.md` and `__mus.md`. Your report will end in `__cld.md`.

Conduct your research independently and form your own conclusions. Do NOT attempt to
locate, open, read, or otherwise consult the other researcher's report from this swarm,
even if it becomes available before you finish. Do not obtain that peer's findings
indirectly through its chat transcript, summaries, or requests to the peer. You may
independently use the same external sources, shared input material, and unrelated prior
research. You may check filenames or file existence to avoid overwriting your own
output, but do not inspect the peer's report contents. If you encounter its filename,
leave the report alone. The lead researcher will read every report and synthesize their
findings after you have all finished.

I would like to add yet another record to the sase_blog_zettel album (in the "Gates"
section), which builds upon the last two by explaining how custom gate options work
(e.g. coder options or decisions on plans, for example). See the
plan_gates_in_gate_algebra.md file in the research sidecar repo for context.

Can you do some research with the goal of helping me write this record? Try your best to
explain this concept abstractly and in the simplest terms possible (but NOT simpler). 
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

Reading the prior gate research (algebra + plan-gate records) to anchor terminology; next I'll inspect the gate code for option inputs and plan decisions.

Bryan's album now has "Plan Gates Have Five Outcomes" as the record to build on. Next: digging into the gate code for option inputs, coder options, and plan decisions.

Found the core mechanism: gate options declare typed `inputs` (same type vocabulary as macro inputs). Now tracing how plan gates use it for coder options and Plan Decisions.

Reading how Plan Decisions compile into `decision_<id>` gate inputs (sdd/plan_decisions).

The gate-inputs docs give the full contract. Now checking the TUI "Coder options" (`=` key) and the Decisions panel to see how they map onto inputs.

Tracing the executor's input pipeline (decision normalization → validation → acceptance → stdin). Then I'll check live custom-gate bundles for real input usage.

Live data shows inputs everywhere (stale-cleanup is a one-option gate with ~50 enum inputs). Refining the human-vs-auto decision stats and looking at a few concrete bundles.

Confirmed coder options become `%model`/`%wait`/extra instructions on the coder's prompt. Verifying that for the gate-turn path, then checking history and the TUI Decisions/answer CLI.

Gate inputs landed 2026-08-07 (epic sase-h7); Plan Decisions 2026-10-08. Reading the epic's bead/plan for the design motivation.

Checking how `sase gate show`/`answer` present a real plan gate's inputs (read-only).

Now reading the decisions roster (required before recommending) and relevant glossary terms.

I have the full picture. Loading the diagram skill so the report's figure follows the established conventions.

Drafting the single figure: what one plan-gate answer carries to the coder.

Figure is final (633.7 × 1068 px, fit 83.6%). Checking one real plan `response.json` so the report's answer example is faithful.

Title placement verified by dry-run. One more stat: decision prevalence among plan gates created since Plan Decisions shipped (2026-10-08).

Writing the report now.

Verifying a few remaining claims (`-D/--decide` CLI, `show`'s decision handling, claim word counts).

Report written and registered. Finishing the turn through the SASE finalizer.

The report is written and registered. It's at `202612/gate_option_inputs_record__cld.md` in the research repo (label `research:202612/gate_option_inputs_record__cld.md`). The host commits it after this turn.

**The core finding:** the code calls what you're describing **inputs**. The TUI's "Coder options" (key `c`) and the Plan Decisions panel are both typed inputs on the plan gate's `approve` option, not more options in the query. The record can teach one idea: **the query picks *which* commands run; inputs say *how*.** An answer is a selection plus values.

**Recommended record:**
- **Title:** *Plan Gates Take Arguments*. A dry run with `bob records new -d` puts it right after *Plan Gates Have Five Outcomes*.
- **Claim:** "The query picks which commands run; typed inputs tell them how. Coder options and plan decisions are inputs riding the chosen branch, so a plan gate still has exactly five outcomes."

**Key points, checked against the code:**
- **Inputs never change who runs next.** The follow-up agent is chosen by the selected options alone, so three yes/no decisions don't turn five outcomes into 40. Inputs only configure the next step. This adds a third rung to the design rule:
  - OR is for exclusive ways out.
  - AND is for optional steps you can combine.
  - An input changes how a chosen step runs.
- **Values go to the command as JSON on stdin, never on its command line.** They're checked against the option's schema before the answer is accepted. The simplest analogy is a prepared SQL statement: the command is fixed and reviewed, and the values are bound separately. That's how a gate can ask for a PyPI one-time code without the agent ever seeing it. There are real gates like this on apollo, but they're still pending, so the redaction claim rests on the code and docs rather than a live answer.
- **Coder options become the coder's prompt:** model → `%model`, prompt → "Additional instructions", wait → `%wait`.
- **Plan Decisions are questions the planning agent writes** in the plan's `decisions:` frontmatter. Each becomes a `decision_<id>` input on approve, commit and feedback (never reject). On approval it's stamped into the plan and handed to the coder as a *Reviewer decisions* block. On feedback the values go back to the replanner as suggestions only.
- **History:** before epic sase-h7 (August 2026), custom gates had no way to collect input. Other gate types used one-off dialogs or hid values inside the free-text note. Plan Decisions were built on top of that work on 2026-10-08.
- **Usage on apollo:**
  - Since 2026-10-08, decisions appear on 37% of tale plans and 68% of epics.
  - When you approve a plan yourself, you change at least one decision default about 11% of the time on tales and 41% on epics.
  - Coder options were used once in 645 answered tale gates.

**Also in the report:** a figure tracing one approval from the reviewer to the coder, a body draft in your voice, dated Notes bullets, a table of sentences to avoid, two alternative titles, and the open questions.

**Things to decide or fix:**
- **Your existing record says `accept`.** *Plan Gates Have Five Outcomes* spells the option `accept`, but the real option name is `approve`.
- **"Arguments" can mislead.** Readers may think of command-line arguments, which is exactly what the design forbids. If you keep the word, the record should immediately say the values go on stdin.
- **Which example to lead with.** Coder options are barely used and decisions are everywhere, so the record may read better with decisions first.
