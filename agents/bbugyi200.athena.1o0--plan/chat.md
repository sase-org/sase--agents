# Chat History - ace-run (1o0--plan)

- **TIMESTAMP:** 2026-12-17 14:55:19 EST
- **MODEL:** agy/gemini-4-neon-xhigh
- **AGENT:** 1o0--plan

**Plan:** /home/bryan/.sase/plans/202612/fix_composer_artifact_ref_highlighting.md


## Proposed Plan Preview

*Plan submitted for review.*

**Plan file:** `/home/bryan/.sase/plans/202612/fix_composer_artifact_ref_highlighting.md`

> # Fix Prompt Composer Artifact-Ref Scanner and Highlighting Bug
> ## Problem
> In the prompt composer (`PromptTextArea`), typing a macro call whose arguments contain a
> model alias (`@xxl`) before a `::` body delimiter or any later `:` — for example:
> ```text
> +dev #research_swarm(lead_model=@xxl,gemini=true,image=true,image_model=codex/gpt-6.3-astra)::
> ```
> highlights the entire span
> `@xxl,gemini=true,image=true,image_model=codex/gpt-6.3-astra):` in red-underlined
> `artifact_ref.error`, wiping out all macro argument syntax highlighting between `@xxl`

*See full plan file for details.*

## Prompt

#gh:gh_sase-org__sase Can you help me complete the work associated with the ^fix-composer-hightlights task in the ~/bob/sase.md file? Think this through thoroughly and create a plan using your `/sase_plan` skill. Choose and author the appropriate
tier, validate and revalidate until it passes, then submit it with `sase plan propose` (as the skill instructs)
before making any file changes.
 %m:@xlarge

## Response

I diagnosed the `^fix-composer-hightlights` syntax highlighting bug from [sase.md](file:///home/bryan/bob/sase.md#L108-L109) and its screenshot ([20261217_144000.png](file:///home/bryan/bob/img/20261217_144000.png)), authored and validated a `medium` tale plan, and staged it for approval with `sase plan propose`.

### Root Cause
In `+dev #research_swarm(lead_model=@xxl,gemini=true,image=true,image_model=codex/gpt-6.3-astra)::`, the entire span `@xxl,gemini=true,image=true,image_model=codex/gpt-6.3-astra):` renders in red-underlined `artifact_ref.error`:
1. **`sase-core` scanner (`scan_artifact_refs`)**: [scanner.rs](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_12/sase/repos/linked/sase-core/crates/sase_core/src/artifact_ref/scanner.rs#L24-L91) accepts `=` as left context, greedily scans from `@xxl` through `::`, stops `trim_candidate_end` at the first `:` (`colon_count == 1`), and slices `kind = "xxl,gemini=true,image=true,image_model=codex/gpt-6.3-astra)"` without validating the canonical `[a-z][a-z0-9_-]*` kind grammar in [mod.rs](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_12/sase/repos/linked/sase-core/crates/sase_core/src/artifact_ref/mod.rs#L1250-L1264). It still emits that malformed candidate (`[32, 93)`), which causes [highlight.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_12/src/sase/macro/highlight.py#L275-L286) to drop the `macro.arg_value*` spans and [_artifact_ref_highlight.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_12/src/sase/ace/tui/widgets/_artifact_ref_highlight.py#L168-L185) to paint `artifact_ref.error` across the whole argument list.
2. **Adjacent right-boundary scanner bugs**: The same scanner also misclassifies `@src/app.py:42`, swallows `,b=...` in compact macro arguments (`#foo(a=@plan:one.md,b=2)`), keeps a bogus trailing `:` on `#foo(a=@file:src/a.py)::` / `@file:src/a.py:`, swallows unmatched closing delimiters (`}`, `]`, `>`), and fails to bound unquoted `#fragment` suffixes on quoted refs (`#work(@plans:"quoted payload.md"#L12)`).
3. **TUI presentation precedence**: `_presentation()` in [artifact_ref_syntax.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_12/src/sase/ace/tui/util/artifact_ref_syntax.py#L386-L396) checks `not candidate.well_formed` before `known_kinds is None` and `candidate.kind not in known_kinds`, flashing red errors on unknown-kind prose (e.g., `@alice: hello`) and cold caches despite launch validation and LSP diagnostics ignoring unknown kinds.

### Proposed Plan
- **Plan**: [sase_plan_fix_composer_artifact_ref_highlighting.md](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_12/sase_plan_fix_composer_artifact_ref_highlighting.md) (`tier: tale`, `size: medium`)
- **Validation**: Passed `sase plan validate` with 0 errors and 0 warnings.
- **Submission**: Staged via `sase plan propose` (`staged_ref: d6d127fc-7459-4659-b4ca-283885dc0c50`), with `sase final context` confirming no repository commit declaration is required.
