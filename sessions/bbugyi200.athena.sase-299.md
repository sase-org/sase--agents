# Session: sase-299

[Agent Hoods](../README.md) / [bbugyi200](../users/bbugyi200/README.md) / [athena](../users/bbugyi200/machines/athena/README.md) / [sase-299](../users/bbugyi200/machines/athena/hoods/sase-299/README.md) / sase-299

Owner: `bbugyi200.athena` · Hood: `sase-299` · Members: 4 · Bead: [sase-299](https://github.com/sase-org/sase--beads/blob/main/pages/sase-299/README.md)

## Lineage

```mermaid
flowchart TD
  n0["sase-299--gate [completed]"]
  n1["sase-299--plan [completed]"]
  n0 --> n1
  n2["sase-299--review [completed]"]
  n0 --> n2
  n3["sase-299--code [completed]"]
  n0 --> n3
```

The diagram is an optional enhancement; the ordered table below contains the same lineage in accessible text.

| Role | Agent | State | Model / provider | Timing | Commits | Prompt | Chat |
|---|---|---|---|---|---:|---|---|
| <a id="member-gate"></a>gate | sase-299--gate | completed | gpt-6.3-astra / codex | 2026-12-30T23:01:01.494769+00:00 → 2026-12-30T23:02:30.122504+00:00 | 0 | — | [Chat](../agents/bbugyi200.athena.sase-299--gate/chat.md) |
| <a id="member-plan"></a>plan | sase-299--plan | completed | opus / claude | 2026-12-30T22:35:26.994134+00:00 → 2026-12-30T22:54:41.182777+00:00 | 0 | [Prompt](../agents/bbugyi200.athena.sase-299--plan/prompt.md) | [Chat](../agents/bbugyi200.athena.sase-299--plan/chat.md) |
| <a id="member-review"></a>review | sase-299--review | completed | gpt-6.3-astra / codex | 2026-12-30T22:44:51.250749+00:00 → 2026-12-30T22:54:41.182777+00:00 | 0 | — | [Chat](../agents/bbugyi200.athena.sase-299--review/chat.md) |
| <a id="member-code"></a>code | sase-299--code | completed | opus / claude | 2026-12-30T23:03:03.652911+00:00 → 2026-12-31T01:39:41.324950+00:00 | [1](../agents/bbugyi200.athena.sase-299--code/README.md#commits) | [Prompt](../agents/bbugyi200.athena.sase-299--code/prompt.md) | [Chat](../agents/bbugyi200.athena.sase-299--code/chat.md) |

## Commits

| Role | Repo | Commit | Subject | Committed |
|---|---|---|---|---|
| code | sase | [`91bc534`](https://github.com/sase-org/sase/commit/91bc5342acc5f179737379c1cac5e4a3fcd85ee9) | feat(tui): put all queue information in one clear Queue field | 2026-12-30 20:37:52 EST |

## Variables

| Role | Variable | Value |
|---|---|---|
| review | `grill_notes` | \[Kept Rust’s queue ranks and totals separate from loaded row indices so a missing row cannot renumber the ladder or move its highlight., Required explicit eligibility and changed “starting next” to “… |

#### grill_notes

**Role:** `review`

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

Values are truncated for display; see each member's agent meta.json for the full values.
