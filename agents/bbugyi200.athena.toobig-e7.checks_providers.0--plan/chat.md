# Chat History - ace-run (toobig-e7.checks_providers.0--plan)

- **TIMESTAMP:** 2026-12-29 00:08:23 EST
- **MODEL:** agy/gemini-4-neon-xhigh
- **AGENT:** toobig-e7.checks_providers.0--plan

# Monitor handoff

This agent delegated the remaining work to a monitor turn.
Monitor ID: tsas8a0wjdhe
Inspect with: sase monitor show tsas8a0wjdhe
Monitor turn: toobig-e7.checks_providers.0--mon
Directory: /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23

Command:

```sh
just check
```

Reason:

Verify provider doctor checks split before host completion


## Prompt

%id:toobig-e7.checks_providers.0
%clan(toobig-e7, tribe=chop, summary=[[[bold #D75FFF]◆ TOOBIG SPLIT · 1 OF 4 FILES[/bold #D75FFF]
[bold #87D7FF]MISSION[/bold #87D7FF]
[dim #D7D7FF]Decompose oversized Python modules into focused, reviewable units[/dim #D7D7FF]
[dim #D7D7FF]without changing behavior.[/dim #D7D7FF]

[bold #87D7FF]TARGETS[/bold #87D7FF]
[#87D7FF]• 703  src/sase/reboot/facts.py cooled[/#87D7FF]
[#87D7FF]• 701  src/sase/doctor/checks_providers.py[/#87D7FF]
[#87D7FF]• 820  tests/fakey/_reboot_harness.py[/#87D7FF]
[#87D7FF]• 712  tests/ace/tui/visual/test_ace_png_snapshots_agents.py[/#87D7FF]

[dim #A8A8A8]2 scan roots · limits 1,000 / 850 / 700 · floor 700 · worst-first[/dim #A8A8A8]]])
%model:@medium
%auto
%queue(capacity=5)
#gh:gh_sase-org__sase Can you help me split the `src/sase/doctor/checks_providers.py` file into multiple files? Use your best
judgment, but keep every resulting file at 500 lines of code or fewer.

Preserve behavior and the original module's public import path. A facade may re-export
public names, but never `_private` names. Never import a `_`-prefixed name across the
new modules. If more than one new module needs a helper, give it a public name inside an
already-private (`_`-prefixed) module; move a helper used by only one other module into
that module instead. Keep test monkeypatch targets working, or retarget the tests. When
a helper is used by only one production module, keep its name `_`-prefixed even if tests
use it: update those tests to exercise the behavior through the owning module or
retarget their import/monkeypatch instead of preserving a public alias for the test.

Before finishing, run `just _lint-symvision`, `just _lint-mypy`, and `just _lint-toobig`
individually. If `_lint-symvision` reports that the linked `sase-bob` checkout is
missing, open it with `sase repo open sase-bob` and rerun the lint. Fix every issue in a
file the split touched, even if an earlier `just check` stage is already red. Then run
`sase tool run check`.

## Response

Split [checks_providers.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23/src/sase/doctor/checks_providers.py) (701 lines) into focused modules, keeping every file well under the 500-line limit while preserving behavior and public import paths:

### Changes

- **Facade ([checks_providers.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23/src/sase/doctor/checks_providers.py), 87 lines):** Kept `provider_check_specs` and re-exported public shared helpers (`optional_str`, `providers_from_payload`, `setup_hint`) in `__all__`; removed all private aliases and `_check_llm_*` pass-through wrappers.
- **Private shared helpers ([_providers_common.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23/src/sase/doctor/_providers_common.py), 223 lines):** Extracted multi-module helpers (`RERUN_LLM_DEFAULT`, `selection_context`, `providers_from_payload`, `provider_readiness_rows`, `provider_readiness`, `format_readiness_details`, `format_selection`, `setup_hint`, `format_setup_hint`, `format_setup_hint_dict`, `optional_str`) with public names inside a private module; kept single-module helpers (`_PROVIDER_SETUP_FALLBACKS`, `_format_readiness_detail`, `_provider_path_env`, `_resolve_executable`) private.
- **CLI shadow check ([checks_providers_cli_shadow.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23/src/sase/doctor/checks_providers_cli_shadow.py), 114 lines):** Extracted `check_llm_cli_shadow` and `_cli_shadow_details`.
- **Usage cache check ([checks_providers_usage.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23/src/sase/doctor/checks_providers_usage.py), 254 lines):** Extracted `check_llm_usage` and its private usage formatting/aggregation helpers.
- **Sibling provider check modules:** Updated [checks_providers_registry.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23/src/sase/doctor/checks_providers_registry.py) (131 lines), [checks_providers_default.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23/src/sase/doctor/checks_providers_default.py) (189 lines), and [checks_providers_auth.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23/src/sase/doctor/checks_providers_auth.py) (298 lines) to import shared helpers from `_providers_common` and `llm_registry` directly, eliminating circular imports and cross-module `_`-prefixed imports; moved single-owner constants/helpers (`_metadata_list`, `_AUTH_NOT_VERIFIED`, `_setup_hints_for`, `_first_provider_setup_step`, `_AUTH_EVIDENCE_ONLY`, `_RERUN_LLM_AUTH`) into their owning modules and removed dead `_check_llm_*` aliases.
- **Tests:** Retargeted imports and monkeypatches to the owning modules in [test_checks_providers.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23/tests/doctor/test_checks_providers.py), [test_checks_providers_auth.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23/tests/doctor/test_checks_providers_auth.py), [test_checks_providers_default.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23/tests/doctor/test_checks_providers_default.py), [test_checks_providers_usage.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23/tests/doctor/test_checks_providers_usage.py), and updated [test_muse_provider_identity.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23/tests/llm_provider/test_muse_provider_identity.py) to test Muse setup fallback via `setup_hint("muse")`.

### Verification

- Opened linked `sase-bob` via `sase repo open sase-bob` after initial `_lint-symvision` reported missing `sase-bob` external repo references.
- `just _lint-symvision`: passed (`All public/private classes/functions are used properly!`).
- `just _lint-mypy`: passed (0 issues across 7,357 + 112 files).
- `just _lint-toobig`: passed (`checks_providers.py` no longer exceeds the info limit; all resulting files are 87–298 lines).
- `just _lint-ruff`, `just fmt-check`, `just lint-keep-sorted`: passed.
- Targeted pytest (`106 passed`): `tests/doctor/test_checks_providers*.py`, `tests/doctor/test_checks_deep.py`, `tests/fakey/test_provider.py`, `tests/llm_provider/test_muse_provider_identity.py`, `tests/llm_provider/test_usage_pacing_alerts.py`, `tests/main/test_doctor_command.py`.
- Full `just check` (escalated to full suite due to `core-identity-changed` and queued behind busy host check slots): staged via prepared host-completion monitor `tsas8a` (`file:explicit:38cd94727402007c64b7d587`, reserved tool run `d4bdf8ee9fc76129b31eb2f341f067e8`) to run `sase tool run check` and complete host commit on pass / no-new failures.
