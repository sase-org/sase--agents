# Chat History - ace-run (research.9m.final)

- **TIMESTAMP:** 2026-12-17 06:42:33 EST
- **MODEL:** claude/claude-fable-5
- **AGENT:** research.9m.final
- **PROMPT:** `~/.sase/multi_prompts/202612/gh_sase_org__sase-multiprompt-261217_060722.md`

## Prompt

%clan(research.9m, tribe=research, summary=[[[bold]RESEARCH PROMPT:[/bold] I'm thinking about migrating how I orchestrate agents from sase to paperclip (see the
https://paperclip.ing/ site and the corresponding GitHub repo). Can you do some research
to help me understand what that migration would look like? Also, what are the highest
value features of sase that would be difficult / impossible to migrate to paperclip
(i.e. What are the sase features I would miss the most)?]]) %id:research.9m.final %m:claude-fable-5
%wait:research.9m.cdx %wait:research.9m.cld %wait:research.9m.grk %q(1.5x, w=0.25)
#gh:gh_sase-org__sase 
You are the lead researcher: 3 independent researchers have reported on the request
below, and you will add your own research and merge every perspective into one
consolidated report.

SASE derives your plan's links from the artifacts you read this turn; use
`sase artifact read` for context you actually used.

Research request:

I'm thinking about migrating how I orchestrate agents from sase to paperclip (see the
https://paperclip.ing/ site and the corresponding GitHub repo). Can you do some research
to help me understand what that migration would look like? Also, what are the highest
value features of sase that would be difficult / impossible to migrate to paperclip
(i.e. What are the sase features I would miss the most)?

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
   in cdx, cld, grk, belonging to this
   dispatch's `research.9m.cdx`, `research.9m.cld`, `research.9m.grk` dependencies, matching by `wait_name` and the canonical research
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
   agent `research.9m.linker` publishes it from your report.

5. After the write succeeds, register the consolidated report as a durable snapshot so
   the linker agent, `research.9m.linker`, can find it:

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
└── <name>__final.md
```

## Response

I'll start by reading the three researchers' reports through their artifact references, then do my own research on paperclip.

The canonical labels aren't resolvable from my checkout, so I'll use the `file:` references as instructed.

The cdx report is read. Now the other two.

All three reports are read. Now I'll open the research checkout and the paperclip repo for my own verification research. The repo rules require the `/sase_repo` skill first.

The research checkout fast-forwarded and already contains all three reports plus grk's rendered figures. Now let me verify the key disagreements between the reports in the paperclip checkout itself.

The paperclip checkout is at `5ba5531ec7`, the same pin cld and grk used. Now I'll verify the points where the three reports disagree or rest on single-source claims.

Probably a working-directory issue — memory resolves from the workspace. Retrying from the workspace root.

Files are in place. Let me review grk's figures visually before carrying them into the final report.

Both figures are legible, palette-compliant, and answer their reader questions on their own — I'll carry both. Now writing the consolidated report.

Now register the consolidated report as a durable artifact snapshot for the linker.

The consolidated report is written, registered, and declared for commit. Here's a summary of the turn.

## What was done

- **Read all three swarm reports** (cdx, cld, grk) through their `file:` artifact references after the canonical labels resolved as missing in this checkout.
- **Ran my own verification pass** against the Paperclip checkout at master `5ba5531ec7`, the GitHub API, and a fresh fetch of paperclip.ing — focused on the points where the reports disagreed.
- **Moved the reports** into `202612/sase_to_paperclip_migration/` in the research checkout (cdx's file renamed to match the stem; grk's four rendered figure assets moved alongside so its image references keep resolving).
- **Wrote the consolidated report** at `202612/sase_to_paperclip_migration/sase_to_paperclip_migration__final.md`, carrying over grk's two Mermaid figures after loading the diagram skill and reviewing both PNGs.
- **Registered it**: ref `file:explicit:6ef87eb607a7611acae51ffb`, label `research:202612/sase_to_paperclip_migration/sase_to_paperclip_migration__final.md`. The final declaration with a commit decision for the research repo was accepted.

## Key findings

All three researchers independently converged, and my verification backs them: **don't migrate wholesale — Paperclip is a company control plane, sase is a software-engineering execution host.** The recommended path is a bridge pilot (Paperclip for intake/board/budgets, sase executing and landing underneath via a process-adapter wrapper or the new headless pull-worker API), with a split-by-work-type option as the lowest-risk experiment.

I resolved the three disagreements between the reports:
1. **Cases**: cdx cited live Cases code because tag v2026.1214.0 was cut from a Dec 7 commit; Cases was removed from master Dec 11 (`c7bbfe5009`). Paperclip has now shipped and removed two workflow-layer experiments in one quarter — don't expect a macro-like layer upstream.
2. **Workspace isolation**: real but experimental — both feature flags default off everywhere, and isolation is single-repo with no linked/sidecar protocol.
3. **Git landing**: coherent once split by actor — adapters never push, agents run `git`/`gh` themselves with `dangerouslySkipPermissions` defaulting to true, and review stages govern task acceptance. That's the inverse of `decisions:host-owned-completion`.

The consensus "features you'd miss most" ranking: host-owned landing (effectively impossible to reproduce), the macro/directive language (95% of typed prompts; Paperclip explicitly refuses this category), instruction bundles/memory webs/artifact evidence chain (lossy port), the epic pipeline (most portable), monitors/gates (Paperclip monitors are verified timer polls), numbered workspaces, and the TUI. Also flagged: Muse Code has no adapter despite producing ~29% of recent sase commits — that's compatibility test #1 for any pilot.
