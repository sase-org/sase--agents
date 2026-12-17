# Chat History - ace-run (1nw--plan)

- **TIMESTAMP:** 2026-12-17 14:00:53 EST
- **MODEL:** agy/gemini-4-neon-xhigh
- **AGENT:** 1nw--plan

**Plan:** /home/bryan/.sase/plans/202612/fix_grok_usage_window.md


## Proposed Plan Preview

*Plan submitted for review.*

**Plan file:** `/home/bryan/.sase/plans/202612/fix_grok_usage_window.md`

> # Restore Grok subscription usage-window eligibility
> ## Context and root cause
> Task `~/bob/sase.md#^fix-grok-usage-window` ("Grok should still have its usage window
> configured!", referencing epic `sase-1zt`) was triggered immediately after `sase-1zt`
> ("Route size aliases through Gemini and trial Carbon on research leads") landed on
> 2026-12-17:
> 1. `eligible_usage_providers()` in `src/sase/llm_provider/usage/_refresh_eligibility.py`
>    selects a registered, non-hidden, probe-capable, CLI-ready provider only when
>    `settings.provider_enabled(name)` is true **and** the provider is either in
>    `_referenced_provider_ids()` (default model, epic landers, effective built-in

*See full plan file for details.*

## Prompt

#gh:gh_sase-org__sase Can you help me complete the work associated with the ^fix-grok-usage-window task in the ~/bob/sase.md file? Think this through thoroughly and create a plan using your `/sase_plan` skill. Choose and author the appropriate
tier, validate and revalidate until it passes, then submit it with `sase plan propose` (as the skill instructs)
before making any file changes.
 %m:@xlarge

## Response

### Root Cause

When epic `sase-1zt` landed, Phase 2 (`b6790783a9`) removed `grok` from the five shipped size aliases in [models.yml](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_12/src/sase/llm_provider/models.yml) and Phase 4 (`48a5a91a`) removed `astra_or_grok` and `opus_or_grok` from [sase.yml](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_12/sase/repos/linked/chezmoi/home/dot_config/sase/sase.yml).

In [_refresh_eligibility.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_12/src/sase/llm_provider/usage/_refresh_eligibility.py#L16-L80), `eligible_usage_providers()` requires every probe-capable, CLI-ready provider to either appear in `_referenced_provider_ids()` (default model, epic landers, effective built-in aliases, or custom aliases) or be explicitly enabled under `llm_provider.usage_metrics.providers.<name>.enabled: true`. With zero remaining config references to `grok`, `"grok"` dropped out of `eligible_usage_providers()` (`('agy', 'claude', 'codex', 'muse')`), which caused background refreshes, the TUI header usage indicator ([peek.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_12/src/sase/llm_provider/usage/peek.py#L185-L188)), Telegram `/usage` ([usage_windows.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_12/src/sase/integrations/usage_windows.py#L67-L73)), the TUI refresh/usage modals, and `sase doctor -C llm.usage` to stop tracking Grok.

### Proposed Plan

I authored, validated (`0` warnings), and staged a `small` `tale` plan via `sase plan propose` (`sase_plan_fix_grok_usage_window.md`, staged ref `273967c5-df71-4ea9-9579-7a1c48b8c701`) with one embedded `scope` decision:

- **`auth_evidence` (default):** Extract offline credential-path expansion from [checks_providers_auth.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_12/src/sase/doctor/checks_providers_auth.py) into a shared `src/sase/llm_provider/auth_evidence.py`, add `$GROK_HOME/auth.json` parity in [_grok_provider.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_12/src/sase/llm_provider/_grok_provider.py#L69-L73), and update `eligible_usage_providers()` to treat existing local CLI credential files (`auth_evidence.credential_paths`, ignoring `api_key_env_vars` and `auth_not_required`) as eligibility alongside alias references and explicit enablement (while preserving `enabled: false` opt-out and avoiding probes on unrelated `grok` binaries). Includes unit/integration tests and doc updates.
- **`chezmoi_only`:** Keep SASE's existing alias-or-opt-in eligibility rule untouched, set `llm_provider.usage_metrics.providers.grok.enabled: true` in `chezmoi`'s `home/dot_config/sase/sase.yml`, and document the opt-in in [grok.md](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_12/docs/reference/providers/grok.md).

`sase final context -f json` confirmed no finalizer submission is required (`submission_required: false`, clean workspace), and the staged plan approval handoff is ready for review.
