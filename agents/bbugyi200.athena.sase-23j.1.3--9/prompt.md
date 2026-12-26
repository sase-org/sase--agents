#fork:sase-23j.1.3
%model:opus
%effort:xhigh

%macros_enabled:false
# Gate answered

**Decision:** Move the sase 0.20.0 deadline to 6:59 PM EST today?

| | |
| --- | --- |
| **Outcome** | ANSWERED — Move the deadline to 6:59 PM EST |
| **Answered via** | telegram |
| **Opened** | 2026-12-26T05:39:24Z |
| **Answered** | 2026-12-26T08:24:39Z |
| **Commands** | 1 of 1 completed |
| **Gate** | custom/custom-112da048-28d1-45d2-bae3-b48497494ee0 |

## Results

### extend — `commands/extend`

```json
{
  "status": "extended",
  "until": "2026-12-26T23:59:00Z"
}
```

## Your next action

Continue phase sase-23j.1.3 (carry-release) from its latest note. Never merge, dispatch a release workflow or arm holds: Bryan chose natural_gap and the release phases own those actions. Split slow commands into independent parts and run them in parallel, without skipping any check. Put a timeout on sase monitor list, because it can hang. Read beads with sase bead read <id> -N and a reason. No watcher ran while this gate was open, so first read the sase-23j notes after the last one by sase-23j.1.3--8 and check PR 327, sase master CI, sase-core CI and the daily sase-core cut. Handle any BLOCKER note before staging the watcher.
Bryan moved the deadline. It is now 2026-12-26T23:59:00Z, unless the note Bryan left with the answer names another time. Bryan also renewed the approval to rerun sase-core master CI jobs that get no macOS runner, at most 12 times in total, until the new deadline. PR 365 is not covered. Record both on sase-23j and sase-1zz.6.4.3 with this gate id. Then back up the watcher script, set its APPROVAL_END to the new deadline and name this gate in its docstring.
Then stage the watcher again with sase monitor, weight 0: python3 -u /home/bryan/.sase/projects/gh_sase-org__sase/artifacts/ace-run/202612/25/20261225084147/release_window_watch.py --until train --deadline <current deadline> --since <time of the last note you read>. Run it once with --once first. Reuse the next action text of the last watcher monitor, 3phvxbehe6jw, with the deadline paragraph updated. Keep core_reruns.json next to the script, because it holds the approved rerun counts.
%macros_enabled:true