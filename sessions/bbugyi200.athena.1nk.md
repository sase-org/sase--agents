# Session: 1nk

[Agent Hoods](../README.md) / [bbugyi200](../users/bbugyi200/README.md) / [athena](../users/bbugyi200/machines/athena/README.md) / [1nk](../users/bbugyi200/machines/athena/hoods/1nk/README.md) / 1nk

Owner: `bbugyi200.athena` · Hood: `1nk` · Members: 3

## Lineage

```mermaid
flowchart TD
  n0["1nk--code [completed]"]
  n1["1nk--gate [completed]"]
  n0 --> n1
  n2["1nk--plan [completed]"]
  n0 --> n2
```

The diagram is an optional enhancement; the ordered table below contains the same lineage in accessible text.

| Role | Agent | State | Model / provider | Timing | Commits | Prompt | Chat |
|---|---|---|---|---|---:|---|---|
| <a id="member-code"></a>code | 1nk--code | completed | grok-4.6 / grok | 2026-12-17T12:48:16.812927+00:00 → 2026-12-17T13:57:22.882077+00:00 | [1](../agents/bbugyi200.athena.1nk--code/README.md#commits) | [Prompt](../agents/bbugyi200.athena.1nk--code/prompt.md) | [Chat](../agents/bbugyi200.athena.1nk--code/chat.md) |
| <a id="member-gate"></a>gate | 1nk--gate | completed | gpt-6.3-astra / codex | 2026-12-17T12:46:46.742524+00:00 → 2026-12-17T12:47:47.436626+00:00 | 0 | — | [Chat](../agents/bbugyi200.athena.1nk--gate/chat.md) |
| <a id="member-plan"></a>plan | 1nk--plan | completed | gpt-6.3-astra / codex | 2026-12-17T12:36:57.957680+00:00 → 2026-12-17T12:44:17.822843+00:00 | 0 | [Prompt](../agents/bbugyi200.athena.1nk--plan/prompt.md) | [Chat](../agents/bbugyi200.athena.1nk--plan/chat.md) |

## Commits

| Role | Repo | Commit | Subject | Committed |
|---|---|---|---|---|
| code | sase | [`ac868eb`](https://github.com/sase-org/sase/commit/ac868ebc8cdaaa3e827b3bcea75b09f545d4d6e3) | fix(agent): align show status with list and surface drain progress | 2026-12-17 08:56:53 EST |
