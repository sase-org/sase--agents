- **AGENTS:**
  - [bbugyi200.apollo.research.96.final](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.apollo.research.96.final/README.md)

%clan(research.96, tribe=research, summary=[[[bold]RESEARCH PROMPT:[/bold] My friend
just finished his final review of the "What's left for Software Engineers?" and
"Conclusion" sections of the ~/bob/sase_blog_contents.md file (the draft for SASE's blog
post). His notes can be found in the ~/bob/ref/notes/sase_blog_contents_261213.md file.

Can you do one review on top of his? You should approve, reject, or modify every comment
left by my friend. You should perform your own proofread of these sections as well. The
planner should implement any objective improvements that you recommend as well as any
approved/modified comments from my friend.]]) %id:research.96.final %m:claude-fable-5
%wait:research.96.cdx %wait:research.96.cld %wait:research.96.grk %wait:research.96.mus
%wait:research.96.gem %q(1.5x, w=0.25) #gh:gh_sase-org__sase You are the lead
researcher: 5 independent researchers have reported on the request below, and you will
add your own research and merge every perspective into one consolidated report.

SASE derives your plan's links from the artifacts you read this turn; use
`sase artifact read` for context you actually used.

Research request:

My friend just finished his final review of the "What's left for Software Engineers?"
and "Conclusion" sections of the ~/bob/sase_blog_contents.md file (the draft for SASE's
blog post). His notes can be found in the ~/bob/ref/notes/sase_blog_contents_261213.md
file.

Can you do one review on top of his? You should approve, reject, or modify every comment
left by my friend. You should perform your own proofread of these sections as well. The
planner should implement any objective improvements that you recommend as well as any
approved/modified comments from my friend.

A planning agent, `research.96.plan`, will turn your report into an implementation plan,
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
   cdx, cld, grk, mus, gem, belonging to this dispatch's `research.96.cdx`,
   `research.96.cld`, `research.96.grk`, `research.96.mus`, `research.96.gem`
   dependencies, matching by `wait_name` and the canonical research label's existing
   `__<suffix>.md` suffix. Never reassign suffixes from list order. Read each report
   through its canonical research reference (or the `ref` field's `file:<id>` reference
   if the original has moved) using `sase artifact read`. Do not read predecessor chat
   transcripts. If the records above do not identify exactly one report per expected
   suffix, stop and report the missing or ambiguous input instead of guessing.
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
   `research.96.linker` publishes it from your report.

5. After the write succeeds, register the consolidated report as a durable snapshot so
   the linker agent `research.96.linker` and planning agent `research.96.plan` can find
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
├── <name>__gem.md
└── <name>__final.md
```
