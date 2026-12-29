#fork:sase-264.1.2
%model:gpt-6.3-astra
%effort:xhigh

%macros_enabled:false
# Gate answered

**Decision:** Run one fresh 0.20.0 rehearsal after macOS capacity failures?

| | |
| --- | --- |
| **Outcome** | ANSWERED — Start one fresh rehearsal |
| **Answered via** | tui |
| **Opened** | 2026-12-28T17:20:51Z |
| **Answered** | 2026-12-28T17:28:23Z |
| **Commands** | 1 of 1 completed |
| **Gate** | custom/custom-f356e173-5a0d-448f-bb6e-05f38645a1d0 |

## Results

### rehearse — `commands/rehearse`

```json
{
  "sha": "777a4833fd7f67a2004a68154485ae00cbede799",
  "status": "requested",
  "url": "https://github.com/sase-org/sase/actions/runs/52347693849"
}
```

## Your next action

Continue only sase-264.1.2. Use /sase_memory_read for sase_beads.md, sase_artifacts.md and relevant glossary terms. Re-read the phase with sase bead read sase-264.1.2 -r "<reason>" and the rehearse section via sase artifact read plan:202612/release_train_frozen_commit.md "<reason>". No new beads, put discoveries on this phase as PROPOSED FOLLOW-UP: notes. Never merge PR 327, tag, publish, change settings, move a freeze, retry 52215736176 or 52318855821, or mutate GitHub beyond approved rehearsals. Leave the steward disabled. Finish via /sase_final.
Bryan approved the replacement freeze in custom-9f4a409e-7e35-4be5-b2f3-98ff56d3bbe0. Verify release/v0.20.0-2 at 777a4833fd7f67a2004a68154485ae00cbede799, original release/v0.20.0 and sole parent 62c0c245fc0e9b23b31a3daee164485111465c51, tree bf0fec1d50d5fb5877187ecbe645924d2794a155 and base 314a642d83d7a2948a15c458220be87be8a093cd. See note 13 for master repair cb5a3708e2961216fbb80388ee4f5a6c1039412e and both diff hashes. Sase 0.20.0, sase-core-rs==0.47.4, pin 11490581e77942a39aadd3d8d6a427591a9eb545. Steward disabled_manually, PyPI publisher unchecked. Stop on source, branch, identity or steward mismatch. Require fresh manual gates for GitHub repair and new freezes.
Record the gate ID, decision, result and feedback on this phase. Attempt 1 of 52318855821 failed both verdicts, see notes 16–18. It was a mixed test and missing macOS evidence failure. The request for a fresh rehearsal on the unchanged commit was a separate decision.
The approved gate command itself requests one new release.yml workflow_dispatch mode=rehearse on the unchanged branch. Do not dispatch again. Identify the new run from the returned URL and release.yml history for branch and SHA. Only 52318855821 previously matched. Handle an absent URL or ambiguous reply with read-only checks. Verify actual run/repo/event/path, branch, head_sha, head_commit.id and identity job log MODE: rehearse on 777a4833fd7f67a2004a68154485ae00cbede799. Use decoded GitHub connector logs or gh api --allow-escape-sequences with ANSI filtering. Use /sase_monitor -w 0 for all remote waits including gh run watch. Verify and record each attempt, SHA, URLs, individual conclusions and diagnostics on this phase. Check latest qualify and exercise jobs separately across all attempts via gh api jobs?filter=all&per_page=100 with pagination, regardless of overall color, watch exit or advisory visual-test. Check qualification report, carried timestamps and missing evidence per note 7. Only test-only first failures qualify for one failed-jobs retry. A repeated known flaky test permits a fresh rehearsal on the same verified SHA. Check for matching runs before dispatch. A real defect needs master repair, new freeze and fresh manual approvals. Only after BOTH required jobs pass at the exact approved SHA run sase bead epic-symbols sase-264.1.2, clear or re-key any entries, then close only sase-264.1.2 with sase bead close sase-264.1.2 --note "<verification evidence>".
%macros_enabled:true