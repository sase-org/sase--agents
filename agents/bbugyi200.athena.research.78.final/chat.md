# Chat History - ace-run (research.78.final)

- **TIMESTAMP:** 2026-12-18 09:44:31 EST
- **MODEL:** agy/gemini-4-carbon-high
- **AGENT:** research.78.final
- **PROMPT:** `~/.sase/multi_prompts/202612/gh_sase_org__sase-multiprompt-261218_085256.md`

## Prompt

%clan(research.78, tribe=research, summary=[[[bold]RESEARCH PROMPT:[/bold] I want to work the ^legend-tier task in the ~/bob/sase.md file. I want you to lead the design on this one. Make sure you design this feature so it is intuitive, reliable, and (last but not least) beautiful!

Can you do some research with the goal of helping me decide the best way to implement
this? Also, critique this plan in general. Is this a good idea? Would you take a
different approach? Make any adjustments to the requirements that you think are
justified but clearly call these out. End your analysis with a recommended solution.]]) %id:research.78.final %m:@xxl
%wait:research.78.cdx %wait:research.78.grk %wait:research.78.gem %q(1.5x, w=0.25)
#gh:gh_sase-org__sase 
You are the lead researcher: 3 independent researchers have reported on the request
below, and you will add your own research and merge every perspective into one
consolidated report.

SASE derives your plan's links from the artifacts you read this turn; use
`sase artifact read` for context you actually used.

Research request:

I want to work the ^legend-tier task in the ~/bob/sase.md file. I want you to lead the design on this one. Make sure you design this feature so it is intuitive, reliable, and (last but not least) beautiful!

Can you do some research with the goal of helping me decide the best way to implement
this? Also, critique this plan in general. Is this a good idea? Would you take a
different approach? Make any adjustments to the requirements that you think are
justified but clearly call these out. End your analysis with a recommended solution.

A planning agent, `research.78.plan`, will turn your report into an implementation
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
   in cdx, grk, gem, belonging to this
   dispatch's `research.78.cdx`, `research.78.grk`, `research.78.gem` dependencies, matching by `wait_name` and the canonical research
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
   the linker agent `research.78.linker` and planning
   agent `research.78.plan` can find it:

   sase artifact create -p "<absolute-report-path>" -l "research:<repo-relative-report-path>"

   Use the consolidated report's actual absolute path and its path relative to the
   research repo root, for example `research:202609/<name>/<name>__final.md`. Register
   only the consolidated report, and do not pass `--move`. If registration fails,
   report that failure; do not report the task as fully complete.

Final layout:

```text
<month-dir>/<name>/
├── <name>__cdx.md
├── <name>__grk.md
├── <name>__gem.md
└── <name>__final.md
```

## Response

## Verdict: Build `tier: legend`

Consolidated report written and registered for `research.78.linker` and `research.78.plan`:

- **Consolidated report:** [legend_plan_tier__final.md](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23/sase/repos/research/202612/legend_plan_tier/legend_plan_tier__final.md)
  - Canonical label: `research:202612/legend_plan_tier/legend_plan_tier__final.md`
  - Snapshot ref: `file:explicit:c9f285808eebdfe78c96a767`
- **Organized predecessor reports:**
  - `cdx`: [legend_plan_tier__cdx.md](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23/sase/repos/research/202612/legend_plan_tier/legend_plan_tier__cdx.md)
  - `grk`: [legend_plan_tier__grk.md](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23/sase/repos/research/202612/legend_plan_tier/legend_plan_tier__grk.md)
  - `gem`: [legend_plan_tier__gem.md](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23/sase/repos/research/202612/legend_plan_tier/legend_plan_tier__gem.md)

---

### Summary of Critique & Recommended Architecture

