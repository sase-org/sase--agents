# Chat History - ace-run (research.78.final)

- **TIMESTAMP:** 2026-12-01 16:18:26 EST
- **MODEL:** claude/claude-fable-5
- **AGENT:** research.78.final
- **PROMPT:** `~/.sase/multi_prompts/202612/gh_sase_org__sase-multiprompt-261201_154958.md`

## Prompt

%clan(research.78, tribe=research, summary=[[[bold]RESEARCH PROMPT:[/bold] I want to add a new `<ctrl+s>` keymap (it doesn't need to be `<ctrl+s>`--think hard
about what the most intuitive keymap is for this) that I can use when the prompt
composer prompts me for placeholder values (e.g. `<foo>` is treated as a placeholder in
the composer) that uses the value(s) that I have provided to replace the placeholders
without submitting the prompt (i.e. launching any agents). This would be useful, for
example, when I need to re-stash the prompt but now have the placeholder value I need
for one or more of the prompt's placeholders (sometimes I use placeholders for filenames
that are going to be decided by agents that are still running, for example, and when one
of them completes and I notice I replace the placeholder with the appropriate value
manually currently).

Can you do some research with the goal of helping me decide the best way to implement
this? Also, critique this plan in general. Is this a good idea? Would you take a
different approach? Make any adjustments to the requirements that you think are
justified but clearly call these out. End your analysis with a recommended solution.]]) %id:research.78.final %m:claude-fable-5
%wait:research.78.cdx %wait:research.78.cld %wait:research.78.grk %wait:research.78.mus %wait:research.78.gem %q(1.5x, w=0.25)
#gh:gh_sase-org__sase 
You are the lead researcher: 5 independent researchers have reported on the request
below, and you will add your own research and merge every perspective into one
consolidated report.

SASE derives your plan's links from the artifacts you read this turn; use
`sase artifact read` for context you actually used.

Research request:

I want to add a new `<ctrl+s>` keymap (it doesn't need to be `<ctrl+s>`--think hard
about what the most intuitive keymap is for this) that I can use when the prompt
composer prompts me for placeholder values (e.g. `<foo>` is treated as a placeholder in
the composer) that uses the value(s) that I have provided to replace the placeholders
without submitting the prompt (i.e. launching any agents). This would be useful, for
example, when I need to re-stash the prompt but now have the placeholder value I need
for one or more of the prompt's placeholders (sometimes I use placeholders for filenames
that are going to be decided by agents that are still running, for example, and when one
of them completes and I notice I replace the placeholder with the appropriate value
manually currently).

Can you do some research with the goal of helping me decide the best way to implement
this? Also, critique this plan in general. Is this a good idea? Would you take a
different approach? Make any adjustments to the requirements that you think are
justified but clearly call these out. End your analysis with a recommended solution.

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
   dispatch's `research.78.cdx`, `research.78.cld`, `research.78.grk`, `research.78.mus`, `research.78.gem` dependencies, matching by `wait_name` and the canonical research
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
   agent `research.78.linker` publishes it from your report.

5. After the write succeeds, register the consolidated report as a durable snapshot so
   the linker agent, `research.78.linker`, can find it:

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

I'll consolidate the five research reports and add my own research. Let me start by opening the research repo and loading the required memory-read skill.

Now let me read the decisions roster (required before research), relevant glossary terms, and the TUI memory note in one batch.

Now let me read all five research reports through their canonical references.

Three reports read — they largely converge on `Ctrl+S` inside the inputs panel plus a composer `g`-prefix entry point. Now the remaining two.

The gem report is large; let me read the full persisted output.

All facts verified. Now I'll load the Mermaid skill since I plan to carry an adapted diagram into the consolidated report, and set up the target directory with the report moves in parallel.

Now let me draft and render the figure for the consolidated report.

The figure renders at 88.2% fit (above the 75% floor). Let me review the PNG visually.

The figure is clean and answers its question standalone. Now I'll write the consolidated report.

Now register the consolidated report as a durable snapshot for the linker agent.

No duplicates. Now the recent-task sweep and in-progress epic check.

No duplicates in the sweep. The epic list is huge — let me extract just the epic titles to check for a causally related epic.

No epic has a causal link to this pre-existing composer bug. Let me check the bug task type's required fields, then create the bead.

All deliverables are complete. Now I'll declare the turn through `/sase_final`.

Consolidation complete. The consolidated report is at `202612/composer_placeholder_fill_keymap/composer_placeholder_fill_keymap__final.md` in the research repo, registered as `file:explicit:dae94cbd7503346296d7a288`, with all five swarm reports moved alongside it under the `composer_placeholder_fill_keymap` stem (suffixes preserved; the host commits the moves after this turn).

**The consolidated recommendation:** build the feature as a dual-entry, one-engine design —

- **`Ctrl+S` inside the Prompt Inputs panel** = "Apply to draft": writes every non-empty, non-literal raw `<tag>` value back into the mounted composer and launches nothing. This is your requested keymap, and it works there precisely because the panel shadows the composer — `Ctrl+S` is confirmed unbound in the modal, and it matches SASE's ~20 other "commit this form without running anything" modals. It also gives the two-beat rhythm your workflow wants: `Ctrl+S` (fill) → `Ctrl+S` (stash).
- **`g<` / `Ctrl+G <` in the composer** opens the same panel in a fill mode that can never launch. Your original single-door design would force you to declare launch intent (Enter → chooser → possibly a TODO warning) just to edit text, and launches an agent by accident if no live tag remains. The swarm split 2–2 between `g<` and `gi`; I verified both are free and picked `g<` because it mirrors the tag glyph like `g-`/`g=` mirror theirs, while vim's `gi` (resume insert) is real muscle memory worth not shadowing — your veto welcome.

**Adjustments to your requirements, called out:** partial fill is required (empty field = leave the tag; an explicit empty string would *delete* it in the Rust engine); scope is raw `<...>` tags only, never declared `input:` frontmatter (the launch renderer strips `input:` and can't partially render Jinja — probe-verified); no auto-stash, no history write; write-back is per-pane, in place, and undoable via the existing `gf` rewrite primitive. No sase-core changes at all — the Rust `substitute_raw_placeholders` already does partial, literal-zone-safe replacement.

**Two things discovered along the way:**
1. A **pre-existing data-loss bug**: `g<enter>` on a multi-pane stack removes the pane *before* the input panel opens, so Esc silently loses it. Three researchers traced it independently and I re-verified the removal order on master. The recommended fix (defer removal until launch acceptance) is a prerequisite for the feature, but the bug bites today — I filed it as **`sase-1w4`** (bug, medium, ready).
2. The report also recommends retiring the submit chooser's `ctrl+s` → "Submit all" alias as its own small compat change (it's the one spot where `Ctrl+S` means *launch*), and flags the structural alternative for agent-produced filenames — `%wait:<producer>` + `{{ agents[...].plan_file/.artifacts }}` — as a complement, not a replacement, since it gives up pre-launch review.

Open questions left for you in the report: `g<` vs `gi`, the chooser-alias retirement, and the priority of the phase-2 stash-tab in-place fill (the true one-step "update my stashed prompt").
