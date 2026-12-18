# Chat History - ace-run (1o7--plan)

- **TIMESTAMP:** 2026-12-18 06:28:48 EST
- **MODEL:** agy/gemini-4-neon-xhigh
- **AGENT:** 1o7--plan

**Plan:** /home/bryan/.sase/plans/202612/add_grok_back.md


## Proposed Plan Preview

*Plan submitted for review.*

**Plan file:** `/home/bryan/.sase/plans/202612/add_grok_back.md`

> # Restore Grok models to shipped size-alias pools
> Add Grok back to SASE's shipped size-alias pools in `src/sase/llm_provider/models.yml`
> while keeping every Gemini Neon, Hydrogen, and Carbon change landed by epic `sase-1zt`
> (see `plan:202612/gem_over_grok.md`). Keep Muse Contributor membership, `@xsmall`,
> provider tier defaults, Antigravity advisories, and the executable policy rules in
> `src/sase/llm_provider/model_policy.py` intact.
> This is a manifest, documentation, and test retune in `sase` only. Runtime selection,
> multi-candidate last-resort fallback (`(A | B) || C || D`), `supersedes` effort descent,
> and `sase-core` capability-rung escalation already support these selectors without
> production Python or Rust changes, respecting `decisions:rust-core-required` and

*See full plan file for details.*

## Prompt

#gh:gh_sase-org__sase Can you help me complete the work associated with the ^add-grok-back task in the ~/bob/sase.md file? Think this through thoroughly and create a plan using your `/sase_plan` skill. Choose and author the appropriate
tier, validate and revalidate until it passes, then submit it with `sase plan propose` (as the skill instructs)
before making any file changes.
 %m:@xlarge

## Response

I created, validated, and staged a `tale` (`size: small`) plan for `^add-grok-back` at [sase_plan_add_grok_back.md](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_21/sase_plan_add_grok_back.md) via `sase plan propose` (`PlanApproval` handoff staged; no tracked files modified).

### Plan Summary

- **Scope (`sase` only):** Restore Grok to the shipped size-alias pools in [models.yml](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_21/src/sase/llm_provider/models.yml) while keeping all Gemini Neon, Hydrogen, and Carbon changes from `sase-1zt`, Muse Contributor membership, `@xsmall`, and `model_policy.py` intact. No Rust core, runtime Python, memory, or visual PNG snapshot changes are needed; `sase-research-artifacts` and `chezmoi` remain out of scope.
- **Embedded decision (`grok_models`):**
  - **`both` (default):** Restore `grok/grok-4.7@xhigh` on `@large` and `@xlarge`'s last-resort tail after Astra (`(claude/opus@xhigh | agy/gemini-4-neon-xhigh) || codex/gpt-6.3-astra@xhigh || grok/grok-4.7@xhigh`), plus `grok/grok-4.6@high` on `@medium` and `grok/grok-4.6@medium` on `@small` — matching the task note's plural "the Grok models", `decisions:size-alias-effort-ladder`, and same-provider escalation.
  - **`grok46_only`:** Add only `grok/grok-4.6@xhigh` to `@medium` and `grok/grok-4.6@high` to `@small`, leaving `@large` and `@xlarge` without Grok (escalating Grok runs cross providers via `floor_alias_fallback`).
- **Docs & tests:** Regenerate [models.md](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_21/docs/reference/providers/models.md) with `just fix`, refresh the handwritten provider/routing docs updated by `sase-1zt`, update the `real_model_alias_defaults` / escalation / priority / usage-limit disable tests, and verify with `just model-policy-check` and `sase tool run check`.
