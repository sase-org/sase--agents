# Session: toobig-aw.publication\_standing.0

[Agent Hoods](../README.md) / [bbugyi200](../users/bbugyi200/README.md) / [athena](../users/bbugyi200/machines/athena/README.md) / [toobig-aw](../users/bbugyi200/machines/athena/hoods/toobig-aw/README.md) / toobig-aw.publication\_standing.0

Owner: `bbugyi200.athena` · Hood: `toobig-aw` · Members: 3

## Lineage

```mermaid
flowchart TD
  n0["toobig-aw.publication_standing.0--plan [completed]"]
  n1["toobig-aw.publication_standing.0--1 [completed]"]
  n0 --> n1
  n2["toobig-aw.publication_standing.0--mon [failed]"]
  n0 --> n2
```

The diagram is an optional enhancement; the ordered table below contains the same lineage in accessible text.

| Role | Agent | State | Model / provider | Timing | Commits | Prompt | Chat |
|---|---|---|---|---|---:|---|---|
| <a id="member-plan"></a>plan | toobig-aw.publication\_standing.0--plan | completed | muse-spark-1.3-contributor / muse | 2026-11-29T22:11:54.985322+00:00 → 2026-11-29T22:34:46.871003+00:00 | 0 | [Prompt](../agents/bbugyi200.athena.toobig-aw.publication_standing.0--plan/prompt.md) | [Chat](../agents/bbugyi200.athena.toobig-aw.publication_standing.0--plan/chat.md) |
| <a id="member-1"></a>1 | toobig-aw.publication\_standing.0--1 | completed | muse-spark-1.3-contributor / muse | 2026-11-29T22:49:59.368347+00:00 → 2026-11-30T00:10:25.818651+00:00 | [1](../agents/bbugyi200.athena.toobig-aw.publication_standing.0--1/README.md#commits) | [Prompt](../agents/bbugyi200.athena.toobig-aw.publication_standing.0--1/prompt.md) | [Chat](../agents/bbugyi200.athena.toobig-aw.publication_standing.0--1/chat.md) |
| <a id="member-mon"></a>mon | toobig-aw.publication\_standing.0--mon | failed | muse-spark-1.3-contributor / muse | 2026-11-29T22:33:17.468062+00:00 → 2026-11-29T22:49:59.629912+00:00 | 0 | — | [Chat](../agents/bbugyi200.athena.toobig-aw.publication_standing.0--mon/chat.md) |

## Commits

| Role | Repo | Commit | Subject | Committed |
|---|---|---|---|---|
| 1 | sase | [`35fd467`](https://github.com/sase-org/sase/commit/35fd4677cc308492f1eef6828dab4cbbab455f50) | refactor(agents\_sync): split publication\_standing into focused modules | 2026-11-29 19:09:30 EST |
