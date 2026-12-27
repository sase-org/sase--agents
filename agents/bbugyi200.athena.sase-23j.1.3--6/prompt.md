#fork:sase-23j.1.3
%model:opus
%effort:xhigh

%macros_enabled:false
# Gate answered

**Decision:** When should sase 0.20.0 be released?

| | |
| --- | --- |
| **Outcome** | ANSWERED — Release the next day, with a pause |
| **Answered via** | telegram |
| **Opened** | 2026-12-26T20:57:12Z |
| **Answered** | 2026-12-26T20:57:50Z |
| **Commands** | 1 of 1 completed |
| **Gate** | custom/custom-6ff7c0e7-91d0-4a96-acca-6c2eda29e8b7 |

## Results

### next_day — `commands/next_day`

```json
{
  "status": "next_day"
}
```

## Your next action

Continue phase sase-23j.1.3 (carry-release) from its latest note. Never merge, dispatch a release workflow or arm holds: the release phases own those actions. Split slow commands into independent parts and run them in parallel, without skipping any check. Do not use sase monitor list or show, and do not grep all of ~/.sase: both are slow. Use sase agent list -j -p gh_sase-org__sase, which prints a JSON array. Read beads with sase bead read <id> -N -r "<why>". The shell is zsh and r is an alias, so put helper functions in a bash script. NEVER run sase gate wait with -t: it cancels the gate for everyone when the time runs out.
No watcher ran while this question was open. First read the sase-23j notes after #214 and check PR 327, sase master CI, sase-core releases and CI, and the agents, all in one parallel call. Handle any BLOCKER note first.
FACTS on Dec 26 20:55 UTC: the window of Dec 26 closed without an answer (note #214), and the approval terms of gate custom-112da048-28d1-45d2-bae3-b48497494ee0 end at 2026-12-26T23:59Z. SASE 0.20.0 needs a published sase-core-rs that contains the commit in sase-core-revision.txt on sase master. On Dec 26 that was 5e4d03fbe0, first contained in 0.47.3, release PR sase-core 366, not released yet. The steward releases sase-core once a day, at about 15:00 UTC, and publication took up to two hours. If a sase commit moves the pin past the last published core, the window waits another day: this is what happened on Dec 26 at 18:23 UTC. Publish run 52001285283 is red with CORE_LAG for this reason, and PR 327 at 10950cace7 pins core 0.44.2 until a Publish run after the core release syncs it. Master tip 667e4b5f02 had its Master Gate 52006718664 running. Epic sase-252.1: .4 is running, .5 to .11 have not started. Epic sase-254.1 has no phase left that changes sase master. Open flakes without an owner: sase-21j, sase-1pd and the Files deck test in note #40 on sase-23j.1.3.
The watcher is release_window_watch.py in /home/bryan/.cache/sase/tmp/sase-23j-release-window. APPROVAL_END, CORE_VERSION and CORE_PR in it still describe Dec 26. Keep core_reruns.json next to it, because it holds the approved rerun counts (core master 0 of 12 used). Its action text for each EXIT reason is in the prompt of sase-23j.1.3--5.
Bryan chose a release on the next day, with a pause. Read the note left with the answer first, because it can name another day or change the terms. Otherwise: an answer before 13:00 UTC (8:00 AM EST) means that same day, but never Dec 26; a later answer means the day after it.
TERMS: from 13:00 UTC on the release day, qualify (sase-1zz.6.4.2) may hold agents that would change sase or sase-core and have not started, until the release is out or 23:59 UTC at the latest. Running agents finish normally. This replaces natural_gap for that day only. The rehearsal starts by 21:00 UTC and the merge deadline is 23:59 UTC. Bryan renewed the approval to rerun sase-core master CI jobs that get no macOS runner, at most 12 in total, until that deadline. Release PRs of sase-core are not covered. The merge of the exact rehearsed PR 327 head still needs its own approval from Bryan.
DO: post the day, these terms and this gate id on sase-23j in a note that starts with "WINDOW ANSWER:", and on sase-1zz.6.4.3. Check that a qualify agent is live or has a follow-up that starts by 13:00 UTC on that day; if not, recover it with a launch request that names the sase project in its prompt, as in artifacts ace-run/202612/26/20261226084843/qualify_prompt.md. Back up the watcher script, set APPROVAL_END, CORE_VERSION and CORE_PR for the new day, name this gate in its docstring, run it once with --once, then stage it with sase monitor, weight 0. If the day has not begun, first wait for it with a monitored sleep.

%macros_enabled:true