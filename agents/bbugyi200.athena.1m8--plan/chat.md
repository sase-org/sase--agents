# Chat History - ace-run (1m8--plan)

- **TIMESTAMP:** 2026-12-13 07:40:54 EST
- **MODEL:** claude/opus
- **AGENT:** 1m8--plan

**Plan:** /home/bryan/.sase/plans/202612/false_chop_recovery_notices.md


## Proposed Plan Preview

*Plan submitted for review.*

**Plan file:** `/home/bryan/.sase/plans/202612/false_chop_recovery_notices.md`

> # Stop false "chop batch interrupted / resumed" notices
> ## Problem
> The notification inbox gets two new rows every minute for one healthy job run:
> - `Chop launch batch interrupted: run_every/toobig_split[sase] run 20261213T072524_677925.`
> - `Chop launch batch resumed: ...` (same run, same second, same "1 launched, 2
>   remaining")
> Nothing was interrupted and nothing was resumed. The batch has three members that run
> one after another (`%wait` plus `%if`). Member 1 is running. A detached launch-admission
> coordinator process is alive and is waiting for member 1 to settle before it checks and
> launches member 2. That can take hours, so this is about 120 false rows an hour, plus

*See full plan file for details.*

## Prompt

#gh:gh_sase-org__sase Is this something we can/should fix? If so, use your /sase_plan skill to plan the appropriate changes. See the
~/tmp/screenshots/20261213_073429.png screenshot for context. %m:@xlarge

## Response

This is a typed batch, so the typed adapter is the path that matters.

Confirmed: with a stale `started.json`, a dead coordinator is never respawned. Next I'll reproduce the repeated notices on both paths in a scratch home.

All three failure modes reproduce. Last checks before writing the plan: process-identity helpers, existing tests that write the coordinator marker, and the governing decisions.

Yes, we can and should fix this. These notices are false alarms, and I've proposed a plan that's now waiting for your approval; no code has changed yet.

**What's happening:** your `toobig_split` batch is healthy. Its three agents run one after another, and a background coordinator is waiting for the first to finish before it launches the second. Every minute, the `run_every` routine sees "1 launched, 2 remaining" and assumes the batch was interrupted. It sends "interrupted" and "resumed" together, before checking whether the coordinator is still alive. That's about 120 false notices an hour for as long as the first agent runs.

**Why now:** the bug dates from Nov 18. It only became visible after yesterday's change (`40490f4b33`) made each agent wait for the previous one to finish, so the coordinator now stays alive for hours instead of seconds.

I reproduced two related problems, and the plan covers them too:
- **Other batches do the same:** batches blocked by an agent name conflict, or whose launches keep failing, send the same false pairs.
- **A dead coordinator is never restarted:** the "already running" check looks at the wrong process ID. After a crash or reboot, the batch would only move forward on routine ticks, with more false notices each time.

**After the fix:**
- "Interrupted" is sent once per real interruption.
- "Resumed" is sent only once work actually moves again.
- A batch that is just waiting sends nothing.

The plan is one medium-sized, Python-only change with tests for each case.

Until it lands, the notices will keep coming while this batch waits. They're safe to dismiss, and the fix won't clear the ones already in your inbox.
