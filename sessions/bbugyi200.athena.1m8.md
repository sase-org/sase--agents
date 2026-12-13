# Session: 1m8

[Agent Hoods](../README.md) / [bbugyi200](../users/bbugyi200/README.md) / [athena](../users/bbugyi200/machines/athena/README.md) / [1m8](../users/bbugyi200/machines/athena/hoods/1m8/README.md) / 1m8

Owner: `bbugyi200.athena` · Hood: `1m8` · Members: 8

## Lineage

```mermaid
flowchart TD
  n0["1m8--plan [completed]"]
  n1["1m8--mon-0 [failed]"]
  n0 --> n1
  n2["1m8--mon-1 [completed]"]
  n0 --> n2
  n3["1m8--mon [failed]"]
  n0 --> n3
  n4["1m8--1 [completed]"]
  n0 --> n4
  n5["1m8--code [completed]"]
  n0 --> n5
  n6["1m8--gate [completed]"]
  n0 --> n6
  n7["1m8--2 [completed]"]
  n0 --> n7
```

The diagram is an optional enhancement; the ordered table below contains the same lineage in accessible text.

| Role | Agent | State | Model / provider | Timing | Commits | Prompt | Chat |
|---|---|---|---|---|---:|---|---|
| <a id="member-plan"></a>plan | 1m8--plan | completed | opus / claude | 2026-12-13T12:35:26.673770+00:00 → 2026-12-13T12:40:59.904425+00:00 | 0 | [Prompt](../agents/bbugyi200.athena.1m8--plan/prompt.md) | [Chat](../agents/bbugyi200.athena.1m8--plan/chat.md) |
| <a id="member-mon-0"></a>mon-0 | 1m8--mon-0 | failed | grok-4.6 / grok | 2026-12-13T13:10:20.413605+00:00 → 2026-12-13T13:30:25.737370+00:00 | 0 | — | [Chat](../agents/bbugyi200.athena.1m8--mon-0/chat.md) |
| <a id="member-mon-1"></a>mon-1 | 1m8--mon-1 | completed | grok-4.6 / grok | 2026-12-13T13:39:29.185638+00:00 → 2026-12-13T13:51:02.600242+00:00 | [1](../agents/bbugyi200.athena.1m8--mon-1/README.md#commits) | — | [Chat](../agents/bbugyi200.athena.1m8--mon-1/chat.md) |
| <a id="member-mon"></a>mon | 1m8--mon | failed | grok-4.6 / grok | 2026-12-13T13:00:51.463861+00:00 → 2026-12-13T13:07:15.658120+00:00 | 0 | — | [Chat](../agents/bbugyi200.athena.1m8--mon/chat.md) |
| <a id="member-1"></a>1 | 1m8--1 | completed | grok-4.6 / grok | 2026-12-13T13:07:15.256927+00:00 → 2026-12-13T13:11:29.987318+00:00 | 0 | [Prompt](../agents/bbugyi200.athena.1m8--1/prompt.md) | [Chat](../agents/bbugyi200.athena.1m8--1/chat.md) |
| <a id="member-code"></a>code | 1m8--code | completed | grok-4.6 / grok | 2026-12-13T12:44:47.267852+00:00 → 2026-12-13T13:02:13.128786+00:00 | 0 | [Prompt](../agents/bbugyi200.athena.1m8--code/prompt.md) | [Chat](../agents/bbugyi200.athena.1m8--code/chat.md) |
| <a id="member-gate"></a>gate | 1m8--gate | completed | opus / claude | 2026-12-13T12:43:29.777085+00:00 → 2026-12-13T12:44:22.914117+00:00 | 0 | — | [Chat](../agents/bbugyi200.athena.1m8--gate/chat.md) |
| <a id="member-2"></a>2 | 1m8--2 | completed | grok-4.6 / grok | 2026-12-13T13:30:25.575989+00:00 → 2026-12-13T13:40:44.611641+00:00 | 0 | [Prompt](../agents/bbugyi200.athena.1m8--2/prompt.md) | [Chat](../agents/bbugyi200.athena.1m8--2/chat.md) |

## Commits

| Role | Repo | Commit | Subject | Committed |
|---|---|---|---|---|
| mon-1 | sase | [`2ddd64e`](https://github.com/sase-org/sase/commit/2ddd64e75a9a529d5de4190cda9c8251955a20a7) | fix(axe): emit chop recovery notices only for real transitions | 2026-12-13 08:50:42 EST |
