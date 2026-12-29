# Session: toobig-e7.checks\_providers.0

[Agent Hoods](../README.md) / [bbugyi200](../users/bbugyi200/README.md) / [athena](../users/bbugyi200/machines/athena/README.md) / [toobig-e7](../users/bbugyi200/machines/athena/hoods/toobig-e7/README.md) / toobig-e7.checks\_providers.0

Owner: `bbugyi200.athena` · Hood: `toobig-e7` · Members: 2

## Lineage

```mermaid
flowchart TD
  n0["toobig-e7.checks_providers.0--mon [completed]"]
  n1["toobig-e7.checks_providers.0--plan [completed]"]
  n0 --> n1
```

The diagram is an optional enhancement; the ordered table below contains the same lineage in accessible text.

| Role | Agent | State | Model / provider | Timing | Commits | Prompt | Chat |
|---|---|---|---|---|---:|---|---|
| <a id="member-mon"></a>mon | toobig-e7.checks\_providers.0--mon | completed | gemini-4-neon-xhigh / agy | 2026-12-29T05:07:14.622043+00:00 → 2026-12-29T06:20:31.554410+00:00 | [1](../agents/bbugyi200.athena.toobig-e7.checks_providers.0--mon/README.md#commits) | — | [Chat](../agents/bbugyi200.athena.toobig-e7.checks_providers.0--mon/chat.md) |
| <a id="member-plan"></a>plan | toobig-e7.checks\_providers.0--plan | completed | gemini-4-neon-xhigh / agy | 2026-12-29T04:53:08.417173+00:00 → 2026-12-29T05:08:31.974395+00:00 | 0 | [Prompt](../agents/bbugyi200.athena.toobig-e7.checks_providers.0--plan/prompt.md) | [Chat](../agents/bbugyi200.athena.toobig-e7.checks_providers.0--plan/chat.md) |

## Commits

| Role | Repo | Commit | Subject | Committed |
|---|---|---|---|---|
| mon | sase | [`bbffb52`](https://github.com/sase-org/sase/commit/bbffb521de848386e730fff84848becda741cbc1) | refactor(doctor): split provider checks and shared helpers out of checks\_providers | 2026-12-29 01:20:04 EST |

## Neighbors

| Agent | Relation | State |
|---|---|---|
| [toobig-e7.](../users/bbugyi200/machines/athena/hoods/toobig-e7/README.md) | ancestor hood | — |
