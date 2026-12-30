# Session: sase-286.1.1

[Agent Hoods](../README.md) / [bbugyi200](../users/bbugyi200/README.md) / [athena](../users/bbugyi200/machines/athena/README.md) / [sase-286](../users/bbugyi200/machines/athena/hoods/sase-286/README.md) / sase-286.1.1

Owner: `bbugyi200.athena` · Hood: `sase-286` · Members: 7 · Bead: [sase-286.1.1](https://github.com/sase-org/sase--beads/blob/main/pages/sase-286/sase-286.1.1.md)

## Lineage

```mermaid
flowchart TD
  n0["sase-286.1.1--mon-1 [failed]"]
  n1["sase-286.1.1--1 [completed]"]
  n0 --> n1
  n2["sase-286.1.1--mon-0 [failed]"]
  n0 --> n2
  n3["sase-286.1.1--mon [failed]"]
  n0 --> n3
  n4["sase-286.1.1--2 [completed]"]
  n0 --> n4
  n5["sase-286.1.1--plan [completed]"]
  n0 --> n5
  n6["sase-286.1.1--3 [completed]"]
  n0 --> n6
```

The diagram is an optional enhancement; the ordered table below contains the same lineage in accessible text.

| Role | Agent | State | Model / provider | Timing | Commits | Prompt | Chat |
|---|---|---|---|---|---:|---|---|
| <a id="member-mon-1"></a>mon-1 | sase-286.1.1--mon-1 | failed | gemini-4-neon-xhigh / agy | 2026-12-30T03:19:43.316425+00:00 → 2026-12-30T04:19:00.635041+00:00 | 0 | — | [Chat](../agents/bbugyi200.athena.sase-286.1.1--mon-1/chat.md) |
| <a id="member-1"></a>1 | sase-286.1.1--1 | completed | gemini-4-neon-xhigh / agy | 2026-12-30T01:53:10.006292+00:00 → 2026-12-30T02:01:07.684045+00:00 | 0 | [Prompt](../agents/bbugyi200.athena.sase-286.1.1--1/prompt.md) | [Chat](../agents/bbugyi200.athena.sase-286.1.1--1/chat.md) |
| <a id="member-mon-0"></a>mon-0 | sase-286.1.1--mon-0 | failed | gemini-4-neon-xhigh / agy | 2026-12-30T02:00:03.683613+00:00 → 2026-12-30T02:56:44.762194+00:00 | 0 | — | [Chat](../agents/bbugyi200.athena.sase-286.1.1--mon-0/chat.md) |
| <a id="member-mon"></a>mon | sase-286.1.1--mon | failed | gemini-4-neon-xhigh / agy | 2026-12-30T01:19:07.813161+00:00 → 2026-12-30T01:35:04.907212+00:00 | 0 | — | [Chat](../agents/bbugyi200.athena.sase-286.1.1--mon/chat.md) |
| <a id="member-2"></a>2 | sase-286.1.1--2 | completed | gemini-4-neon-xhigh / agy | 2026-12-30T02:56:54.128488+00:00 → 2026-12-30T03:20:57.630394+00:00 | 0 | [Prompt](../agents/bbugyi200.athena.sase-286.1.1--2/prompt.md) | [Chat](../agents/bbugyi200.athena.sase-286.1.1--2/chat.md) |
| <a id="member-plan"></a>plan | sase-286.1.1--plan | completed | gemini-4-neon-xhigh / agy | 2026-12-29T23:33:51.641754+00:00 → 2026-12-30T01:20:24.276801+00:00 | 0 | [Prompt](../agents/bbugyi200.athena.sase-286.1.1--plan/prompt.md) | [Chat](../agents/bbugyi200.athena.sase-286.1.1--plan/chat.md) |
| <a id="member-3"></a>3 | sase-286.1.1--3 | completed | gemini-4-neon-xhigh / agy | 2026-12-30T04:19:09.390943+00:00 → 2026-12-30T04:32:20.253752+00:00 | [1](../agents/bbugyi200.athena.sase-286.1.1--3/README.md#commits) | [Prompt](../agents/bbugyi200.athena.sase-286.1.1--3/prompt.md) | [Chat](../agents/bbugyi200.athena.sase-286.1.1--3/chat.md) |

## Commits

| Role | Repo | Commit | Subject | Committed |
|---|---|---|---|---|
| 3 | sase | [`96e13c9`](https://github.com/sase-org/sase/commit/96e13c9f02b877c70d37700697d667e5c26e33b2) | feat(queue): document lifted launch budgets and reserve plan decision id weight | 2026-12-29 23:31:21 EST |

## Neighbors

| Agent | Relation | State |
|---|---|---|
| [sase-286](bbugyi200.athena.sase-286.md) (session · 4) | ancestor | completed 4 |
| [sase-286.1.2](../agents/bbugyi200.athena.sase-286.1.2/README.md) | sase-286.1 hood | completed |
| [sase-286.1.3](../agents/bbugyi200.athena.sase-286.1.3/README.md) | sase-286.1 hood | completed |
| [sase-286.1.4](bbugyi200.athena.sase-286.1.4.md) (session · 2) | sase-286.1 hood | active 1, completed 1 |
| [sase-286.1.4](../agents/bbugyi200.athena.sase-286.1.4/README.md) | sase-286.1 hood | completed |
| [sase-286.1.land](bbugyi200.athena.sase-286.1.land.md) (session · 3) | sase-286.1 hood | active 2, completed 1 |
| [sase-286.1.land](../agents/bbugyi200.athena.sase-286.1.land/README.md) | sase-286.1 hood | waiting |
| [sase-286.](../users/bbugyi200/machines/athena/hoods/sase-286/README.md) | ancestor hood | — |
