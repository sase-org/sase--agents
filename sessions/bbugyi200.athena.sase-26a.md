# Session: sase-26a

[Agent Hoods](../README.md) / [bbugyi200](../users/bbugyi200/README.md) / [athena](../users/bbugyi200/machines/athena/README.md) / [sase-26a](../users/bbugyi200/machines/athena/hoods/sase-26a/README.md) / sase-26a

Owner: `bbugyi200.athena` · Hood: `sase-26a` · Members: 4 · Bead: [sase-26a](https://github.com/sase-org/sase--beads/blob/main/pages/sase-26a/README.md)

## Lineage

```mermaid
flowchart TD
  n0["sase-26a--plan [completed]"]
  n1["sase-26a--gate [completed]"]
  n0 --> n1
  n2["sase-26a--code [completed]"]
  n0 --> n2
  n3["sase-26a--review [completed]"]
  n0 --> n3
```

The diagram is an optional enhancement; the ordered table below contains the same lineage in accessible text.

| Role | Agent | State | Model / provider | Timing | Commits | Prompt | Chat |
|---|---|---|---|---|---:|---|---|
| <a id="member-plan"></a>plan | sase-26a--plan | completed | opus / claude | 2026-12-28T08:02:07.885009+00:00 → 2026-12-28T08:22:30.865566+00:00 | 0 | [Prompt](../agents/bbugyi200.athena.sase-26a--plan/prompt.md) | [Chat](../agents/bbugyi200.athena.sase-26a--plan/chat.md) |
| <a id="member-gate"></a>gate | sase-26a--gate | completed | gpt-6.3-astra / codex | 2026-12-28T11:45:41.375270+00:00 → 2026-12-28T11:46:26.870477+00:00 | 0 | — | [Chat](../agents/bbugyi200.athena.sase-26a--gate/chat.md) |
| <a id="member-code"></a>code | sase-26a--code | completed | gpt-6.3-astra / codex | 2026-12-28T11:47:12.676528+00:00 → 2026-12-28T14:17:05.081728+00:00 | [1](../agents/bbugyi200.athena.sase-26a--code/README.md#commits) | [Prompt](../agents/bbugyi200.athena.sase-26a--code/prompt.md) | [Chat](../agents/bbugyi200.athena.sase-26a--code/chat.md) |
| <a id="member-review"></a>review | sase-26a--review | completed | gpt-6.3-astra / codex | 2026-12-28T08:16:54.248346+00:00 → 2026-12-28T08:22:30.865566+00:00 | 0 | — | [Chat](../agents/bbugyi200.athena.sase-26a--review/chat.md) |

## Commits

| Role | Repo | Commit | Subject | Committed |
|---|---|---|---|---|
| code | sase | [`4622c67`](https://github.com/sase-org/sase/commit/4622c67d39be99153821e5c7ea727479a2097b1c) | feat(tui): show member queue budgets on clan rows and cards | 2026-12-28 09:16:02 EST |

## Variables

| Role | Variable | Value |
|---|---|---|
| review | `grill_notes` | \[Count both Failed and Done as terminal and mark partial summaries as unfinished only, so an old failed attempt cannot mask a retry’s budget., Group by displayed value and combine gold flags separate… |

#### grill_notes

**Role:** `review`

```yaml
- Count both Failed and Done as terminal and mark partial summaries as unfinished only, so an old failed attempt cannot mask a retry’s budget.
- Group by displayed value and combine gold flags separately, so equal budgets with different effective limits still show one value.
- Preserve the agent row’s multiplier, child-row and occupancy rules, since an implicit multiplier can display and an authored budget short-circuits the charge mark.
- Test row cache lookups with a change outside the clan’s wait source and a color-only change, so existing queue-rank inputs cannot hide a missing badge key.
- Include individual roster budget fields alongside the full hint summary and test swapping values, because the cached roster showed stale assignments even when c* and its breakdown stayed unchanged.
```

Values are truncated for display; see each member's agent meta.json for the full values.