1. **Corpus-proven demand (`decisions:corpus-before-mechanism`):** Out of `5,971` committed SASE plans (`4,614` tales, `1,357` epics), `69` epics (`5.1%`) spawned `>= 2` child epics, and all `4` historical plans authored upfront with `>= 2` `xlarge` phases (`sase-m9`, `sase-1tz`, `sase-1rq`, and `sase-1yx`) were intentional multi-epic programs. Unlike commit `1815d551553a`'s deleted `BeadTier.LEGEND` / `epic_count` system, `tier: legend` should layer strictly over the existing epic phase DAG rather than introducing a second runtime.
2. **Zero bead-schema or cross-client gate breakage:**
   - **Bead storage:** Map legends to `IssueType.PLAN` + `BeadTier.EPIC` (verified in [wire.rs](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23/sase/repos/linked/sase-core/crates/sase_core/src/bead/wire.rs): `BeadTierWire` is a closed serde enum, so adding a variant would break un-upgraded hosts). Project `tier: legend` onto TUI Beads and `sase bead read` via `cached_plan_tier`.
   - **Gate transport & autonomy:** Reuse `EpicApproval` / `epic_plan` gate transport with `payload.authored_tier = "legend"` and `action_data.plan_tier = "legend"` (keeping `sase-telegram` and `mobile_api_v1.json` working on day 1 and pinning `e` in-modal edits strictly to `"legend"`), while evaluating autonomy in `sase-core` under `gate_kind = "legend_plan"` in `PRIVILEGED_KINDS` (`ask`) and `escalation.floors.legend_plan = "@xlarge"`.
   - **Delegated phase-close bug fix:** Extend [close_remove.rs](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23/sase/repos/linked/sase-core/crates/sase_core/src/bead/mutation/close_remove.rs#L688-L712) so `IssueTypeWire::Phase` parents auto-close as `Done` (`"delegated work landed"`) only when the child `Plan` resolves `Done` (preventing a `Canceled` child epic from marking a legend phase complete).
3. **Explicitly called-out adjustments to `^legend-tier`:**
   - **Require `>= 2` `xlarge` phases** (validator error in `authoring`/`archived` modes; non-`xlarge` phases remain freely allowed).
   - **Upgrade `phases[].description` to required** on all legend phases; reject redundant `summary` or `phases[].plans: epic` YAML keys.
   - **Two-layer, plugin-independent `research:` contract:** Accept a scalar string or 1–5 unique list of canonical non-plan document/file artifact refs (`research:...`, custom `<doc>:...`, `file:...`, `attachment:...`) or safe repo-relative paths (`docs/...`); reject `plan:`/operational refs, `@` prefixes, URLs, and same-turn self-created/dirty files; auto-derive `plan:<rel> derives-from <ref>` links and display `RESEARCH` in `sase bead read` on both the legend bead and every child phase bead.
   - **Ban nested legends** inside `phase` or `plan` beads, and **park unplanned child epics** proposed by non-`xlarge` legend phases for human review.
4. **Visual & UX design:**
   - **Palette & glyphs:** Mythic orange **`#FF8700`** (`7.22∶1` AAA contrast on `#1a1a1a`, completing *Tale `#FFD75F` → Epic `#AF87FF` → Legend `#FF8700`*), collision-free 1-cell glyph **`✵`**, and notification badge **`📜` `[legend]`**.
   - **Promised epics vs. supporting work + `R` quick-preview:** Separate `xlarge` epic phases from support phases (`4 epics (XL) · 7 support phases · 6 waves` at review; `2/4 epics landed · 5/7 support done` live), surface effective child-epic autonomy policy in `✵ Legend Review`, and bind `R` inside [plan_approval_modal.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23/src/sase/ace/tui/modals/plan_approval_modal.py) to open `research:` in `PreviewPanelModal` without losing scroll offset or decision drafts.

### Recommended Defaults for Open Plan Decisions (`research.78.plan`)

1. **`research:` locator grammar:** Accept canonical non-plan document/file artifact refs plus safe repo-relative file paths; reject `http(s)://` URLs.
2. **Anti-self-creation enforcement:** Hard error at `sase plan propose` on same-turn created/dirty targets, plus require an audited `sase artifact read` for artifact refs in agent turns.
3. **Unplanned child epic from a `large` support phase:** Allow nested under the support phase (outside the promised `xlarge` epic denominator), forcing human gate review (`ask`).
4. **`R` research quick-preview in `PlanApprovalModal`:** Include in v1.
5. **Memory updates (`sase_sizes.md`, `sase_beads.md`):** Author as opt-in memory decisions defaulting to `no` per the `#research/plan` memory carve-out.
