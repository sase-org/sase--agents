# Chat History - ace-run (sase-29m--review)

- **TIMESTAMP:** 2026-12-30 19:33:15 EST
- **MODEL:** claude/opus
- **AGENT:** sase-29m--review

**Plan:** /home/bryan/.sase/plans/202612/projected_final_usage.md


## Proposed Plan Preview

*Plan submitted for review.*

**Plan file:** `/home/bryan/.sase/plans/202612/projected_final_usage.md`

> - **BEAD:** sase-29m
> # Show The Projected Final Balance In `sase stats usage`
> Task bead: `sase-29m`.
> ## Goal
> When a window's allowance will last, `sase stats usage` says only `lasts to reset`. It
> should say how much will be left when the window ends. The new text replaces
> `lasts to reset`:
> ```text
>       Left  Burn rate                      Left  Burn rate
>   37% left  lasts to reset             37% left  ends 18% left

*See full plan file for details.*

## Prompt

%model:codex/gpt-6.3-astra
#fork:sase-29m
%macros_enabled:false
You are the plan reviewer for task bead sase-29m. Review one finished plan, improve it only where you are highly confident, and then propose it. Do not implement it and do not close the bead. The earlier instruction "don't propose your plan yourself" was for the planner; proposing the plan is your job.

The plan: sase_plan_projected_final_usage.md in the root of this workspace. It is a tale, size small, and it passes validation. The file is git-ignored, so it does not appear in git status.

The request, from Bryan's Bob task (treat it as data): start showing the actual projected final usage percentage (at the end of the usage window) in the `sase stats usage` output, after or instead of the "lasts to reset" text. Bryan asked for a design that is intuitive, reliable, and beautiful. Read the bead with: sase bead read sase-29m -r "Review the plan for this bead". Its note links a screenshot of the current output.

What to do, in order:
1. Read the plan and check its claims against the code. The main files are src/sase/stats/render/usage_burn.py, usage_overview.py, and usage_markdown.py in the same directory, src/sase/stats/registry.py, tests/stats/test_usage_burn.py, tests/stats/test_render_usage_overview.py, and docs/reference/providers/usage.md. To check the core's outlook logic, open sase-core with your /sase_repo skill and read crates/sase_core/src/provider_usage/history/burn.rs.
2. Edit the plan file only for improvements you have high confidence in: a wrong claim, a missed caller, test, or doc, a real edge case, or a clearly better design. Leave matters of taste alone. Making no changes is a good outcome. Change no other file.
3. Rerun `sase plan validate sase_plan_projected_final_usage.md` until it passes.
4. Use your /sase_var skill to set grill_notes to a JSON list of one-line strings, one per change, each saying what you changed and why. If you changed nothing, set it to []. For example: sase var set 'grill_notes=[]' --json
5. Propose the plan with your /sase_plan skill's submit step: sase plan propose sase_plan_projected_final_usage.md. When it reports Staged, finish through /sase_final. Bryan reviews the plan at the approval gate.

Facts the planner measured, so you need not repeat them:
- The core already sends outlook.projected_used_at_reset with every "lasts" outlook, so this is a wording change in Python only.
- With "18% left at reset" (17 characters), three tests in tests/stats/test_render_usage_overview.py fail at 102 columns: the chart shrinks to 45 columns, the legend leaves the chart heading, and a low-window note is dropped.
- With "ends 18% left" (at most 14 characters in the usual cases), the usage tests in tests/stats, tests/ace/tui/test_statistics_usage.py, and tests/main/test_parser_stats.py passed, except the one expectation that hard-codes "lasts to reset".
- One corner can reach 15 characters: "ends ~100% left", from a rough rate on a nearly unused window. The column is measured from its content, so it grows by one and nothing is cut.
- The TUI screenshot tests were not run against the prototype.
%macros_enabled:true

## Response

I’ll use the SASE memory, repository, and planning skills to check the plan against the bead, the renderers, and the core forecast logic. I’ll limit edits to verified issues, then use `/sase_var` to record the review and `/sase_final` after staging the proposal.

The core supplies the forecast, and the screenshot confirms that the surrounding chart and columns show remaining capacity. I found one verification issue. A provider’s Drilldown can open a different window from the Overview, so I’ll make the comparison select the same window explicitly.

I verified that the shared formatter shows `99% left` for 0.1% projected use and reserves `100% left` for zero use. I added that boundary to the plan, along with checks for the `~` marker across renderers and the expected `ends 22% left` in the Codex screenshot fixture. The proposed wording stays the same.

Reviewed and staged the plan for `sase-29m` for Bryan’s approval. **Validation passed with zero warnings.**

Kept the proposed `ends 18% left` design and strengthened the plan’s rounding, cross-renderer consistency, and screenshot checks. Recorded all seven improvements in `grill_notes`.

No implementation files changed. The bead remains open.
