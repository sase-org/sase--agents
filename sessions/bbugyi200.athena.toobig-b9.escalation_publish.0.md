# Session: toobig-b9.escalation\_publish.0

[Agent Hoods](../README.md) / [bbugyi200](../users/bbugyi200/README.md) / [athena](../users/bbugyi200/machines/athena/README.md) / [toobig-b9](../users/bbugyi200/machines/athena/hoods/toobig-b9/README.md) / toobig-b9.escalation\_publish.0

Owner: `bbugyi200.athena` · Hood: `toobig-b9` · Members: 3

## Lineage

```mermaid
flowchart TD
  n0["toobig-b9.escalation_publish.0--plan [completed]"]
  n1["toobig-b9.escalation_publish.0--mon [completed]"]
  n0 --> n1
  n2["toobig-b9.escalation_publish.0--1 [completed]"]
  n0 --> n2
```

The diagram is an optional enhancement; the ordered table below contains the same lineage in accessible text.

| Role | Agent | State | Model / provider | Timing | Commits | Prompt | Chat |
|---|---|---|---|---|---:|---|---|
| <a id="member-plan"></a>plan | toobig-b9.escalation\_publish.0--plan | completed | muse-spark-1.3-contributor / muse | 2026-12-12T12:38:41.948182+00:00 → 2026-12-12T12:56:34.760925+00:00 | 0 | [Prompt](../agents/bbugyi200.athena.toobig-b9.escalation_publish.0--plan/prompt.md) | [Chat](../agents/bbugyi200.athena.toobig-b9.escalation_publish.0--plan/chat.md) |
| <a id="member-mon"></a>mon | toobig-b9.escalation\_publish.0--mon | completed | muse-spark-1.3-contributor / muse | 2026-12-12T12:55:02.614796+00:00 → 2026-12-12T12:59:54.346467+00:00 | 0 | — | [Chat](../agents/bbugyi200.athena.toobig-b9.escalation_publish.0--mon/chat.md) |
| <a id="member-1"></a>1 | toobig-b9.escalation\_publish.0--1 | completed | muse-spark-1.3-contributor / muse | 2026-12-12T12:59:53.991668+00:00 → 2026-12-12T13:03:04.965153+00:00 | [1](../agents/bbugyi200.athena.toobig-b9.escalation_publish.0--1/README.md#commits) | [Prompt](../agents/bbugyi200.athena.toobig-b9.escalation_publish.0--1/prompt.md) | [Chat](../agents/bbugyi200.athena.toobig-b9.escalation_publish.0--1/chat.md) |

## Commits

| Role | Repo | Commit | Subject | Committed |
|---|---|---|---|---|
| 1 | sase | [`bf93c41`](https://github.com/sase-org/sase/commit/bf93c41a4609c6f65ab5e3128ccbadf20ee7f0b0) | refactor(agent): split escalation\_publish into focused modules | 2026-12-12 08:02:50 EST |

## Neighbors

| Agent | Relation | State |
|---|---|---|
| [toobig-b9.escalation\_stage.0](../agents/bbugyi200.athena.toobig-b9.escalation_stage.0/README.md) | toobig-b9 hood | completed |
| [toobig-b9.plan\_propose\_handler.0](../agents/bbugyi200.athena.toobig-b9.plan_propose_handler.0/README.md) | toobig-b9 hood | completed |
| [toobig-b9.sase\_chop\_escalation\_chop.0](../agents/bbugyi200.athena.toobig-b9.sase_chop_escalation_chop.0/README.md) | toobig-b9 hood | completed |
| [toobig-b9.test\_axe\_chop\_escalation.0](bbugyi200.athena.toobig-b9.test_axe_chop_escalation.0.md) (session · 3) | toobig-b9 hood | completed 2, failed 1 |
| [toobig-b9.test\_escalation\_stage.0](../agents/bbugyi200.athena.toobig-b9.test_escalation_stage.0/README.md) | toobig-b9 hood | completed |
| [toobig-b9.test\_plan\_escalation\_stage.0](../agents/bbugyi200.athena.toobig-b9.test_plan_escalation_stage.0/README.md) | toobig-b9 hood | completed |
