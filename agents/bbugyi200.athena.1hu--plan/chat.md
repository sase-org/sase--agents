# Chat History - ace-run (1hu--plan)

- **TIMESTAMP:** 2026-11-29 07:28:07 EST
- **MODEL:** claude/opus
- **AGENT:** 1hu--plan

**Plan:** /home/bryan/.sase/plans/202611/wait_bead_fingerprint_stamps.md


## Proposed Plan Preview

*Plan submitted for review.*

**Plan file:** `/home/bryan/.sase/plans/202611/wait_bead_fingerprint_stamps.md`

> # Fix stuck `?` wait-bead statuses: stamp each cached entry with its own store token
> ## Problem
> The TUI showed `?1` for the `bob-cli-rz` epic: the clan row read `[R1 W3?1 D1]`, the
> `.land` row read `(WAITING ▶1 ◐2 ⏳2 ✓1 ●1 ?1)`, and the detail header read
> `Wait: … [beads] bob-cli-rz.1 ?`. Meanwhile `sase bead show bob-cli-rz.1` reported the
> bead `[CLOSED]`. A read of `bead_statuses_for_project("gh_bobs-org__bob-cli", …)` from
> the same code returns `closed` for `bob-cli-rz.1`. The running TUI still showed `?1` for
> the clan about 40 minutes after the bead closed, so the cached value never recovered.
> ## Root cause
> `src/sase/ace/tui/models/agent_wait_beads.py` caches bead statuses by

*See full plan file for details.*

## Prompt

#gh:gh_sase-org__sase Can you help me diagnose the root cause of this issue and fix it? See the
erroneous `?1` in the ~/tmp/screencasts/20261129_070549.mp4 screencast for context.

Think this through thoroughly and create a plan using your `/sase_plan` skill. Choose and author the appropriate
tier, validate and revalidate until it passes, then submit it with `sase plan propose` (as the skill instructs)
before making any file changes.
 %m:@xlarge

## Response

Pulling full-resolution frames from the screencast to find where the `?1` shows up.

The `?1` is a bead-wait status the TUI can't resolve: `bob-cli-rz.1` shows `?` even though `sbd show` reports it CLOSED. Next I'm tracing where the TUI looks up bead status for waits.

Checking whether the store lookup itself is what returns nothing for `bob-cli-rz.1`.

Finding the land agent's on-disk record to see which beads each agent waits on.

Root cause found; confirming whether a sibling cache copies the same pattern.

Writing the plan now.

Plan staged; finishing the turn through the SASE final declaration.

I found the root cause: a caching bug in the TUI, not wrong bead data. The fix plan is written, passed validation, and is staged for your approval. No code has changed yet.

**What the `?1` is:** The TUI's cached status for bead `bob-cli-rz.1` got stuck at "unknown." The clan row's `W3?1`, the `?1` on the `.land` row, and `[beads] bob-cli-rz.1 ?` in its Wait header all read that same cache. The bead store itself is fine: `sase bead show` says CLOSED and the TUI's own store lookup returns `closed`. Your running TUI was still showing `?1` on that clan about 45 minutes after the bead closed.

**Root cause** (`src/sase/ace/tui/models/agent_wait_beads.py`):
- To skip unnecessary reads, the cache keeps one store fingerprint per project, but it caches statuses per bead. It refreshes them in batches that contain only the beads that need it.
- So one batch can record the project's new fingerprint while another bead still holds a value read under the old one. When that bead's entry expires, the matching fingerprint vouches for the stale value, and it is never re-read.
- Misses are kept for 60 s and found statuses for 15 s, so the two drift apart. That makes it likely a stuck miss stays stuck.
- **What happened here:**
  - At 06:22:13 the `bob-cli-rz` beads were created and pushed.
  - Between 06:22:15 and 06:22:19 the phase and `.land` agents launched, waiting on those beads.
  - The project's main bead checkout only pulled them at 06:23:05 (git reflog). Lookups before then cached all four beads as missing.
  - Later bead writes (`.1` closing at 06:38, `.2` at 07:05) happened to refresh `.2`–`.4`, but `.1` stayed stuck.
- **Reproduction:** with the real cache code and a faked store, fingerprint and clock, the skipped bead stays unknown indefinitely while the store has its status.
- **Same failure from errors:** a failed read also records the fingerprint, so a one-off read error would stick the same way.
- **Second cache affected:** the cache behind the followed-epic `closed/total phases` counts (`agent_epic_follow_progress.py`) has the same flaw.

**The plan** (single agent, size medium):
1. One shared cache class used by both caches. Each entry stores the fingerprint taken before its own read, and an entry is reused without a read only if that fingerprint hasn't changed. The per-project fingerprint goes away.
2. A failed read isn't stamped with a fingerprint, so it gets retried. The one exception is when the project has no bead store at all.
3. A small related fix in `agent_bead.py`: it takes the fingerprint after the read, so a write in between can hide a change. It will take it before the read instead.
4. Regression tests for the stuck-entry case, the single-agent refresh case and the failed-read case, while keeping the existing test that an unchanged store still skips reads. Verification is `sase tool run check`.

A running TUI keeps the code it started with, so you'll need to restart it once the fix lands. Restarting now will also clear the stuck `?1`, since the cache is in memory only.
