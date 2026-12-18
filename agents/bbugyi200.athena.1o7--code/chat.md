# Chat History - ace-run (1o7--code)

- **TIMESTAMP:** 2026-12-18 06:59:52 EST
- **MODEL:** agy/gemini-4-hydrogen-high
- **AGENT:** 1o7--code

## Prompt

%model:@small
#gh:gh_sase-org__sase @plan:202612/add_grok_back.md

The above plan has been reviewed and approved. Implement it now.

%macros_enabled:false
Reviewer decisions for this plan (final · reviewer via Telegram):
- grok_models = grok46_only (planner default: both). Implement the "grok_models = grok46_only" branch; ignore "grok_models = both". Context: "Which Grok models should return to the shipped size-alias pools?".
Implement only the branches selected above.
%macros_enabled:true


## Response

Implemented the approved `grok_models = grok46_only` branch of `plan:202612/add_grok_back.md`:

### Changes
- **Model manifest ([models.yml](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_21/src/sase/llm_provider/models.yml))**:
  - Restored `grok/grok-4.6@xhigh` into `aliases.medium.target` and `grok/grok-4.6@high` into `aliases.small.target` (before `muse/muse-spark-1.3-contributor`), leaving `aliases.xlarge.target`, `aliases.large.target`, and `aliases.xsmall.target` unchanged.
  - Updated the `providers.grok.supersedes` comment to note that `@large` currently has no Grok member, so `grok-4.6` starts at `@xhigh` on `@medium` and descends to `@high` on `@small`.
- **Documentation**:
  - Regenerated the `model-alias-defaults` table via `just fix` and updated the prose in [models.md](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_21/docs/reference/providers/models.md#L235-L260) to reflect Grok 4.6 on `@medium` and `@small` while `@xlarge` and `@large` stay on Claude, Codex, and Gemini Neon.
  - Updated Grok alias-routing wording in [INSTALL.md](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_21/INSTALL.md#L218), [README.md](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_21/README.md#L78-L83), [llm-invocation.md](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_21/docs/contribute/llm-invocation.md#L135-L143), [directive-syntax.md](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_21/docs/reference/macros/directive-syntax.md#L37), [agent-clis.md](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_21/docs/reference/providers/agent-clis.md#L427-L430), and [grok.md](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_21/docs/reference/providers/grok.md#L22-L26).
  - Left `docs/reference/providers/agy.md`, `docs/reference/providers/routing.md`, and `docs/reference/tui/launch-control-overrides.md` unchanged.
- **Tests**:
  - [test_load_balanced_alias_defaults.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_21/tests/llm_provider/test_load_balanced_alias_defaults.py): updated `_SHIPPED_BALANCED_MEMBERS` and `test_shipped_size_aliases_use_balanced_gemini_pools` to expect Grok 4.6 only on `@medium` and `@small`, leaving `@xlarge`/`@large` tests unchanged.
  - [test_provider_priority_routing.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_21/tests/llm_provider/test_provider_priority_routing.py): kept `@large`/`@xlarge` checks unchanged and added `test_shipped_medium_and_small_honor_grok_priority`.
  - [test_escalation_facade.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_21/tests/test_escalation_facade.py): added `test_grok46_medium_escalates_to_large_via_floor_alias_fallback`.
  - [test_docs_getting_started_providers.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_21/tests/test_docs_getting_started_providers.py): updated the expected comment in `test_macro_model_comments_avoid_overloaded_explicit_only_wording`.
  - [test_llm_provider_usage_limit_disable_enforcement.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_21/tests/test_llm_provider_usage_limit_disable_enforcement.py): added `test_grok_captured_failure_disables_small_pool_member` via a shared `_assert_captured_failure_disables_small_pool_member` helper.

### Verification
- `just fix`: passed.
- `just model-policy-check`: passed (`[model_policy] shipped size-alias policy is valid.`).
- Focused 14-file pytest suite: `136 passed in 13.32s`.
- `sase tool run check`: all formatting, lint, policy, SASE validation, committed plans, and docs build/link stages passed; `test (scoped)` escalated to the non-slow/non-visual suite with `67196 passed, 15 skipped` and `18 failed` solely due to ambient `GIT_EDITOR=false` in the runner environment causing `git rebase --continue` in bead/SDD sync tests to fail. Re-running those affected test modules with `env -u GIT_EDITOR` passed (`69 passed` across the sync/rebase files and `2 passed` in `tests/test_bead/test_epic_launch_collision_chain.py`).
- Submitted final commit declaration via `sase final submit -`.
