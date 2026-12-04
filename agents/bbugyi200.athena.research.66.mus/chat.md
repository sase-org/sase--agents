# Chat History - ace-run (research.66.mus)

- **TIMESTAMP:** 2026-12-04 09:58:33 EST
- **MODEL:** muse/muse-spark-1.3-contributor
- **AGENT:** research.66.mus
- **PROMPT:** `~/.sase/multi_prompts/202612/gh_sase_org__sase-multiprompt-261204_095148.md`

## Prompt

%id(mus, clan=research.66)
%m:muse/muse-spark-1.3-contributor@xhigh %q(1.5x, w=0.25)
#gh:gh_sase-org__sase 
You are researcher mus in a 5-researcher swarm.
The other researchers, `research.66.cdx`, `research.66.cld`, `research.66.grk`, `research.66.gem`, are independently investigating the same request and will write their own self-named reports ending in `__cdx.md` and `__cld.md` and `__grk.md` and `__gem.md`. Your report will end in `__mus.md`.

Conduct your research independently and form your own conclusions. Do NOT attempt to
locate, open, read, or otherwise consult the other researcher's report from this swarm,
even if it becomes available before you finish. Do not obtain that peer's findings
indirectly through its chat transcript, summaries, or requests to the peer. You may
independently use the same external sources, shared input material, and unrelated prior
research. You may check filenames or file existence to avoid overwriting your own
output, but do not inspect the peer's report contents. If you encounter its filename,
leave the report alone. The lead researcher will read every report and synthesize their
findings after you have all finished.

Can you do some research with the goal of helping me think of the best possible claim
(one or two sentences--or three or four--use your best judgement) and section for this
new ~/bob/sase_blog_zettel/ record note that I am planning on adding? See the
^record-alternations task in the ~/bob/sase_blog.md file and the bob-cli project's "record note"
glossary memory web strand for context.

End your analysis with a recommended claim and section for this new record note. 
First run `sase repo open research -r "Write this research report"` and use the path it prints as `<research checkout>`. Write this research to a new markdown file under `<research checkout>/202612/`.
Choose a descriptive filename stem yourself, but the filename MUST end with the
`__mus` suffix, i.e. `<stem>__mus.md` (double underscore before the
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

Research done. Report written to [record_alternations_zettel__mus.md](/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_20/sase/repos/research/202612/record_alternations_zettel__mus.md) and registered as a durable snapshot (`research:202612/record_alternations_zettel__mus.md`, artifact ref `file:explicit:21974bf3e1095fca5c85cd02`). Final declaration accepted; the host will commit the research repo after this turn.

## Recommended claim and section

**Section:** `macros` (📜 Prompt language (macros)) — the album's controlled vocabulary confirms the mapping, all four sibling records (`agent_control_flow`, `layers_of_prompt_management`, `model_alias_pools`, `the_prompt_composer`) carry exactly `section: macros`, and the sibling `^wait-record` task targets the same section.

**Claim:** "One prompt should be able to launch many agents: `%{...}` alternations fan a single prompt out into one agent per branch — and multiple alternations multiply into a Cartesian product — so a multi-angle review or a multi-model comparison is a one-liner, not a script."

Suggested title: "Alternations". Suggested dated `## Notes` bullet (per record convention, not in the claim): alternations double as the cheapest vibe evals — same prompt, one agent per model, compared side by side (cf. the 2026-06-19 screenshot).

Key evidence: the blog draft already calls alternations "the direct answer to 'one prompt equals one agent'"; `%{...}` opens anywhere including mid-word, directive values, and nesting (`docs/reference/macros/directive-composition.md`); named branches (`id=value`) name child agents; the TUI composer has first-class alt highlighting and auto-pairing. I deliberately kept model fan-out as a payoff example rather than the claim, since that territory belongs to the Model Alias Pools record, and kept the vibe-eval angle as a note since the vault note only says alternations "allow for" them.
