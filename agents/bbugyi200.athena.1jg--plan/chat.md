# Chat History - ace-run (1jg--plan)

- **TIMESTAMP:** 2026-12-03 09:02:34 EST
- **MODEL:** claude/opus
- **AGENT:** 1jg--plan

**Plan:** /home/bryan/.sase/plans/202612/hijack_escalate_soft_disable.md


## Proposed Plan Preview

*Plan submitted for review.*

**Plan file:** `/home/bryan/.sase/plans/202612/hijack_escalate_soft_disable.md`

> # Fix: hijack Escalate refuses soft-disabled providers as if they were hard-disabled
> ## Problem
> Choosing **Escalate** (and likewise Continue / Instruct / Rerun, the other keep-work
> recovery actions) on a hijacked agent fails with an error toast reading "the pinned
> provider is disabled", even when no provider is hard-disabled.
> ## Root cause (confirmed)
> Provider disables have two modes (`src/sase/llm_provider/provider_disable.py`):
> - `hard`: fail-closed. Launches are refused.
> - `soft`: sparing only. Alias routing prefers other members, but the provider stays
>   usable. The Rust routing classifier reports it as `MemberAvailability.SPARING`, not

*See full plan file for details.*

## Prompt

#gh:gh_sase-org__sase I just hijacked an agent session and chose to "Escalate". When I did this, an
error toast appeared saying that the provider was disabled. There are no hard-disabled
providers at the moment. Can you help me diagnose the root cause of this issue and fix
it?

Think this through thoroughly and create a plan using your `/sase_plan` skill. Choose and author the appropriate
tier, validate and revalidate until it passes, then submit it with `sase plan propose` (as the skill instructs)
before making any file changes.
 %m:@xlarge

## Response

There's a second instance of the same pattern in `src/sase/agent/hijack/_recover_prepare.py:375`. Reading that next.

I have the full picture. Writing the plan now.

Plan staged; now finishing the turn through the host finalizer.

I found the cause and wrote a fix plan; it's waiting for your approval and nothing is changed yet.

**Root cause:** the Escalate code treats any provider disable as a hard block and ignores whether it's hard or soft. A soft disable is only meant to make model routing prefer other providers, not to block launches. Right now `claude` and `grok` are both soft-disabled and nothing is hard-disabled. The Escalate preview correctly offered a `claude/...` model, and then the pre-launch check rejected that same model with "the pinned provider is disabled".

I reproduced it against your current settings:
```
_target_available("claude/opus")   -> (False, "provider 'claude' is disabled")
_target_available("codex/gpt-5.5") -> (True, None)
resolved_target_routing("claude/opus") -> SPARING (actual_soft_disable)   # i.e. usable
```

The same mistake is in two places, and both run during every Escalate:
1. `src/sase/agent/hijack/_recover_prepare.py:375`: `provider_disabled = provider in disables`. This produced your toast, during the preparation step.
2. `src/sase/agent/hijack/_recovery_admission_dispatcher.py:401`: `if provider in disables:`, the last check before the new agent is launched. Even with the first one fixed, Escalate would still fail here.

Both are written the same way, so Continue, Instruct and Rerun are blocked too. The rejection message comes from the Rust core (`sase-core`), but the Rust logic is correct: Python hands it a wrong "provider disabled" flag. This got through because every recovery test replaces these two checks with stubs, so neither ever ran against a soft disable.

**The plan** (single agent, small):
- At both places, refuse only when the provider's disable is hard (`disable.is_hard`), the same check `launch_guard.py` already uses. A soft-disabled provider then goes on to the existing availability check, which already treats it as usable but less preferred.
- Hard-disable refusals will say "hard-disabled" so they're easier to understand.
- New regression tests in `tests/test_agent_hijack_recover_soft_disable.py` cover both checks, including one through the real Rust check: soft disable lets the recovery go ahead, hard disable is still refused.
- No `sase-core` changes or wire-format changes are needed.
- Verification: run the related hijack tests, then `sase tool run check`.

The plan is `sase_plan_hijack_escalate_soft_disable.md`, and the coding agent starts once you approve it.
