# Chat History - ace-run (research.7k.final)

- **TIMESTAMP:** 2026-12-04 10:12:39 EST
- **MODEL:** claude/claude-fable-5
- **AGENT:** research.7k.final
- **PROMPT:** `~/.sase/multi_prompts/202612/gh_sase_org__sase-multiprompt-261204_095100.md`

## Prompt

%clan(research.7k, tribe=research, summary=[[[bold]RESEARCH PROMPT:[/bold] Can you do some research with the goal of helping me think of the best possible claim
(one or two sentences--or three or four--use your best judgement) and section for this
new ~/bob/sase_blog_zettel/ record note that I am planning on adding? See the
^wait-record task in the ~/bob/sase_blog.md file and the bob-cli project's "record note"
glossary memory web strand for context.

End your analysis with a recommended claim and section for this new record note.]]) %id:research.7k.final %m:claude-fable-5
%wait:research.7k.cdx %wait:research.7k.cld %wait:research.7k.grk %wait:research.7k.mus %wait:research.7k.gem %q(1.5x, w=0.25)
#gh:gh_sase-org__sase 
You are the lead researcher: 5 independent researchers have reported on the request
below, and you will add your own research and merge every perspective into one
consolidated report.

SASE derives your plan's links from the artifacts you read this turn; use
`sase artifact read` for context you actually used.

Research request:

Can you do some research with the goal of helping me think of the best possible claim
(one or two sentences--or three or four--use your best judgement) and section for this
new ~/bob/sase_blog_zettel/ record note that I am planning on adding? See the
^wait-record task in the ~/bob/sase_blog.md file and the bob-cli project's "record note"
glossary memory web strand for context.

End your analysis with a recommended claim and section for this new record note.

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
   in cdx, cld, grk, mus, gem, belonging to this
   dispatch's `research.7k.cdx`, `research.7k.cld`, `research.7k.grk`, `research.7k.mus`, `research.7k.gem` dependencies, matching by `wait_name` and the canonical research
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
   agent `research.7k.linker` publishes it from your report.

5. After the write succeeds, register the consolidated report as a durable snapshot so
   the linker agent, `research.7k.linker`, can find it:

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
├── <name>__mus.md
├── <name>__gem.md
└── <name>__final.md
```

## Response

I'll start by opening the research checkout and reading the five registered reports, then do my own research into the Bob vault context.

Now let me read the vault context directly: the task in `sase_blog.md`, the album note with its schema and generated index, and the existing `macros`-section records.

Mechanics confirmed against the docs in my checkout. Now I'll set up the consolidation directory in the research checkout and move the five reports in.

Now I'll write the consolidated report.

Now I'll register the consolidated report as a durable artifact for the linker agent.

The consolidated report is written and registered. Now I'll submit the final declaration before reporting back.

Done. All five swarm reports are consolidated, and the final report is registered for the linker (`research:202612/the_wait_directive_record/the_wait_directive_record__final.md`, ref `file:explicit:04a2d14919e77811a9e3b56a`).

## Recommended record note

**Section:** `macros` — 📜 Prompt language (macros). All five researchers independently chose it, and it holds up: the `^wait-record` task names "Prompt Macros" explicitly, `%wait` is a `%`-prefixed prompt-language directive, and it sits naturally after *Agent Control Flow*, which states the principle (coordination belongs in launch prompts) that this record proves with a concrete primitive. `turn` stays fork's home (session *continuation*, where `%wait` is launch *ordering*), `gate` owns the human wait, and `automation` owns the AXE plumbing.

**Claim (3 sentences, ~70 words):**

> In SASE, agents never wait on each other; their prompts do. One %wait line parks the next launch, holding no model, workspace, or runner slot, until the work it names has succeeded — fail-closed, so a crash never unblocks the next step. The same line queues my follow-ups the moment I think of them and builds epics, research swarms, and %repeat chains: pipelines in plain Markdown, without a YAML workflow.

**One-sentence fallback** if you want it tighter: *"One %wait line parks the next agent, holding no model, workspace, or runner slot, until the work it names has succeeded — fail-closed, so a crash never unblocks the next step."*

## How the five reports merged

Each sentence is the strongest beat from a different researcher: cld's hook ("agents never wait; their prompts do") plus its zero-cost triple, grk's fail-closed guarantee and Markdown-vs-YAML payoff, and a scale/follow-up close grounded in cld's usage data (about 1 in 5 of your typed Oct–Nov prompts carry a `%wait`, 91% of them "plan once that research lands") and verified source (epic phase prompts, `%repeat`, and `#research_swarm` all emit `%wait` lines). cdx's host-enforcement framing and mus's "stripped before the model sees it" survive in the hook's meaning; their fuller claims leaned example-heavy and spec-dump respectively.

Two disagreements I settled with my own checks: cld was right that backticks in `claim` render as escaped literals in the album's `[!records]` index (visible today on *The Fork Macro* and *Layers of Prompt Management*), so the recommended claim avoids them; and on voice, the album's strongest recent claims are product sentences with first-person touches, so the claim keeps first person only in the payoff sentence rather than a confessional opener (gem) or none at all (grk).

The final report also carries ready-to-paste frontmatter, `## Notes` seeds (the 2026-06-16 screenshot, usage stats, `%queue`/`%hold` boundaries, the Airflow/Prefect novelty caution, the open cross-machine-waits edge), and provenance. The five reports now live beside it as `the_wait_directive_record__{cdx,cld,grk,mus,gem}.md`, with grk's figure files moved along so its images still resolve; the commit was declared and lands when the turn ends.
