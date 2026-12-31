# Session: sase-2a6

[Agent Hoods](../README.md) / [bbugyi200](../users/bbugyi200/README.md) / [apollo](../users/bbugyi200/machines/apollo/README.md) / [sase-2a6](../users/bbugyi200/machines/apollo/hoods/sase-2a6/README.md) / sase-2a6

Owner: `bbugyi200.apollo` · Hood: `sase-2a6` · Members: 7 · Bead: [sase-2a6](https://github.com/sase-org/sase--beads/blob/main/pages/sase-2a6/README.md)

## Lineage

```mermaid
flowchart TD
  n0["sase-2a6--gate-0 [completed]"]
  n1["sase-2a6--1 [completed]"]
  n0 --> n1
  n2["sase-2a6--gate [completed]"]
  n0 --> n2
  n3["sase-2a6--plan [completed]"]
  n0 --> n3
  n4["sase-2a6--2 [active]"]
  n0 --> n4
  n5["sase-2a6--code [completed]"]
  n0 --> n5
  n6["sase-2a6--mon [completed]"]
  n0 --> n6
```

The diagram is an optional enhancement; the ordered table below contains the same lineage in accessible text.

| Role | Agent | State | Model / provider | Timing | Commits | Prompt | Chat |
|---|---|---|---|---|---:|---|---|
| <a id="member-gate-0"></a>gate-0 | sase-2a6--gate-0 | completed | opus / claude | 2026-12-31T22:00:10.945502+00:00 → 2026-12-31T22:01:13.152192+00:00 | 0 | — | [Chat](../agents/bbugyi200.apollo.sase-2a6--gate-0/chat.md) |
| <a id="member-1"></a>1 | sase-2a6--1 | completed | opus / claude | 2026-12-31T22:02:06.784371+00:00 → 2026-12-31T22:13:50.980222+00:00 | 0 | [Prompt](../agents/bbugyi200.apollo.sase-2a6--1/prompt.md) | [Chat](../agents/bbugyi200.apollo.sase-2a6--1/chat.md) |
| <a id="member-gate"></a>gate | sase-2a6--gate | completed | opus / claude | 2026-12-31T16:42:04.519349+00:00 → 2026-12-31T16:42:36.926766+00:00 | 0 | — | [Chat](../agents/bbugyi200.apollo.sase-2a6--gate/chat.md) |
| <a id="member-plan"></a>plan | sase-2a6--plan | completed | opus / claude | 2026-12-31T16:34:32.208772+00:00 → 2026-12-31T16:40:50.803598+00:00 | 0 | [Prompt](../agents/bbugyi200.apollo.sase-2a6--plan/prompt.md) | [Chat](../agents/bbugyi200.apollo.sase-2a6--plan/chat.md) |
| <a id="member-2"></a>2 | sase-2a6--2 | active | opus / claude | 2026-12-31T22:15:46.840182+00:00 | 0 | [Prompt](../agents/bbugyi200.apollo.sase-2a6--2/prompt.md) | — |
| <a id="member-code"></a>code | sase-2a6--code | completed | opus / claude | 2026-12-31T16:42:47.415076+00:00 → 2026-12-31T21:11:03.170903+00:00 | [1](../agents/bbugyi200.apollo.sase-2a6--code/README.md#commits) | [Prompt](../agents/bbugyi200.apollo.sase-2a6--code/prompt.md) | [Chat](../agents/bbugyi200.apollo.sase-2a6--code/chat.md) |
| <a id="member-mon"></a>mon | sase-2a6--mon | completed | opus / claude | 2026-12-31T22:12:19.144600+00:00 → 2026-12-31T22:15:47.162905+00:00 | 0 | — | [Chat](../agents/bbugyi200.apollo.sase-2a6--mon/chat.md) |

## Commits

| Role | Repo | Commit | Subject | Committed |
|---|---|---|---|---|
| code | sase | [`1ab73f4`](https://github.com/sase-org/sase/commit/1ab73f4d58e4974644a8472745ca6f86dc587a5b) | feat(axe): let a routine queue budget be a share of the machine limit | 2026-12-31 16:09:57 EST |
