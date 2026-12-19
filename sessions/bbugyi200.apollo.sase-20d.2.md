# Session: sase-20d.2

[Agent Hoods](../README.md) / [bbugyi200](../users/bbugyi200/README.md) / [apollo](../users/bbugyi200/machines/apollo/README.md) / [sase-20d](../users/bbugyi200/machines/apollo/hoods/sase-20d/README.md) / sase-20d.2

Owner: `bbugyi200.apollo` · Hood: `sase-20d` · Members: 3 · Bead: [sase-20d.2](https://github.com/sase-org/sase--beads/blob/main/pages/sase-20d/sase-20d.2.md)

## Lineage

```mermaid
flowchart TD
  n0["sase-20d.2--mon [failed]"]
  n1["sase-20d.2--plan [completed]"]
  n0 --> n1
  n2["sase-20d.2--1 [completed]"]
  n0 --> n2
```

The diagram is an optional enhancement; the ordered table below contains the same lineage in accessible text.

| Role | Agent | State | Model / provider | Timing | Commits | Prompt | Chat |
|---|---|---|---|---|---:|---|---|
| <a id="member-mon"></a>mon | sase-20d.2--mon | failed | gpt-6.3-astra / codex | 2026-12-19T11:26:11.122437+00:00 → 2026-12-19T13:28:21.508369+00:00 | 0 | — | [Chat](../agents/bbugyi200.apollo.sase-20d.2--mon/chat.md) |
| <a id="member-plan"></a>plan | sase-20d.2--plan | completed | gpt-6.3-astra / codex | 2026-12-19T11:10:20.449783+00:00 → 2026-12-19T11:27:09.107814+00:00 | 0 | [Prompt](../agents/bbugyi200.apollo.sase-20d.2--plan/prompt.md) | [Chat](../agents/bbugyi200.apollo.sase-20d.2--plan/chat.md) |
| <a id="member-1"></a>1 | sase-20d.2--1 | completed | gpt-6.3-astra / codex | 2026-12-19T13:28:21.007343+00:00 → 2026-12-19T13:43:35.449653+00:00 | [1](../agents/bbugyi200.apollo.sase-20d.2--1/README.md#commits) | [Prompt](../agents/bbugyi200.apollo.sase-20d.2--1/prompt.md) | [Chat](../agents/bbugyi200.apollo.sase-20d.2--1/chat.md) |

## Commits

| Role | Repo | Commit | Subject | Committed |
|---|---|---|---|---|
| 1 | sase | [`640e399`](https://github.com/sase-org/sase/commit/640e39937d3ed4b7ba57b36fb5b23e4833efd2a4) | chore(symvision): verify turn binding against the linked Bob adapters | 2026-12-19 08:41:55 EST |

## Neighbors

| Agent | Relation | State |
|---|---|---|
| [sase-20d.1](../agents/bbugyi200.apollo.sase-20d.1/README.md) | sase-20d hood | completed |
| [sase-20d.3](../agents/bbugyi200.apollo.sase-20d.3/README.md) | sase-20d hood | completed |
| [sase-20d.4](../agents/bbugyi200.apollo.sase-20d.4/README.md) | sase-20d hood | completed |
| [sase-20d.5](../agents/bbugyi200.apollo.sase-20d.5/README.md) | sase-20d hood | completed |
| [sase-20d.6](bbugyi200.apollo.sase-20d.6.md) (session · 3) | sase-20d hood | completed 3 |
| [sase-20d.land](bbugyi200.apollo.sase-20d.land.md) (session · 3) | sase-20d hood | completed 2, failed 1 |
