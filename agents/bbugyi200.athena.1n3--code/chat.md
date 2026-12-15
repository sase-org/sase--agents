# Chat History - ace-run (1n3--code)

- **TIMESTAMP:** 2026-12-15 14:12:29 EST
- **MODEL:** claude/opus
- **AGENT:** 1n3--code

## Prompt

%model:@medium
#gh:gh_sase-org__sase @plan:202612/axe_project_fanout_drift.md

The above plan has been reviewed and approved. Implement it now.

%macros_enabled:false
Reviewer decisions for this plan (final · reviewer via ACE):
- missing_workspace = quiet (planner default: quiet). Implement the "missing_workspace = quiet" branch; ignore "missing_workspace = error". Context: "Should a mirror job for an enabled project with a missing workspace report an error every pass?".
Implement only the branches selected above.
%macros_enabled:true


## Response

Reading the plan's required reference memories before touching code.

Read the plan and the scheduler code; now checking the config loader and mirror jobs before editing.

Now reading the PR sync and issue-report models so the mirror jobs can return a classified result instead of crashing.

Checking existing mirror tests and helpers — several use a fake `/repo` path that the new workspace check would trip.

Checking how the doctor renders tracker-probe outcomes, then I'll start editing.

Writing the fan-out fingerprint code in the config loader now.

Now the fingerprint helpers and single-load parse in `_config_targets.py`.

Now the exit-code rename and reason-neutral orchestrator restart.

Now the issue-mirror path.

Source changes are in; now adding tests for the new mirror behavior.

Adding PR mirror tests next; also normalizing Rich line-wrapping in the CLI assertion.

Now the routine tick, CLI, and orchestrator tests.

Now the config-parsing fingerprint tests.

Expansion keeps row order; fixing that test assertion to compare as a set.

Tests pass. Now the docs updates.

Checking whether this repo expects a changelog entry for fixes like this.

No changelog edits in recent commits (release tooling generates it). Formatting, then running the full `check`.

Running `sase tool run check` inline (long timeout).

The docs contract failed: `scheduler-jobs.md` is now 6095 words against a 6000-word cap. Checking how much room the page had before my edit.

Docs contract passes now. Quick self-review of the source diff before rerunning `check`.

Diff looks right. Rerunning `sase tool run check`.

All lint gates passed; the test lane escalated to the full suite (66,106 passed) with one failure in an ACE TUI GC test that looks unrelated. Checking whether it's caused by my change.

I've implemented the plan with the **quiet** `missing_workspace` branch. Running routines now notice when projects change and restart to pick them up. The mirror jobs report a missing workspace instead of crashing with a traceback. The host commits the work after this turn.

**Verification:** `sase tool run check` passed every lint gate. Its test lane grew to the full suite: 66,106 passed and 1 failed. That test, `test_auto_refresh_merge_live_hints_and_warmup_release_obsolete_payloads`, is a known flake tracked in bead `sase-1v2`, and it passed 3 out of 3 times when I ran it on its own. It's in the TUI code, not the code I changed.

**Routines pick up project changes**
- Each routine records which projects its jobs were expanded from when it loads its config. Project rows are now loaded only once per config parse.
- At the start of each tick, a routine with project-based jobs re-reads the project list. If it changed, the routine logs a line like `Project targets changed (added: sase-bob; removed: bob-sase); restarting to re-expand jobs` and exits with code 75. This happens before any jobs run and before the cadence file is written, so the restarted routine ticks straight away.
- If re-reading the project list fails, the routine logs a warning and keeps its current jobs. Routines without project-based jobs never read the list.
- The code-swap-only restart flag is now `restart_reason`, so both kinds of restart record why. I renamed the exit-code constant to `ROUTINE_CLEAN_RESTART_EXIT_CODE`, still 75. The orchestrator now prints `Routine 'X' requested a clean restart; restarting it`. Code-swap behaviour is unchanged.

**Mirror jobs on a missing workspace**
- A new helper, `src/sase/external_mirror/workspace.py`, is shared by the issue job, the PR job and `sase bead sync-external`.
- A missing workspace directory returns `workspace_not_found` with status `no_op`. The warning names the path and the fix: correct `WORKSPACE_DIR`, or run `sase project disable <name>`.
- A workspace with no version control returns the existing `unsupported_provider` (issues) or `pull_requests_unsupported` (PRs).
- None of these cases write backoff state. `sase bead sync-external` now also prints the explanation line under a degraded project.

**Tests:** I added tests for all the cases the plan lists, plus one for the PR sync function. Several existing mirror tests use a fake `/repo` path, so their test helpers now also skip the new existence check.

**Docs differ from the plan:** the plan wanted the restart note in the `for_each` bullet of `scheduler-jobs.md`. That page was at 5,999 of its 6,000-word limit, and the docs check failed after my edit. So I left that page unchanged and put the facts here instead:
- a new "Project fan-out drift" bullet and the cadence note in `scheduler.md`
- the `workspace_not_found` note for both mirror jobs in the external_mirror section of `scheduler-default-routines.md`

`scheduler-jobs.md` will need splitting before it can take any new text.

**Known limitation:** the check compares the whole project list, not just the projects a job uses. A routine whose jobs only cover some projects (via `names:` or `vcs:`) will still restart when an unrelated project changes. Project changes are rare, so this costs little.
