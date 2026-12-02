# Chat History - ace-run (1iu--code)

- **TIMESTAMP:** 2026-12-02 04:59:22 EST
- **MODEL:** grok/grok-4.6
- **AGENT:** 1iu--code

## Prompt

%model:@small
#gh:gh_sase-org__sase @plan:202612/runner_plugin_snapshot.md

The above plan has been reviewed and approved. Implement it now.

%macros_enabled:false
Reviewer decisions for this plan (final · reviewer via ACE):
- supervisor_snapshot = yes (planner default: yes). Implement the "supervisor_snapshot = yes" branch; ignore "supervisor_snapshot = no". Context: "Should monitor supervisors also snapshot `sase_vcs` plugins at boot?".
Implement only the branches selected above.
%macros_enabled:true


## Response

I'll open the plans sidecar, read the approved plan, and implement only the selected `supervisor_snapshot = yes` branch.

I'll open the plans sidecar and pull the approved plan plus the governing decisions.

I'll audit-read the plan artifact and inspect the existing plugin discovery and source-skew code.

I have the plan and call sites. Next I’ll add the snapshot helper, wire it through boot and the three registries, and cover it with tests.

I'll add the helper and wire it through boot, the registries, docs, and tests.

I'll run the new tests first so I can fix failures before `just check`.

Symvision treats `_reset_for_tests` as a dead private symbol, so I’ll drop it and have tests clear the snapshot dicts on the module instead.

Long-lived runners now pin the workspace, VCS, and LLM plugins they booted with, so a mid-run `sase dev update` cannot hide those entry points from later lookups.

**What landed**
- New `src/sase/plugins/entry_point_snapshot.py` records boot-time plugins (first-wins) and serves live metadata while it still has every boot name. If names disappear, it invalidates caches once, then falls back to the boot objects plus any plugins installed later, with one warning per group.
- `preload_post_gate_modules()` snapshots `sase_workspace`, `sase_vcs`, and `sase_llm`. With `supervisor_snapshot = yes`, `preload_host_completion_modules()` snapshots `sase_vcs` only. `SASE_DISABLE_IMPORT_PRELOAD=1` still skips all of that.
- VCS, LLM, and workspace registries now go through `resilient_entry_points`. The `VCSProviderNotFoundError` text is unchanged for real misses.
- Docs under the code-swap lock advisory readers describe the pin and the warning.

**Tests**
- Snapshot helper coverage, source-skew preload recording, and a VCS regression that returns the boot `github` plugin when live `sase_vcs` discovery is empty.
- `sase tool run check` passed (`bdbf00bad9cd6b1ba4012dbf7e886a60`).
- One FlagTriage extend-command fixture date moved from `2026-12-01` (already due today) to `2027-12-01`.
- The scoped-check flake `test_auto_refresh_merge_live_hints_and_warmup_release_obsolete_payloads` hit once, passed in isolation, and was corroborated on `sase-1v2`.
