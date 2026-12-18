# Chat History - ace-run (research.77.gem)

- **TIMESTAMP:** 2026-12-18 08:12:49 EST
- **MODEL:** agy/gemini-4-neon-xhigh
- **AGENT:** research.77.gem
- **PROMPT:** `~/.sase/multi_prompts/202612/gh_sase_org__sase-multiprompt-261218_075711.md`

## Prompt

%id(gem, clan=research.77)
%m:agy/gemini-4-neon-xhigh %q(1.5x, w=0.25)
#gh:gh_sase-org__sase 
You are researcher gem in a 3-researcher swarm.
The other researchers, `research.77.cdx`, `research.77.grk`, are independently investigating the same request and will write their own self-named reports ending in `__cdx.md` and `__grk.md`. Your report will end in `__gem.md`.

Conduct your research independently and form your own conclusions. Do NOT attempt to
locate, open, read, or otherwise consult the other researcher's report from this swarm,
even if it becomes available before you finish. Do not obtain that peer's findings
indirectly through its chat transcript, summaries, or requests to the peer. You may
independently use the same external sources, shared input material, and unrelated prior
research. You may check filenames or file existence to avoid overwriting your own
output, but do not inspect the peer's report contents. If you encounter its filename,
leave the report alone. The lead researcher will read every report and synthesize their
findings after you have all finished.

I want to work the ^allow-l-and-xl-tales task in the ~/bob/sase.md file.

Can you do some research with the goal of helping me decide the best way to implement
this? Also, critique this plan in general. Is this a good idea? Would you take a
different approach? Make any adjustments to the requirements that you think are
justified but clearly call these out. End your analysis with a recommended solution. 
First run `sase repo open research -r "Write this research report"` and use the path it prints as `<research checkout>`. Write this research to a new markdown file under `<research checkout>/202612/`.
Choose a descriptive filename stem yourself, but the filename MUST end with the
`__gem` suffix, i.e. `<stem>__gem.md` (double underscore before the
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

Research is complete and saved to [allow_large_xlarge_tales_and_tale_model_routing__gem.md](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_29/sase/repos/research/202612/allow_large_xlarge_tales_and_tale_model_routing__gem.md) (registered as `file:explicit:cd14d04587d3eae6fd076771`, label `research:202612/allow_large_xlarge_tales_and_tale_model_routing__gem.md`).

### Key Findings

1. **Explicit `model:` on tales is already in the schema and docs — and silently dropped at runtime.**
   - [validate.rs](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_29/sase/repos/linked/sase-core/crates/sase_core/src/plan/validate.rs#L278-L287) already validates top-level `model:` on tales (`"Model for the tale's coder follow-up."`), and [plan_explain.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_29/src/sase/main/plan_explain.py#L58-L59) and `sase/memory/sase_sizes.md` already document it as taking precedence over `size:`.
   - However, [tale_followup_routing.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_29/src/sase/tale_followup_routing.py#L14-L31) hardcodes `phase_model_directive_value(None, size=plan.size)`, silently ignoring `plan.model` across in-process acceptance, plan gate turns, direct CLI approval, and TUI `ApproveOptionsModal`. Two committed tales (`plan:202608/simplify_ci_watch.md` and `plan:202609/sase_14y_2_takeover.md`) already hit this bug.
2. **Allowing `size: large | xlarge` on tales is a conceptual mistake and strictly less capable than fixing `model:`.**
   - It fractures `sase_sizes.md`'s single universal invariant (`xsmall | small | medium` = direct implementation & commit-expected; `large | xlarge` = `#plan` handoff & unstamped).
   - It does not even guarantee an Opus coder (`@xlarge` in [models.yml](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_29/src/sase/llm_provider/models.yml#L386-L390) is the load-balanced pool `(claude/opus@xhigh | agy/gemini-4-neon-xhigh) || codex/gpt-6.3-astra@xhigh`) and cannot reach `@xxlarge` / `claude/claude-fable-5`.
   - Across the `202608`–`202612` corpus (2,523 plans; 6,027 work units), optional `model:` has a 99.7%+ adherence rate (only 15 deliberate uses — including 12 December 2026 direct-execution epic phases using `size: small|medium` + `model: "@xlarge"` or `claude/claude-fable-5`), whereas 73.7% of tales already sit at the `medium` ceiling, making a widened required `size:` field prone to inflation and awkward to guard mechanically.

### Recommended Solution & Requirement Adjustments

- **Recommended (Option A — pure `sase`, no `sase-core` release):**
  1. **Drop/defer** widening tale `size` to `large | xlarge`; keep `size: xsmall | small | medium` and route Opus / `@large` / `@xlarge` / `@xxlarge` tale coders through frontmatter `model:`.
  2. **Wire `plan.model`** in [tale_followup_routing.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_29/src/sase/tale_followup_routing.py#L31) (precedence: custom prompt `%model` > approval picker/`--model` > frontmatter `model:` > `size:`).
  3. **Surface top-level `model:`** in `PlanDisplay` ([_plan_display_rendering.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_29/src/sase/sdd/_plan_display_rendering.py#L113-L139)), `sase plan show` ([plan_show_render.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_29/src/sase/main/plan_show_render.py#L213-L233)), `PlanApprovalModal`, and live-gate `sase plan approve --dry-run`.
  4. **Fix three latent bugs along the path:** `%model("...")` quoting for space-containing compound expressions (matching [_directive_edit_model.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_29/src/sase/macro/_directive_edit_model.py#L20-L23)), `@effort` splitting in [approve_options_modal.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_29/src/sase/ace/tui/modals/approve_options_modal.py#L43) and `format_model_directive_value`, and author-time host validation of `model:` resolvability in `sase plan validate`/`propose` (without breaking historical archived plans).
  5. **Update** `memory-sase-sizes.template.md` (+ `sase memory init`), `sase_plan.md` (+ redeploy), `plan_explain.py`, and reference docs.
- **Fallback (Option B):** If you still want `size: large | xlarge` directly on tales for prompt ergonomics, Section 6.2 of the report lays out the complete `sase-core` + `sase` checklist (including removing the `Launch`-mode downgrade at [validate.rs](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_29/sase/repos/linked/sase-core/crates/sase_core/src/plan/validate.rs#L910-L924) and updating `_AUTHORED_TALE_SIZES` in [plan_show_render.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_29/src/sase/main/plan_show_render.py#L55)).
