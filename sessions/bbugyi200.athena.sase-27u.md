# Session: sase-27u

[Agent Hoods](../README.md) / [bbugyi200](../users/bbugyi200/README.md) / [athena](../users/bbugyi200/machines/athena/README.md) / [sase-27u](../users/bbugyi200/machines/athena/hoods/sase-27u/README.md) / sase-27u

Owner: `bbugyi200.athena` · Hood: `sase-27u` · Members: 3 · Bead: [sase-27u](https://github.com/sase-org/sase--beads/blob/main/pages/sase-27u/README.md)

## Lineage

```mermaid
flowchart TD
  n0["sase-27u--plan [completed]"]
  n1["sase-27u--gate [completed]"]
  n0 --> n1
  n2["sase-27u--code [completed]"]
  n0 --> n2
```

The diagram is an optional enhancement; the ordered table below contains the same lineage in accessible text.

| Role | Agent | State | Model / provider | Timing | Commits | Prompt | Chat |
|---|---|---|---|---|---:|---|---|
| <a id="member-plan"></a>plan | sase-27u--plan | completed | opus / claude | 2026-12-30T04:47:06.735996+00:00 → 2026-12-30T04:52:03.642366+00:00 | 0 | [Prompt](../agents/bbugyi200.athena.sase-27u--plan/prompt.md) | [Chat](../agents/bbugyi200.athena.sase-27u--plan/chat.md) |
| <a id="member-gate"></a>gate | sase-27u--gate | completed | opus / claude | 2026-12-30T05:31:10.142955+00:00 → 2026-12-30T05:35:25.130469+00:00 | 0 | — | [Chat](../agents/bbugyi200.athena.sase-27u--gate/chat.md) |
| <a id="member-code"></a>code | sase-27u--code | completed | gemini-4-neon-xhigh / agy | 2026-12-30T10:23:34.280452+00:00 → 2026-12-30T11:35:40.522078+00:00 | [1](../agents/bbugyi200.athena.sase-27u--code/README.md#commits) | [Prompt](../agents/bbugyi200.athena.sase-27u--code/prompt.md) | [Chat](../agents/bbugyi200.athena.sase-27u--code/chat.md) |

## Commits

| Role | Repo | Commit | Subject | Committed |
|---|---|---|---|---|
| code | sase | [`d2ed199`](https://github.com/sase-org/sase/commit/d2ed199bf59e25954c216fc1faac456d9f7a4bf7) | feat(tui): show machine-limit pair first in Agents header queue breakdown | 2026-12-30 06:34:20 EST |
