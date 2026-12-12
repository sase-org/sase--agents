# Session: toobig-b9.test\_axe\_chop\_escalation.0

[Agent Hoods](../README.md) / [bbugyi200](../users/bbugyi200/README.md) / [athena](../users/bbugyi200/machines/athena/README.md) / [toobig-b9](../users/bbugyi200/machines/athena/hoods/toobig-b9/README.md) / toobig-b9.test\_axe\_chop\_escalation.0

Owner: `bbugyi200.athena` · Hood: `toobig-b9` · Members: 3

## Lineage

```mermaid
flowchart TD
  n0["toobig-b9.test_axe_chop_escalation.0--mon [failed]"]
  n1["toobig-b9.test_axe_chop_escalation.0--1 [completed]"]
  n0 --> n1
  n2["toobig-b9.test_axe_chop_escalation.0--plan [completed]"]
  n0 --> n2
```

The diagram is an optional enhancement; the ordered table below contains the same lineage in accessible text.

| Role | Agent | State | Model / provider | Timing | Commits | Prompt | Chat |
|---|---|---|---|---|---:|---|---|
| <a id="member-mon"></a>mon | toobig-b9.test\_axe\_chop\_escalation.0--mon | failed | opus / claude | 2026-12-12T16:51:49.600865+00:00 → 2026-12-12T18:33:58.228734+00:00 | 0 | — | [Chat](../agents/bbugyi200.athena.toobig-b9.test_axe_chop_escalation.0--mon/chat.md) |
| <a id="member-1"></a>1 | toobig-b9.test\_axe\_chop\_escalation.0--1 | completed | opus / claude | 2026-12-12T18:33:58.208159+00:00 → 2026-12-12T18:53:07.417255+00:00 | [1](../agents/bbugyi200.athena.toobig-b9.test_axe_chop_escalation.0--1/README.md#commits) | [Prompt](../agents/bbugyi200.athena.toobig-b9.test_axe_chop_escalation.0--1/prompt.md) | [Chat](../agents/bbugyi200.athena.toobig-b9.test_axe_chop_escalation.0--1/chat.md) |
| <a id="member-plan"></a>plan | toobig-b9.test\_axe\_chop\_escalation.0--plan | completed | opus / claude | 2026-12-12T14:46:09.821224+00:00 → 2026-12-12T16:52:34.941696+00:00 | 0 | [Prompt](../agents/bbugyi200.athena.toobig-b9.test_axe_chop_escalation.0--plan/prompt.md) | [Chat](../agents/bbugyi200.athena.toobig-b9.test_axe_chop_escalation.0--plan/chat.md) |

## Commits

| Role | Repo | Commit | Subject | Committed |
|---|---|---|---|---|
| 1 | sase | [`94e2b9f`](https://github.com/sase-org/sase/commit/94e2b9f597597c8b47d8f8ecd70d25b210e49e05) | test(escalation): split escalation chop tests into focused modules | 2026-12-12 13:52:52 EST |

## Neighbors

| Agent | Relation | State |
|---|---|---|
| [toobig-b9.escalation\_publish.0](bbugyi200.athena.toobig-b9.escalation_publish.0.md) (session · 3) | toobig-b9 hood | completed 3 |
| [toobig-b9.escalation\_stage.0](../agents/bbugyi200.athena.toobig-b9.escalation_stage.0/README.md) | toobig-b9 hood | completed |
| [toobig-b9.plan\_propose\_handler.0](../agents/bbugyi200.athena.toobig-b9.plan_propose_handler.0/README.md) | toobig-b9 hood | completed |
| [toobig-b9.sase\_chop\_escalation\_chop.0](../agents/bbugyi200.athena.toobig-b9.sase_chop_escalation_chop.0/README.md) | toobig-b9 hood | completed |
| [toobig-b9.test\_escalation\_stage.0](../agents/bbugyi200.athena.toobig-b9.test_escalation_stage.0/README.md) | toobig-b9 hood | completed |
| [toobig-b9.test\_plan\_escalation\_stage.0](../agents/bbugyi200.athena.toobig-b9.test_plan_escalation_stage.0/README.md) | toobig-b9 hood | completed |
