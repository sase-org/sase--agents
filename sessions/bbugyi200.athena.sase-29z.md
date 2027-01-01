# Session: sase-29z

[Agent Hoods](../README.md) / [bbugyi200](../users/bbugyi200/README.md) / [athena](../users/bbugyi200/machines/athena/README.md) / [sase-29z](../users/bbugyi200/machines/athena/hoods/sase-29z/README.md) / sase-29z

Owner: `bbugyi200.athena` · Hood: `sase-29z` · Members: 4 · Bead: [sase-29z](https://github.com/sase-org/sase--beads/blob/main/pages/sase-29z/README.md)

## Lineage

```mermaid
flowchart TD
  n0["sase-29z--gate [completed]"]
  n1["sase-29z--code [completed]"]
  n0 --> n1
  n2["sase-29z--review [completed]"]
  n0 --> n2
  n3["sase-29z--plan [completed]"]
  n0 --> n3
```

The diagram is an optional enhancement; the ordered table below contains the same lineage in accessible text.

| Role | Agent | State | Model / provider | Timing | Commits | Prompt | Chat |
|---|---|---|---|---|---:|---|---|
| <a id="member-gate"></a>gate | sase-29z--gate | completed | gpt-6.3-astra / codex | 2026-12-31T15:27:44.766947+00:00 → 2026-12-31T15:28:34.578673+00:00 | 0 | — | [Chat](../agents/bbugyi200.athena.sase-29z--gate/chat.md) |
| <a id="member-code"></a>code | sase-29z--code | completed | opus / claude | 2026-12-31T19:37:48.688465+00:00 → 2027-01-01T00:50:21.917680+00:00 | [1](../agents/bbugyi200.athena.sase-29z--code/README.md#commits) | [Prompt](../agents/bbugyi200.athena.sase-29z--code/prompt.md) | [Chat](../agents/bbugyi200.athena.sase-29z--code/chat.md) |
| <a id="member-review"></a>review | sase-29z--review | completed | gpt-6.3-astra / codex | 2026-12-31T15:07:44.142734+00:00 → 2026-12-31T15:16:19.463253+00:00 | 0 | — | [Chat](../agents/bbugyi200.athena.sase-29z--review/chat.md) |
| <a id="member-plan"></a>plan | sase-29z--plan | completed | opus / claude | 2026-12-31T14:59:34.173109+00:00 → 2026-12-31T15:16:19.463253+00:00 | 0 | [Prompt](../agents/bbugyi200.athena.sase-29z--plan/prompt.md) | [Chat](../agents/bbugyi200.athena.sase-29z--plan/chat.md) |

## Commits

| Role | Repo | Commit | Subject | Committed |
|---|---|---|---|---|
| code | sase | [`b25e0b4`](https://github.com/sase-org/sase/commit/b25e0b4049e21947f5522c4b322f6cbd6fa1d525) | feat(tui): show a scaled capacity as c24\* and explain it in the Queue field | 2026-12-31 19:48:38 EST |

## Variables

| Role | Variable | Value |
|---|---|---|
| review | `grill_notes` | \[Corrected the screenshot example to use the turn’s 2m19s queue wait because 41m07s is the session age., Aligned scaled session badges with the waiting or active turn because I reproduced a starter s… |

#### grill_notes

**Role:** `review`

```yaml
- Corrected the screenshot example to use the turn’s 2m19s queue wait because 41m07s is the session age.
- Aligned scaled session badges with the waiting or active turn because I reproduced a starter showing 24 while Queue explained 16.
- Made the matched waiter supply both inline settings and arithmetic so holds and missing admission results cannot mix two machine limits.
- Kept unknown products separate from admission amounts and labelled finished values as current because a raise or an old limit can make those numbers differ.
- Extended remote and restored-threshold checks to both rosters and the row because a local limit can invent a remote value and an implicit integer can hide a valid share.
- Moved lane merging before folding to preserve counts and gold, and tracked clan limits per share to avoid equations using the wrong base.
- Added tests for rounding, mixed blockers, folded turns, cache invalidation and narrow headers so stale or duplicated explanations are caught.
- Required the PNG test to expand the header with d because the existing snapshot hides the calculation.
- Corrected the implementation handoff to allow evidence available before the host commits and made the c24* verification example conditional on a limit of 32.
```

Values are truncated for display; see each member's agent meta.json for the full values.
