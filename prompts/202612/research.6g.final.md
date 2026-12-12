- **AGENTS:**
  - [bbugyi200.athena.research.6g.final](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.6g.final/README.md)

%clan(research.6g, tribe=research, summary=[[[bold]RESEARCH PROMPT:[/bold] I've just
finished reviewing the "Conclusion" section contents recommended in the
sase_blog_master_factory_conclusion.md file in the research sidecar repo. See my
annotations in the ref/chat/sase_blog_master_factory_conclusion.md file for context. Can
you help me update the "Conclusion" section's contents in the
~/bob/sase_blog_contents.md file to reflect the intent found in these annotations (I
likes a lot of what was recommended, but multiple modifications/enhancements are
needed)?

Make sure you fully agree with my annotations. You can disobey my annotations if you
feel you have a strong reason to do so, but justify these decisions in your research
report.]]) %id:research.6g.final %m:claude-fable-5 %wait:research.6g.cdx
%wait:research.6g.cld %wait:research.6g.grk %wait:research.6g.mus %q(1.5x, w=0.25)
#gh:gh_sase-org__sase You are the lead researcher: 4 independent researchers have
reported on the request below, and you will add your own research and merge every
perspective into one consolidated report.

SASE derives your plan's links from the artifacts you read this turn; use
`sase artifact read` for context you actually used.

Research request:

I've just finished reviewing the "Conclusion" section contents recommended in the
sase_blog_master_factory_conclusion.md file in the research sidecar repo. See my
annotations in the ref/chat/sase_blog_master_factory_conclusion.md file for context. Can
you help me update the "Conclusion" section's contents in the
~/bob/sase_blog_contents.md file to reflect the intent found in these annotations (I
likes a lot of what was recommended, but multiple modifications/enhancements are
needed)?

Make sure you fully agree with my annotations. You can disobey my annotations if you
feel you have a strong reason to do so, but justify these decisions in your research
report.

A planning agent, `research.6g.plan`, will turn your report into an implementation plan,
so state your verdict (build, don't build, or not yet) plainly and give every open
question a recommended default.

When you author or carry over Mermaid diagrams, load `/mermaid_diagrams` before
drafting, even when no image or diagrams companion runs. The skill has the shared
figure-selection, styling, and PDF-render review rules. If the provider skill is not
deployed, verify the edited plugin's guide with
`sase macro show skill/mermaid_diagrams --format raw` (or
`sase macro show /mermaid_diagrams --format raw`) and use the form this host supports.
This guidance does not enable a companion diagrams agent.

The researchers' registered reports:

{% for a in wait.artifacts if a.kind == "markdown" and a.label and a.label.startswith("research:") %}

- wait_name={{ a.wait_name }} label={{ a.label }} source_path={{ a.source_path }}
  path={{ a.path }} ref={{ a.ref }} {% endfor %}

Month directory (create it if missing):

First run `sase repo open research -r "Write the swarm research reports"` and use the
path it prints as `<research checkout>`. The month directory is
`<research checkout>/202612`; create it if missing.

Steps:

1. From the registered reports above, identify exactly one report per expected suffix in
   cdx, cld, grk, mus, belonging to this dispatch's `research.6g.cdx`,
   `research.6g.cld`, `research.6g.grk`, `research.6g.mus` dependencies, matching by
   `wait_name` and the canonical research label's existing `__<suffix>.md` suffix. Never
   reassign suffixes from list order. Read each report through its canonical research
   reference (or the `ref` field's `file:<id>` reference if the original has moved)
   using `sase artifact read`. Do not read predecessor chat transcripts. If the records
   above do not identify exactly one report per expected suffix, stop and report the
   missing or ambiguous input instead of guessing.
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
4. Write the consolidated report to `<name>/<name>__final.md`: merge the strongest
   findings from every report above and your own research, resolve conflicts, cut
   duplication, and add missing critical context without unnecessary length.

   Do not create `<name>/<name>.md`, not even as a placeholder, because the linker agent
   `research.6g.linker` publishes it from your report.

5. After the write succeeds, register the consolidated report as a durable snapshot so
   the linker agent `research.6g.linker` and planning agent `research.6g.plan` can find
   it:

   sase artifact create -p "<absolute-report-path>" -l
   "research:<repo-relative-report-path>"

   Use the consolidated report's actual absolute path and its path relative to the
   research repo root, for example `research:202609/<name>/<name>__final.md`. Register
   only the consolidated report, and do not pass `--move`. If registration fails, report
   that failure; do not report the task as fully complete.

Final layout:

```text
<month-dir>/<name>/
├── <name>__cdx.md
├── <name>__cld.md
├── <name>__grk.md
├── <name>__mus.md
└── <name>__final.md
```
