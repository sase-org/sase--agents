# Chat History - ace-run (1o6--plan)

- **TIMESTAMP:** 2026-12-18 06:26:12 EST
- **MODEL:** agy/gemini-4-neon-xhigh
- **AGENT:** 1o6--plan

**Plan:** /home/bryan/.sase/plans/202612/plugin_config_schema.md


## Proposed Plan Preview

*Plan submitted for review.*

**Plan file:** `/home/bryan/.sase/plans/202612/plugin_config_schema.md`

> # Plugin Config Schema Composition and `bob_sase` Schema Support
> ## Problem Statement
> Installing `sase-bob` (or configuring `bob_sase:` in `~/.config/sase/sase.yml` /
> `sase_*.yml`) currently breaks config validation in two places:
> 1. **SASE Config Center, Launch, and AXE editors**: `src/sase/config/sase.schema.json`
>    sets root `"additionalProperties": false` and has no awareness of top-level keys
>    contributed by `sase_config` plugins. Whenever `plugin:bob_sase` or user/overlay
>    layers supply `bob_sase:`, Rust `sase_core::config::validate_config` emits
>    `error [additional_property] path=bob_sase: property \`bob_sase\` is not
>    allowed`. Because `EditPlanResult.is_valid`is`False`, every TUI config write modal (including Launch model-alias edits, effort/runner-limit/threshold edits, Config Center edits, and AXE entry edits) disables write confirmation and only offers `esc:

*See full plan file for details.*

## Prompt

#gh:gh_sase-org__sase Can you help me complete the work associated with the ^fix-bob-sase-valid task in the ~/bob/sase.md file? Think this through thoroughly and create a plan using your `/sase_plan` skill. Choose and author the appropriate
tier, validate and revalidate until it passes, then submit it with `sase plan propose` (as the skill instructs)
before making any file changes.
 %m:@xlarge

## Response

I investigated `^fix-bob-sase-valid` from [sase.md](file:///home/bryan/bob/sase.md#L153-L155) and [20261218_060910.png](file:///home/bryan/bob/img/20261218_060910.png), validated a `medium` `tale` plan, and staged it with `sase plan propose` (no repository files were modified).

### Root Cause
- [sase.schema.json](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_18/src/sase/config/sase.schema.json#L1-L7) enforces root `"additionalProperties": false` and only knows core keys.
- `sase-bob` contributes a top-level `bob_sase:` section via the `sase_config` entry point ([default_config.yml](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_18/sase/repos/linked/sase-bob/src/bob_sase/default_config.yml#L7-L58)), and your user/athena configs ([sase.yml](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_18/sase/repos/linked/chezmoi/home/dot_config/sase/sase.yml#L25-L31), [sase_athena.yml](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_18/sase/repos/linked/chezmoi/home/dot_config/sase/sase_athena.yml#L247-L253)) configure it.
- Because `load_config_schema()` does not compose plugin schemas, Rust `sase_core::config::validate_config` reports `property \`bob_sase\` is not allowed`, blocking all Config Center / Launch / AXE edit modals (disabling write confirmation).
- Likewise, `sase path config-schema` ([_dispatch_remaining.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_18/src/sase/main/_dispatch_remaining.py#L84-L93)) returns the static bundled schema to `sase-nvim`'s `yamlls` ([sase_yamlls.lua](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_18/sase/repos/linked/sase-nvim/plugin/sase_yamlls.lua#L71-L77)), causing the same LSP error and no completion/hover docs for `bob_sase.*`.

### Proposed Plan Summary (`tier: tale`, `size: medium`)
1. **`sase` — Generic `sase_config` plugin schema composition** (citing `decisions:plugin-commands`, `decisions:rust-core-required`, `decisions:corpus-before-mechanism`):
   - Allow `sase_config` plugins to ship an optional Draft-07 `config.schema.json` alongside `default_config.yml`.
   - Validate and compose plugin top-level properties (plus namespaced local `#/definitions`) into `load_config_schema()` with core/reserved/plugin collision protection, `SASE_DISABLE_PLUGIN_CONFIG` isolation, and cache invalidation on `clear_config_cache()`.
   - Materialize the composed Draft-07 schema atomically under `~/.sase/plugins/config_schema/sase.schema.<digest>.json` when plugin schemas are active (falling back to the bundled path when none are) and serve it from `sase path config-schema` so `yamlls` picks it up automatically with no `sase-nvim` or `sase-core` changes.
   - Surface broken or colliding plugin schemas as warnings in `ConfigInventory.diagnostics` and `sase doctor -C config.layers`, update plugin docs, and add full test coverage.
2. **Linked `sase-bob` — `bob_sase` schema & contract tests**:
   - Ship `src/bob_sase/config.schema.json` mirroring every key, type, constraint, default, and description in [config.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_18/sase/repos/linked/sase-bob/src/bob_sase/config.py) and [default_config.yml](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_18/sase/repos/linked/sase-bob/src/bob_sase/default_config.yml).
   - Add key-parity unit tests in `tests/test_config.py` and end-to-end contract tests in `tests/test_entry_points.py` covering `load_config_schema()`, `build_config_inventory()`, `plan_config_edit()`, and `sase path config-schema`.
3. **Embedded Plan Decision (`schemaless_plugin_keys`)**:
   - Default `strict`: require plugins introducing custom top-level keys to ship `config.schema.json`; alternative `fallback`: synthesize an open fallback schema from plugin `default_config.yml` when `config.schema.json` is absent.

The plan passed `sase plan validate` with 0 warnings and is staged for approval (`sase final context` confirmed no commit declaration is required).
