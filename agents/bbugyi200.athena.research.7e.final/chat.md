# Chat History - ace-run (research.7e.final)

- **TIMESTAMP:** 2026-12-20 15:25:10 EST
- **MODEL:** claude/claude-fable-5
- **AGENT:** research.7e.final
- **PROMPT:** `~/.sase/multi_prompts/202612/gh_sase_org__sase-multiprompt-261220_145132.md`

## Prompt

%clan(research.7e, tribe=research, summary=[[[bold]RESEARCH PROMPT:[/bold] I want to work the ^cached-repo-open task in the ~/bob/sase.md file.

Can you do some research with the goal of helping me decide the best way to implement
this? Also, critique this plan in general. Is this a good idea? Would you take a
different approach? Make any adjustments to the requirements that you think are
justified but clearly call these out. End your analysis with a recommended solution.]]) %id:research.7e.final %m:@xxlarge
%wait:research.7e.cdx %wait:research.7e.cld %wait:research.7e.grk %wait:research.7e.gem %q(1.5x, w=0.25)
#gh:gh_sase-org__sase 
You are the lead researcher: 4 independent researchers have reported on the request
below, and you will add your own research and merge every perspective into one
consolidated report.

SASE derives your plan's links from the artifacts you read this turn; use
`sase artifact read` for context you actually used.

Research request:

I want to work the ^cached-repo-open task in the ~/bob/sase.md file.

Can you do some research with the goal of helping me decide the best way to implement
this? Also, critique this plan in general. Is this a good idea? Would you take a
different approach? Make any adjustments to the requirements that you think are
justified but clearly call these out. End your analysis with a recommended solution.

A planning agent, `research.7e.plan`, will turn your report into an implementation
plan, so state your verdict (build, don't build, or not yet) plainly and give every
open question a recommended default.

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
   in cdx, cld, grk, gem, belonging to this
   dispatch's `research.7e.cdx`, `research.7e.cld`, `research.7e.grk`, `research.7e.gem` dependencies, matching by `wait_name` and the canonical research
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
   agent `research.7e.linker` publishes it from your report.

5. After the write succeeds, register the consolidated report as a durable snapshot so
   the linker agent `research.7e.linker` and planning
   agent `research.7e.plan` can find it:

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
├── <name>__gem.md
└── <name>__final.md
```

## Response

I'll start by opening the research checkout and loading the memory-read skill, then read the four registered reports.

Now let me read the four registered reports and the decisions roster in parallel.

The grk report was truncated — let me read the full persisted output.

Reports moved. Now let me prepare and render the carried-over comparison figure to verify it fits the PDF rules.

The figure renders at 677.9×734 px with a 96.3% fit (passes). Let me review the PNG visually.

The figure is clean and answers its question from the image alone. Now I'll write the consolidated report.

Now register the consolidated report as a durable artifact snapshot.

Consolidation complete. The report is at `202612/cached_repo_open/cached_repo_open__final.md` in the research repo, registered as `file:explicit:37787ba64cb7d68556b7542a`, with the four researcher reports moved alongside it as `cached_repo_open__{cdx,cld,grk,gem}.md`.

**Verdict: build — but not the plan as written.** The goal behind `^cached-repo-open` is justified (the Dec 20 fan-out wrote ~35 GB in ten minutes while all workspaces were claimed, which no sweeper can stop), but the approved alternates-into-protected-stores design should be superseded. Three of four researchers (cdx, cld, gem) independently proved with experiments that a **disposable per-host bare mirror cache with hardlinked clones** delivers the same pack-level savings with zero lifecycle coupling — deleting the cache never breaks a clone, which eliminates the pins, borrower repair, and seven-day inventory-gated retirement that made up roughly half the remaining epic.

Key things I verified myself while merging:

- The `tailnet-3a.4.1` phase agents are **dead** (no `3a.4.1.*` rows in `sase agent list -a`), so cdx's "preserve the nine waiters" premise is stale; meanwhile the recovery epic is live — `.5.1`'s monitor is watching CI, and `.5.2`/`.5.3` agents are WAITING, which makes re-scoping `.5.2` time-sensitive before it implements the old heavyweight locking spec.
- gem's `lender.rs` "dead code bug" is real as dead code but not a safety bug (unsafe candidates route to the protected store, never get borrowed from) — and I rejected gem's proposal to revert the sase-core commits, since `decisions:rust-core-required` reopens on measured friction, not preference. Keep `admission.rs`/`identity.rs`, delete `lender.rs` later.
- The `--dissociate` research clone, the missing `gc.auto=0` on local clones, and the absent floor setting are all confirmed in current source.

The final report adopts grk's best dissenting points (Apollo floor at **20 GiB**, not 10; never evicting a warm cache on a healthy disk) into the hardlink design, lists ten explicit requirement adjustments, gives every open question a recommended default, includes a rendered-and-verified comparison figure, and lays out five small phases: finish `.5.1` CI, re-scope `.5.2` for the floor, then mirror cache for `gh:` opens, the research sidecar + eviction, and the Apollo rollout with a matched measurement.
