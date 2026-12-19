# Session: sase-20d.land

[Agent Hoods](../README.md) / [bbugyi200](../users/bbugyi200/README.md) / [apollo](../users/bbugyi200/machines/apollo/README.md) / [sase-20d](../users/bbugyi200/machines/apollo/hoods/sase-20d/README.md) / sase-20d.land

Owner: `bbugyi200.apollo` · Hood: `sase-20d` · Members: 3 · Bead: [sase-20d](https://github.com/sase-org/sase--beads/blob/main/pages/sase-20d/README.md)

## Lineage

```mermaid
flowchart TD
  n0["sase-20d.land--mon [failed]"]
  n1["sase-20d.land--1 [completed]"]
  n0 --> n1
  n2["sase-20d.land--plan [completed]"]
  n0 --> n2
```

The diagram is an optional enhancement; the ordered table below contains the same lineage in accessible text.

| Role | Agent | State | Model / provider | Timing | Commits | Prompt | Chat |
|---|---|---|---|---|---:|---|---|
| <a id="member-mon"></a>mon | sase-20d.land--mon | failed | gemini-4-neon-xhigh / agy | 2026-12-19T19:43:01.403762+00:00 → 2026-12-19T21:23:45.190622+00:00 | 0 | — | [Chat](../agents/bbugyi200.apollo.sase-20d.land--mon/chat.md) |
| <a id="member-1"></a>1 | sase-20d.land--1 | completed | gemini-4-neon-xhigh / agy | 2026-12-19T21:23:44.709949+00:00 → 2026-12-19T21:38:49.231276+00:00 | [1](../agents/bbugyi200.apollo.sase-20d.land--1/README.md#commits) | [Prompt](../agents/bbugyi200.apollo.sase-20d.land--1/prompt.md) | [Chat](../agents/bbugyi200.apollo.sase-20d.land--1/chat.md) |
| <a id="member-plan"></a>plan | sase-20d.land--plan | completed | gemini-4-neon-xhigh / agy | 2026-12-19T19:13:39.010733+00:00 → 2026-12-19T19:44:27.218791+00:00 | 0 | [Prompt](../agents/bbugyi200.apollo.sase-20d.land--plan/prompt.md) | [Chat](../agents/bbugyi200.apollo.sase-20d.land--plan/chat.md) |

## Commits

| Role | Repo | Commit | Subject | Committed |
|---|---|---|---|---|
| 1 | sase | [`98900e4`](https://github.com/sase-org/sase/commit/98900e42d4ade7cb967f1e7264ed822c0143043a) | feat(beads): resolve mid-turn assigned bead in commit prompting and tool recording | 2026-12-19 16:29:59 EST |

## Neighbors

| Agent | Relation | State |
|---|---|---|
| [sase-20d.1](../agents/bbugyi200.apollo.sase-20d.1/README.md) | sase-20d hood | completed |
| [sase-20d.2](bbugyi200.apollo.sase-20d.2.md) (session · 3) | sase-20d hood | completed 2, failed 1 |
| [sase-20d.2](../agents/bbugyi200.apollo.sase-20d.2/README.md) | sase-20d hood | active |
| [sase-20d.3](../agents/bbugyi200.apollo.sase-20d.3/README.md) | sase-20d hood | completed |
| [sase-20d.4](../agents/bbugyi200.apollo.sase-20d.4/README.md) | sase-20d hood | completed |
| [sase-20d.5](../agents/bbugyi200.apollo.sase-20d.5/README.md) | sase-20d hood | completed |
| [sase-20d.6](bbugyi200.apollo.sase-20d.6.md) (session · 3) | sase-20d hood | completed 3 |
