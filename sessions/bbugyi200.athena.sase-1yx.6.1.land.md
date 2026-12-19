# Session: sase-1yx.6.1.land

[Agent Hoods](../README.md) / [bbugyi200](../users/bbugyi200/README.md) / [athena](../users/bbugyi200/machines/athena/README.md) / [sase-1yx](../users/bbugyi200/machines/athena/hoods/sase-1yx/README.md) / sase-1yx.6.1.land

Owner: `bbugyi200.athena` · Hood: `sase-1yx` · Members: 4 · Bead: [sase-1yx.6.1](https://github.com/sase-org/sase--beads/blob/main/pages/sase-1yx/sase-1yx.6.1.md)

## Lineage

```mermaid
flowchart TD
  n0["sase-1yx.6.1.land--mon [active]"]
  n1["sase-1yx.6.1.land--gate [completed]"]
  n0 --> n1
  n2["sase-1yx.6.1.land--code [completed]"]
  n0 --> n2
  n3["sase-1yx.6.1.land--plan [completed]"]
  n0 --> n3
```

The diagram is an optional enhancement; the ordered table below contains the same lineage in accessible text.

| Role | Agent | State | Model / provider | Timing | Commits | Prompt | Chat |
|---|---|---|---|---|---:|---|---|
| <a id="member-mon"></a>mon | sase-1yx.6.1.land--mon | active | gpt-6-luna / codex | 2026-12-17T16:23:52.785119+00:00 | 0 | — | — |
| <a id="member-gate"></a>gate | sase-1yx.6.1.land--gate | completed | gpt-6.3-astra / codex | 2026-12-17T14:37:25.808657+00:00 → 2026-12-17T14:37:35.343673+00:00 | 0 | — | [Chat](../agents/bbugyi200.athena.sase-1yx.6.1.land--gate/chat.md) |
| <a id="member-code"></a>code | sase-1yx.6.1.land--code | completed | gpt-6-luna / codex | 2026-12-17T14:38:04.996238+00:00 → 2026-12-17T16:32:32.940214+00:00 | [1](../agents/bbugyi200.athena.sase-1yx.6.1.land--code/README.md#commits) | — | [Chat](../agents/bbugyi200.athena.sase-1yx.6.1.land--code/chat.md) |
| <a id="member-plan"></a>plan | sase-1yx.6.1.land--plan | completed | gpt-6.3-astra / codex | 2026-12-17T13:44:09.410952+00:00 → 2026-12-17T16:32:32.940214+00:00 | [1](../agents/bbugyi200.athena.sase-1yx.6.1.land--plan/README.md#commits) | [Prompt](../agents/bbugyi200.athena.sase-1yx.6.1.land--plan/prompt.md) | [Chat](../agents/bbugyi200.athena.sase-1yx.6.1.land--plan/chat.md) |

## Commits

| Role | Repo | Commit | Subject | Committed |
|---|---|---|---|---|
| plan | sase | [`8d754cc`](https://github.com/sase-org/sase/commit/8d754ccabb322522d101ff26a5cd720eab291bef) | chore(symvision): replace host completion exemptions with the Bob consumer | 2026-12-17 09:32:46 EST |
| code | sase | [`fe97466`](https://github.com/sase-org/sase/commit/fe9746667ffac273d4a48a30cdab1068f0d90bc8) | fix(approved-launch): use New York daily admission counts | 2026-12-17 11:26:34 EST |

## Neighbors

| Agent | Relation | State |
|---|---|---|
| [sase-1yx.6](bbugyi200.athena.sase-1yx.6.md) (session · 3) | ancestor | active 1, completed 2 |
| [sase-1yx.6.1.1](../agents/bbugyi200.athena.sase-1yx.6.1.1/README.md) | sase-1yx.6.1 hood | completed |
| [sase-1yx.6.1.10](bbugyi200.athena.sase-1yx.6.1.10.md) (session · 3) | sase-1yx.6.1 hood | active 1, completed 2 |
| [sase-1yx.6.1.10.1.1](bbugyi200.athena.sase-1yx.6.1.10.1.1.md) (session · 3) | sase-1yx.6.1 hood | completed 2, failed 1 |
| [sase-1yx.6.1.10.1.2](../agents/bbugyi200.athena.sase-1yx.6.1.10.1.2/README.md) | sase-1yx.6.1 hood | completed |
| [sase-1yx.6.1.10.1.3](../agents/bbugyi200.athena.sase-1yx.6.1.10.1.3/README.md) | sase-1yx.6.1 hood | completed |
| [sase-1yx.6.1.10.1.4](../agents/bbugyi200.athena.sase-1yx.6.1.10.1.4/README.md) | sase-1yx.6.1 hood | completed |
| [sase-1yx.6.1.10.1.land](bbugyi200.athena.sase-1yx.6.1.10.1.land.md) (session · 3) | sase-1yx.6.1 hood | completed 3 |
| [sase-1yx.6.1.11](../agents/bbugyi200.athena.sase-1yx.6.1.11/README.md) | sase-1yx.6.1 hood | completed |
| [sase-1yx.6.1.12](bbugyi200.athena.sase-1yx.6.1.12.md) (session · 3) | sase-1yx.6.1 hood | active 1, completed 2 |
| [sase-1yx.6.1.12.1.1](../agents/bbugyi200.athena.sase-1yx.6.1.12.1.1/README.md) | sase-1yx.6.1 hood | completed |
| [sase-1yx.6.1.12.1.2](bbugyi200.athena.sase-1yx.6.1.12.1.2.md) (session · 3) | sase-1yx.6.1 hood | completed 3 |
| [sase-1yx.6.1.12.1.3](../agents/bbugyi200.athena.sase-1yx.6.1.12.1.3/README.md) | sase-1yx.6.1 hood | completed |
| [sase-1yx.6.1.12.1.4](bbugyi200.athena.sase-1yx.6.1.12.1.4.md) (session · 7) | sase-1yx.6.1 hood | completed 4, failed 3 |
| [sase-1yx.6.1.12.1.5](bbugyi200.athena.sase-1yx.6.1.12.1.5.md) (session · 5) | sase-1yx.6.1 hood | completed 3, failed 2 |
| [sase-1yx.6.1.12.1.6](../agents/bbugyi200.athena.sase-1yx.6.1.12.1.6/README.md) | sase-1yx.6.1 hood | completed |
| [sase-1yx.6.1.12.1.land](bbugyi200.athena.sase-1yx.6.1.12.1.land.md) (session · 7) | sase-1yx.6.1 hood | completed 7 |
| [sase-1yx.6.1.2](../agents/bbugyi200.athena.sase-1yx.6.1.2/README.md) | sase-1yx.6.1 hood | completed |
| [sase-1yx.6.1.3](../agents/bbugyi200.athena.sase-1yx.6.1.3/README.md) | sase-1yx.6.1 hood | completed |
| [sase-1yx.6.1.4](../agents/bbugyi200.athena.sase-1yx.6.1.4/README.md) | sase-1yx.6.1 hood | completed |
| [sase-1yx.6.1.5](../agents/bbugyi200.athena.sase-1yx.6.1.5/README.md) | sase-1yx.6.1 hood | completed |
| [sase-1yx.6.1.6](../agents/bbugyi200.athena.sase-1yx.6.1.6/README.md) | sase-1yx.6.1 hood | completed |
| [sase-1yx.6.1.7](bbugyi200.athena.sase-1yx.6.1.7.md) (session · 3) | sase-1yx.6.1 hood | active 1, completed 2 |
| [sase-1yx.6.1.7.1.1](bbugyi200.athena.sase-1yx.6.1.7.1.1.md) (session · 3) | sase-1yx.6.1 hood | completed 3 |
| [sase-1yx.6.1.7.1.2](bbugyi200.athena.sase-1yx.6.1.7.1.2.md) (session · 8) | sase-1yx.6.1 hood | completed 6, failed 2 |
| [sase-1yx.6.1.7.1.3](../agents/bbugyi200.athena.sase-1yx.6.1.7.1.3/README.md) | sase-1yx.6.1 hood | completed |
| [sase-1yx.6.1.7.1.4](../agents/bbugyi200.athena.sase-1yx.6.1.7.1.4/README.md) | sase-1yx.6.1 hood | completed |
| [sase-1yx.6.1.7.1.5](../agents/bbugyi200.athena.sase-1yx.6.1.7.1.5/README.md) | sase-1yx.6.1 hood | completed |
| [sase-1yx.6.1.7.1.land](../agents/bbugyi200.athena.sase-1yx.6.1.7.1.land/README.md) | sase-1yx.6.1 hood | completed |
| [sase-1yx.6.1.8](../agents/bbugyi200.athena.sase-1yx.6.1.8/README.md) | sase-1yx.6.1 hood | completed |
| [sase-1yx.6.1.9](../agents/bbugyi200.athena.sase-1yx.6.1.9/README.md) | sase-1yx.6.1 hood | completed |
| [sase-1yx.1](../agents/bbugyi200.athena.sase-1yx.1/README.md) | sase-1yx hood | completed |
| [sase-1yx.10](bbugyi200.athena.sase-1yx.10.md) (session · 3) | sase-1yx hood | active 1, completed 2 |
| [sase-1yx.10.1.1](bbugyi200.athena.sase-1yx.10.1.1.md) (session · 3) | sase-1yx hood | completed 2, failed 1 |
| [sase-1yx.10.1.2](../agents/bbugyi200.athena.sase-1yx.10.1.2/README.md) | sase-1yx hood | completed |
| [sase-1yx.10.1.3](../agents/bbugyi200.athena.sase-1yx.10.1.3/README.md) | sase-1yx hood | completed |
| [sase-1yx.10.1.4](../agents/bbugyi200.athena.sase-1yx.10.1.4/README.md) | sase-1yx hood | completed |
| [sase-1yx.10.1.5](../agents/bbugyi200.athena.sase-1yx.10.1.5/README.md) | sase-1yx hood | completed |
| [sase-1yx.10.1.6](../agents/bbugyi200.athena.sase-1yx.10.1.6/README.md) | sase-1yx hood | completed |
| [sase-1yx.10.1.7](bbugyi200.athena.sase-1yx.10.1.7.md) (session · 3) | sase-1yx hood | active 1, completed 2 |
| [sase-1yx.10.1.7.1.1](../agents/bbugyi200.athena.sase-1yx.10.1.7.1.1/README.md) | sase-1yx hood | completed |
| [sase-1yx.10.1.7.1.2](../agents/bbugyi200.athena.sase-1yx.10.1.7.1.2/README.md) | sase-1yx hood | completed |
| [sase-1yx.10.1.7.1.3](../agents/bbugyi200.athena.sase-1yx.10.1.7.1.3/README.md) | sase-1yx hood | completed |
| [sase-1yx.10.1.7.1.land](bbugyi200.athena.sase-1yx.10.1.7.1.land.md) (session · 3) | sase-1yx hood | active 2, completed 1 |
| [sase-1yx.10.1.land](../agents/bbugyi200.athena.sase-1yx.10.1.land/README.md) | sase-1yx hood | waiting |
| [sase-1yx.11](../agents/bbugyi200.athena.sase-1yx.11/README.md) | sase-1yx hood | waiting |
| [sase-1yx.2](bbugyi200.athena.sase-1yx.2.md) (session · 3) | sase-1yx hood | active 1, completed 2 |
| [sase-1yx.2.1.1](bbugyi200.athena.sase-1yx.2.1.1.md) (session · 3) | sase-1yx hood | active 1, completed 2 |
| [sase-1yx.2.1.1](../agents/bbugyi200.athena.sase-1yx.2.1.1/README.md) | sase-1yx hood | waiting |
| [sase-1yx.2.1.1.1.1](../agents/bbugyi200.athena.sase-1yx.2.1.1.1.1/README.md) | sase-1yx hood | completed |
| [sase-1yx.2.1.1.1.2](../agents/bbugyi200.athena.sase-1yx.2.1.1.1.2/README.md) | sase-1yx hood | completed |
| [sase-1yx.2.1.1.1.3](../agents/bbugyi200.athena.sase-1yx.2.1.1.1.3/README.md) | sase-1yx hood | completed |
| [sase-1yx.2.1.1.1.4](../agents/bbugyi200.athena.sase-1yx.2.1.1.1.4/README.md) | sase-1yx hood | completed |
| [sase-1yx.2.1.1.1.land](../agents/bbugyi200.athena.sase-1yx.2.1.1.1.land/README.md) | sase-1yx hood | completed |
| [sase-1yx.2.1.2](../agents/bbugyi200.athena.sase-1yx.2.1.2/README.md) | sase-1yx hood | completed |
| [sase-1yx.2.1.3](../agents/bbugyi200.athena.sase-1yx.2.1.3/README.md) | sase-1yx hood | completed |
| [sase-1yx.2.1.4](bbugyi200.athena.sase-1yx.2.1.4.md) (session · 3) | sase-1yx hood | active 1, completed 2 |
| [sase-1yx.2.1.4.1.1](../agents/bbugyi200.athena.sase-1yx.2.1.4.1.1/README.md) | sase-1yx hood | completed |
| [sase-1yx.2.1.4.1.2](../agents/bbugyi200.athena.sase-1yx.2.1.4.1.2/README.md) | sase-1yx hood | completed |
| [sase-1yx.2.1.4.1.3](../agents/bbugyi200.athena.sase-1yx.2.1.4.1.3/README.md) | sase-1yx hood | completed |
| [sase-1yx.2.1.4.1.land](bbugyi200.athena.sase-1yx.2.1.4.1.land.md) (session · 3) | sase-1yx hood | completed 3 |
| [sase-1yx.2.1.5](../agents/bbugyi200.athena.sase-1yx.2.1.5/README.md) | sase-1yx hood | completed |
| [sase-1yx.2.1.6](../agents/bbugyi200.athena.sase-1yx.2.1.6/README.md) | sase-1yx hood | completed |
| [sase-1yx.2.1.7](../agents/bbugyi200.athena.sase-1yx.2.1.7/README.md) | sase-1yx hood | completed |
| [sase-1yx.2.1.8](bbugyi200.athena.sase-1yx.2.1.8.md) (session · 3) | sase-1yx hood | completed 3 |
| [sase-1yx.2.1.land](../agents/bbugyi200.athena.sase-1yx.2.1.land/README.md) | sase-1yx hood | completed |
| [sase-1yx.3](bbugyi200.athena.sase-1yx.3.md) (session · 3) | sase-1yx hood | completed 3 |
| [sase-1yx.4](bbugyi200.athena.sase-1yx.4.md) (session · 3) | sase-1yx hood | active 1, completed 2 |
| [sase-1yx.4.1.1](../agents/bbugyi200.athena.sase-1yx.4.1.1/README.md) | sase-1yx hood | completed |
| [sase-1yx.4.1.10](../agents/bbugyi200.athena.sase-1yx.4.1.10/README.md) | sase-1yx hood | completed |
| [sase-1yx.4.1.11](../agents/bbugyi200.athena.sase-1yx.4.1.11/README.md) | sase-1yx hood | completed |
| [sase-1yx.4.1.12](bbugyi200.athena.sase-1yx.4.1.12.md) (session · 3) | sase-1yx hood | completed 3 |
| [sase-1yx.4.1.2](../agents/bbugyi200.athena.sase-1yx.4.1.2/README.md) | sase-1yx hood | completed |
| [sase-1yx.4.1.3](../agents/bbugyi200.athena.sase-1yx.4.1.3/README.md) | sase-1yx hood | completed |
| [sase-1yx.4.1.4](../agents/bbugyi200.athena.sase-1yx.4.1.4/README.md) | sase-1yx hood | completed |
| [sase-1yx.4.1.5](../agents/bbugyi200.athena.sase-1yx.4.1.5/README.md) | sase-1yx hood | completed |
| [sase-1yx.4.1.6](../agents/bbugyi200.athena.sase-1yx.4.1.6/README.md) | sase-1yx hood | completed |
| [sase-1yx.4.1.7](../agents/bbugyi200.athena.sase-1yx.4.1.7/README.md) | sase-1yx hood | completed |
| [sase-1yx.4.1.8](../agents/bbugyi200.athena.sase-1yx.4.1.8/README.md) | sase-1yx hood | completed |
| [sase-1yx.4.1.9](../agents/bbugyi200.athena.sase-1yx.4.1.9/README.md) | sase-1yx hood | completed |
| [sase-1yx.4.1.land](../agents/bbugyi200.athena.sase-1yx.4.1.land/README.md) | sase-1yx hood | completed |
| … and 22 more in the [hood roster](../users/bbugyi200/machines/athena/hoods/sase-1yx/README.md) | sase-1yx hood | — |
