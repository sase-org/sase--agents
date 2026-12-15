# Chat History - ace-run (1n3--plan)

- **TIMESTAMP:** 2026-12-15 13:18:38 EST
- **MODEL:** claude/opus
- **AGENT:** 1n3--plan

**Plan:** /home/bryan/.sase/plans/202612/axe_project_fanout_drift.md


## Proposed Plan Preview

*Plan submitted for review.*

**Plan file:** `/home/bryan/.sase/plans/202612/axe_project_fanout_drift.md`

> # Re-expand project fan-out when projects change, and degrade mirror jobs cleanly on a missing workspace
> ## Problem
> An AXE error digest reported 8 failures from two `external_mirror` jobs,
> `external_issue_mirror[bob-sase]` and `external_pr_mirror[bob-sase]`. Each one was a raw
> `VCSProviderNotFoundError` traceback for the `bobs-org/bob-sase/` workspace, which no
> longer exists.
> Timeline, reconstructed from the routine's `status.json`, the project specs, and the
> per-run `*.context.json` files:
> - The repo was renamed from `bobs-org/bob-sase` to `bobs-org/sase-bob`. The
>   `external_mirror` routine process started at 10:59:32. At that point `bob-sase` was

*See full plan file for details.*

## Prompt

#gh:gh_sase-org__sase Is this something we can/should fix? If so, use your /sase_plan skill to plan the appropriate changes. See the ~/.sase/axe/error_digests/digest_20261215_115046_9d31f21a.txt file for context. %m:@xlarge

## Response

Tracing how the running axe lumberjack picks up its config. It looks like it expands the per-project job list once and never re-expands it when projects are disabled or added.

Confirmed the lumberjack process loads its config once at startup. Now checking whether each tick re-reads the per-project job list.

Found the cause. Checking whether the scheduler already restarts routines when config changes, so the fix can reuse that path.

Root cause is clear. Loading the planning skill before writing up the fix.

Writing the plan now. First I'm finding the existing tests and docs the implementer will need to touch.

Writing the plan file now.

The plan passed validation. Submitting it.

Yes, this should be fixed. The errors are a symptom of a real scheduler bug, and I've staged a plan for it.

**What happened.** You renamed the repo from `bob-sase` to `sase-bob`. The `external_mirror` routine started at 10:59, while `bob-sase` was still enabled but its directory was already gone. So it set up `[bob-sase]` copies of both mirror jobs. At about 11:02 you disabled `bob-sase` and created `sase-bob`, but the routine never noticed:
- It keeps running the `[bob-sase]` jobs every 15 minutes. They were still failing at 13:02, which is why the errors keep coming.
- It never created `[sase-bob]` jobs, so the renamed project isn't being mirrored at all.

**Two root causes:**
1. **A routine builds its per-project job list once, when it starts.** It keeps that list for the life of the process. Disabling, adding, renaming or moving a project has no effect on a running routine until the scheduler restarts. The TUI and `sase axe job list` already show the right list because they reload it each time.
2. **The mirror jobs crash on a workspace that doesn't exist.** They raise an unhandled error and print a traceback instead of returning a clear "skipped" result. `sase bead sync-external` has the same problem.

**The plan** (a single plan, size medium):
- **Re-check each routine's project list on every tick.** If it changed, the routine restarts itself so it rebuilds its jobs. This reuses the restart path that already handles code swaps, with no backoff. A due tick still runs straight after the restart, and if the project list can't be read the routine just keeps its current jobs.
- **Make both mirror jobs handle a missing workspace cleanly.** A missing directory reports as `workspace_not_found` and a directory with no VCS as unsupported. No tracebacks, and retry state is left alone.
- **Update the tests and the scheduler docs.** No changes are needed in sase-core.

**One decision for you to settle on the plan:** should an enabled project with a missing workspace keep raising an error on every pass?
- **Default, quiet:** the job skips and logs a warning. `sase doctor` and `sase project show` already flag projects in this state.
- **Error:** the job reports a one-line error, without a traceback, every pass until you fix or disable the project.

**To stop the errors now:** run `sase scheduler restart`. The restarted routine will drop `bob-sase` and start mirroring `sase-bob`. I didn't run it because it restarts your live scheduler.
