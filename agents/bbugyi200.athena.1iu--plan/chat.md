# Chat History - ace-run (1iu--plan)

- **TIMESTAMP:** 2026-12-01 20:56:11 EST
- **MODEL:** claude/opus
- **AGENT:** 1iu--plan

**Plan:** /home/bryan/.sase/plans/202612/runner_plugin_snapshot.md


## Proposed Plan Preview

*Plan submitted for review.*

**Plan file:** `/home/bryan/.sase/plans/202612/runner_plugin_snapshot.md`

> # Keep long-lived runners' plugin discovery stable across `sase dev update`
> ## Problem
> On apollo, audit `~/.sase/file_hooks/audit/8207301232c6441f91cfe082.json` recorded a
> `producer_error` from the `finalizer` file-hook producer:
> ```
> VCSProviderNotFoundError: No VCS plugin found for 'bare_git'. Install the plugin package
> that provides a 'bare_git' entry point in the 'sase_vcs' group.
> ```
> Evidence gathered while investigating:
> - The run was agent `bob-cli-sr.5.1.2` (project `bob-cli`, a GitHub repo), commit

*See full plan file for details.*

## Prompt

#gh:gh_sase-org__sase Is this something we can/should fix? If so, use your /sase_plan skill to plan the appropriate changes. See the ~/.sase/file_hooks/audit/8207301232c6441f91cfe082.json file on my apollo machine for context. %m:@xlarge %q:5

## Response

Found one audit entry with the error (out of ~14.5k on apollo). Now checking whether a sase reinstall on apollo happened at that same moment.

Still tracing why the entry point vanished; confirmed sase was reinstalled on apollo ~2.5 min before the error. Now checking Python 3.14's `importlib.metadata` caching.

The runner process (booted 20:32 UTC) outlived a `uv tool` venv recreation at 22:24 UTC. Reproducing that scenario locally to confirm the exact mechanism.

The stdlib recovers fine after venv recreation, so the staleness must come from sase itself. Checking sase's entry-point preload/caching code.

Found an existing "code swap" protection mechanism in `sase dev update`. Reading it to see why it didn't cover the finalizer's plugin lookup.

A `sase dev update` ran 22:24:17→22:38:08 UTC, and the finalizer hit at 22:27:02, mid-swap. Checking the update's step log for what was happening at that moment.

Confirmed the failing call ran inside the long-lived runner process (pid booted 20:32 UTC), mid-`sase dev update`. Checking how often this class of failure shows up across other runner logs.

Live runner processes on apollo also span that swap. Replicating the exact dev-update step (`uv tool install --force --editable` under a running process) locally in an isolated `UV_TOOL_DIR`.

Writing the plan now.

Validation passed. Submitting the plan.

Yes, it's worth fixing, though it's low priority. I've submitted a plan for it; nothing starts until you approve it.

**What happened.** The error came from a commit check that runs inside an agent's long-running runner process, after the agent's turn ends:

- The agent `bob-cli-sr.5.1.2` started its runner on apollo at 20:32 UTC. At 22:24 UTC a `sase dev update` started (it ran until 22:38) and rebuilt the uv-tool environment underneath that still-running process.
- At 22:27 the runner re-checked commit `cb610dd7` for file hooks. Its lookup of installed plugins found neither sase's built-in `bare_git` nor sase-github's `github`.
- Without `github`, it fell back to guessing `bare_git` for what is a GitHub repo. Then it couldn't load `bare_git` either. New processes started during the same window could see both plugins.

**How much it mattered.** Very little this time:
- This is 1 of 14,478 audit records on apollo.
- No hook was skipped. A separate, fresh process had already checked the same commit at 22:24 and found no hook matched it (`9ce4a788…`). So the only harm was a false "❌ file-hook producer failed" notification.
- The risk is broader than this one check, though. The runner looks up its version-control and model plugins fresh on every call. So a `sase dev update` landing during a long turn could also break the runner's commit, push, or PR steps at the end of the turn.

**What I couldn't pin down.** I couldn't reproduce the exact Python behaviour behind the missing plugins. I did confirm that Python's plugin-list cache can go stale when files change within the same timestamp tick on kernels like apollo's 6.8 (9 of 200 tries in a local test), and that clearing the cache fixes it. But that doesn't fully match the apollo timing, so the plan doesn't rely on that explanation.

**The plan** (`sase_plan_runner_plugin_snapshot.md`, small single-agent change):
- **Record plugins at startup.** The runner already loads all its plugins when it starts. The plan saves that list in memory at the same moment.
- **Fall back when plugins disappear.** The version-control, workspace and model plugin lookups would go through one shared helper. It uses the live list while every startup plugin is still visible. If any are missing, it clears Python's cache and looks once more. If they're still missing, it uses the startup list and logs a warning. Ordinary CLI commands behave as they do now.
- **Tests and docs.** Includes a regression test for this exact failure (no live plugins, GitHub repo still resolves) and a sentence in the code-swap section of `docs/reference/integrations/plugins-update.md`.

**Your call when approving:** whether the processes that finish monitor turns (monitor supervisors) should also save the version-control plugin list at startup. They run the same commit step that failed here. The plan defaults to yes.

**Not in the plan:** skipping the second hook check when the first one already settled. Hooks can be set to fire only on that second pass, so skipping it could drop real work.
