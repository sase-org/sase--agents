# Chat History - ace-run (sase-22a--plan)

- **TIMESTAMP:** 2026-12-21 16:09:45 EST
- **MODEL:** claude/opus
- **AGENT:** sase-22a--plan

**Plan:** /home/bryan/.sase/plans/202612/bob_dispatch_false_failure.md


## Proposed Plan Preview

*Plan submitted for review.*

**Plan file:** `/home/bryan/.sase/plans/202612/bob_dispatch_false_failure.md`

> - **BEAD:** sase-22a
> # Bob dispatch waits for strand recovery before calling an agent failed
> Task bead: `sase-22a`. Governing decisions: `decisions:below-floor-strands-escalate`,
> `decisions:escalation-floors`, `decisions:rust-core-required`.
> ## What happened
> The toast "Launch of dev-1g failed" came from sase-bob's harvest (sender
> `bob-dispatch`), not from SASE's launcher. All times are EST on 2026-12-21.
> | Time     | Event                                                                                                     |
> | -------- | --------------------------------------------------------------------------------------------------------- |
> | 14:40    | dev-1g launches. Plan, review and gate turns all succeed.                                                 |

*See full plan file for details.*

## Prompt

#gh:gh_sase-org__sase
%id(sase-22a, bead=sase-22a)
%m:opus
Can you complete the work for task bead sase-22a by running the `sase bead read sase-22a -r "Need the task scope"` command,
reviewing the command's output, doing the work, and then closing the bead by running the
`sase bead close sase-22a --note "<what you verified>"` command?

If the host notice says the task bead was already closed when this run started, the run is attached to the closed
bead. Only the host notice tells you that; if `sase bead read` shows a closed bead and no host notice said so, you
copied the wrong ID — re-copy `sase-22a` from this prompt before concluding anything. Check whether the
earlier work landed before redoing anything. Only when the host notice said the bead was already closed and the
work is genuinely unfinished, run `sase bead open sase-22a` first; otherwise never run `sase bead open` on
your own bead, and view it with `sase bead read sase-22a -r "<why you need this bead>"` instead.
The `sase bead close` step is then a safe no-op or the real close.

If you discover genuinely distinct follow-up work that is outside this task, use `/sase_new_task` with details
identifying the current bead; it will corroborate a duplicate, attach a causally related active-epic issue, or
create a sized task as appropriate.
Is this something we can/should fix? If so, use your /sase_plan skill to plan the appropriate changes.

## Response

The toast reads "Launch of dev-1g failed" even though dev-1g finished. I'll find where that message comes from and what triggered it.

The toast text is in the toast log and the notifications file, so I'll read those two directly instead of scanning all of `~/.sase`.

The sender is `bob-dispatch`, with the note "ended without a return", so this comes from the `sase-bob` plugin and not from sase itself. I'll open that repo through the skill.

sase-bob is the only caller of `lookup`, so always filling in the field is safe. Writing the plan now.

One choice label is longer than 100 characters, and the other two errors follow from that. I'll shorten it and revalidate.

The plan is valid and all three repos are clean. Submitting it for approval.

Yes, we can and should fix this. I've submitted a plan for your approval. No code has changed, and `sase-22a` stays open until the plan is implemented.

**What happened:** the launch never failed. The message came from sase-bob's dispatch job, and three things are wrong with it:

1. **Wrong words:** sase-bob titles every failure "Launch of X failed", even when the launch worked.
2. **Too early:** `dev-1g`'s coding turn finished at 15:45:29 with 2 commits, but left its bead open with no return. sase-bob marked it failed 19 seconds later. SASE launched a recovery agent at 15:48, and it was still working when I last checked.
3. **Permanent:** once sase-bob marks a request failed, it never looks again. `bob-cli-11z` hit this earlier today: it recovered and closed as done with a return at 14:11, but sase-bob still has it as Failed.

**Proposed fix** (one medium plan across sase-core, sase and sase-bob):
- **SASE reports whether recovery is still owed.** I replayed `dev-1g`'s real files through SASE's existing recovery rules, and they gave the right answer at each step I tested.
- **sase-bob waits for that answer.** The card shows Queued, then Running, instead of Failed. The wait is capped at 30 minutes, so a real failure still gets reported.
- **Real failures say what failed**, for example `dev-1g failed: ended without a return`.

**Your decision in the plan:** should sase-bob also correct cards already marked Failed once their bead closes with a return? I recommend yes. It would fix `bob-cli-11z` automatically, and `dev-1g` once its recovery agent closes the bead with a return.

After this lands, the false message only stops once you update the installed sase and sase-bob on athena.
