# Agent: sase-299--review

[Agent Hoods](../../README.md) / [bbugyi200](../../users/bbugyi200/README.md) / [athena](../../users/bbugyi200/machines/athena/README.md) / [sase-299](../../users/bbugyi200/machines/athena/hoods/sase-299/README.md) / [sase-299](../../sessions/bbugyi200.athena.sase-299.md) / sase-299--review

**Global name:** `bbugyi200.athena.sase-299--review` · **State:** completed · **Source run:** `run-aa23cca36680ca832738770759d12e7c`

**Owner:** `bbugyi200.athena` · **Project:** sase · **Hood:** sase-299

## Summary

- Bead: [sase-299](https://github.com/sase-org/sase--beads/blob/main/pages/sase-299/README.md)
- Model: gpt-6.3-astra
- Provider: codex
- Timing: 2026-12-30T22:44:51.250749+00:00 → 2026-12-30T22:54:41.182777+00:00
- Commits: 0
- Variables: [1](#variables)

## Files

[Chat](chat.md)

## Variables

| Variable | Value |
|---|---|
| `grill_notes` | \[Kept Rust’s queue ranks and totals separate from loaded row indices so a missing row cannot renumber the ladder or move its highlight., Required explicit eligibility and changed “starting next” to “… |

#### grill_notes

```yaml
- Kept Rust’s queue ranks and totals separate from loaded row indices so a missing row cannot renumber the ladder or move its highlight.
- Required explicit eligibility and changed “starting next” to “ready to start” because a snapshot cannot guarantee launch order.
- Covered zero-weight requests, legacy drain waits, overflow and missing capacity data so the header gives a specific shortfall only when supported.
- Gave current blockers precedence over stale hold markers and distinguished queue waits from gate and monitor labels to avoid false waiting reasons.
- Separated requested units, live charges and historical settings so remote rows, finished launches and later session turns show accurate figures.
- Specified how full and incremental refreshes update folded sessions and repaint the selected header so changes appear without reselecting the agent.
- Shared the waiter and render time across the header, chip and ladder, and placed the chip before macros to keep rank and age consistent and visible on narrow screens.
- Moved a lone queued clan member’s rank, priority and hold from Status into Queue to avoid repeating queue details in the clan header.
- Added regression cases and repeatable screenshot checks to verify the new wording, narrow layouts and live refresh behavior.
```

Values are truncated for display; see [meta.json](meta.json) for the full values.
