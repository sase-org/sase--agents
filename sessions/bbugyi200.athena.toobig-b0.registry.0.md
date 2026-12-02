# Session: toobig-b0.registry.0

[Agent Hoods](../README.md) / [bbugyi200](../users/bbugyi200/README.md) / [athena](../users/bbugyi200/machines/athena/README.md) / [toobig-b0](../users/bbugyi200/machines/athena/hoods/toobig-b0/README.md) / toobig-b0.registry.0

Owner: `bbugyi200.athena` · Hood: `toobig-b0` · Members: 7

## Lineage

```mermaid
flowchart TD
  n0["toobig-b0.registry.0--2 [completed]"]
  n1["toobig-b0.registry.0--1 [completed]"]
  n0 --> n1
  n2["toobig-b0.registry.0--mon-1 [completed]"]
  n0 --> n2
  n3["toobig-b0.registry.0--mon [failed]"]
  n0 --> n3
  n4["toobig-b0.registry.0--3 [completed]"]
  n0 --> n4
  n5["toobig-b0.registry.0--mon-0 [failed]"]
  n0 --> n5
  n6["toobig-b0.registry.0--plan [completed]"]
  n0 --> n6
```

The diagram is an optional enhancement; the ordered table below contains the same lineage in accessible text.

| Role | Agent | State | Model / provider | Timing | Commits | Prompt | Chat |
|---|---|---|---|---|---:|---|---|
| <a id="member-2"></a>2 | toobig-b0.registry.0--2 | completed | muse-spark-1.3-contributor / muse | 2026-12-02T17:00:28.742038+00:00 → 2026-12-02T17:17:38.271713+00:00 | 0 | [Prompt](../agents/bbugyi200.athena.toobig-b0.registry.0--2/prompt.md) | [Chat](../agents/bbugyi200.athena.toobig-b0.registry.0--2/chat.md) |
| <a id="member-1"></a>1 | toobig-b0.registry.0--1 | completed | muse-spark-1.3-contributor / muse | 2026-12-02T16:38:39.337081+00:00 → 2026-12-02T16:58:47.293490+00:00 | 0 | [Prompt](../agents/bbugyi200.athena.toobig-b0.registry.0--1/prompt.md) | [Chat](../agents/bbugyi200.athena.toobig-b0.registry.0--1/chat.md) |
| <a id="member-mon-1"></a>mon-1 | toobig-b0.registry.0--mon-1 | completed | muse-spark-1.3-contributor / muse | 2026-12-02T17:11:22.979790+00:00 → 2026-12-02T17:23:54.579828+00:00 | 0 | — | [Chat](../agents/bbugyi200.athena.toobig-b0.registry.0--mon-1/chat.md) |
| <a id="member-mon"></a>mon | toobig-b0.registry.0--mon | failed | muse-spark-1.3-contributor / muse | 2026-12-02T16:22:36.455825+00:00 → 2026-12-02T16:37:57.340873+00:00 | 0 | — | [Chat](../agents/bbugyi200.athena.toobig-b0.registry.0--mon/chat.md) |
| <a id="member-3"></a>3 | toobig-b0.registry.0--3 | completed | muse-spark-1.3-contributor / muse | 2026-12-02T17:23:57.377923+00:00 → 2026-12-02T17:54:27.128574+00:00 | [1](../agents/bbugyi200.athena.toobig-b0.registry.0--3/README.md#commits) | [Prompt](../agents/bbugyi200.athena.toobig-b0.registry.0--3/prompt.md) | [Chat](../agents/bbugyi200.athena.toobig-b0.registry.0--3/chat.md) |
| <a id="member-mon-0"></a>mon-0 | toobig-b0.registry.0--mon-0 | failed | muse-spark-1.3-contributor / muse | 2026-12-02T16:56:40.497375+00:00 → 2026-12-02T17:00:29.182709+00:00 | 0 | — | [Chat](../agents/bbugyi200.athena.toobig-b0.registry.0--mon-0/chat.md) |
| <a id="member-plan"></a>plan | toobig-b0.registry.0--plan | completed | muse-spark-1.3-contributor / muse | 2026-12-02T15:41:31.030418+00:00 → 2026-12-02T16:23:48.613028+00:00 | 0 | [Prompt](../agents/bbugyi200.athena.toobig-b0.registry.0--plan/prompt.md) | [Chat](../agents/bbugyi200.athena.toobig-b0.registry.0--plan/chat.md) |

## Commits

| Role | Repo | Commit | Subject | Committed |
|---|---|---|---|---|
| 3 | sase | [`9a3d662`](https://github.com/sase-org/sase/commit/9a3d6624927ced0011eb3751c4d6eded4513f501) | refactor(llm-provider): split registry into state/maps/availability/resolution modules | 2026-12-02 12:53:25 EST |
