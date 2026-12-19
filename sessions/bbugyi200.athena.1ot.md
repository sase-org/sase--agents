# Session: 1ot

[Agent Hoods](../README.md) / [bbugyi200](../users/bbugyi200/README.md) / [athena](../users/bbugyi200/machines/athena/README.md) / [1ot](../users/bbugyi200/machines/athena/hoods/1ot/README.md) / 1ot

Owner: `bbugyi200.athena` · Hood: `1ot` · Members: 9

## Lineage

```mermaid
flowchart TD
  n0["1ot--code [completed]"]
  n1["1ot--mon-0 [failed]"]
  n0 --> n1
  n2["1ot--plan [completed]"]
  n0 --> n2
  n3["1ot--1 [completed]"]
  n0 --> n3
  n4["1ot--mon-1 [completed]"]
  n0 --> n4
  n5["1ot--2 [completed]"]
  n0 --> n5
  n6["1ot--gate [completed]"]
  n0 --> n6
  n7["1ot--review [completed]"]
  n0 --> n7
  n8["1ot--mon [failed]"]
  n0 --> n8
```

The diagram is an optional enhancement; the ordered table below contains the same lineage in accessible text.

| Role | Agent | State | Model / provider | Timing | Commits | Prompt | Chat |
|---|---|---|---|---|---:|---|---|
| <a id="member-code"></a>code | 1ot--code | completed | gpt-6.3-astra / codex | 2026-12-19T20:54:59.185446+00:00 → 2026-12-19T21:22:00.388641+00:00 | 0 | [Prompt](../agents/bbugyi200.athena.1ot--code/prompt.md) | [Chat](../agents/bbugyi200.athena.1ot--code/chat.md) |
| <a id="member-mon-0"></a>mon-0 | 1ot--mon-0 | failed | gpt-6.3-astra / codex | 2026-12-19T22:06:10.854401+00:00 → 2026-12-19T23:00:18.623939+00:00 | 0 | — | [Chat](../agents/bbugyi200.athena.1ot--mon-0/chat.md) |
| <a id="member-plan"></a>plan | 1ot--plan | completed | gemini-4-neon-xhigh / agy | 2026-12-19T20:09:44.308373+00:00 → 2026-12-19T20:41:32.471605+00:00 | 0 | [Prompt](../agents/bbugyi200.athena.1ot--plan/prompt.md) | [Chat](../agents/bbugyi200.athena.1ot--plan/chat.md) |
| <a id="member-1"></a>1 | 1ot--1 | completed | gpt-6.3-astra / codex | 2026-12-19T21:59:40.706714+00:00 → 2026-12-19T22:07:03.568440+00:00 | 0 | [Prompt](../agents/bbugyi200.athena.1ot--1/prompt.md) | [Chat](../agents/bbugyi200.athena.1ot--1/chat.md) |
| <a id="member-mon-1"></a>mon-1 | 1ot--mon-1 | completed | gpt-6.3-astra / codex | 2026-12-19T23:05:36.473222+00:00 → 2026-12-19T23:49:17.000764+00:00 | [1](../agents/bbugyi200.athena.1ot--mon-1/README.md#commits) | — | [Chat](../agents/bbugyi200.athena.1ot--mon-1/chat.md) |
| <a id="member-2"></a>2 | 1ot--2 | completed | gpt-6.3-astra / codex | 2026-12-19T23:00:25.515067+00:00 → 2026-12-19T23:06:29.270850+00:00 | 0 | [Prompt](../agents/bbugyi200.athena.1ot--2/prompt.md) | [Chat](../agents/bbugyi200.athena.1ot--2/chat.md) |
| <a id="member-gate"></a>gate | 1ot--gate | completed | gpt-6.3-astra / codex | 2026-12-19T20:51:26.439225+00:00 → 2026-12-19T20:54:17.782091+00:00 | 0 | — | [Chat](../agents/bbugyi200.athena.1ot--gate/chat.md) |
| <a id="member-review"></a>review | 1ot--review | completed | gpt-6.3-astra / codex | 2026-12-19T20:29:50.905604+00:00 → 2026-12-19T20:41:32.471605+00:00 | 0 | — | [Chat](../agents/bbugyi200.athena.1ot--review/chat.md) |
| <a id="member-mon"></a>mon | 1ot--mon | failed | gpt-6.3-astra / codex | 2026-12-19T21:20:51.220288+00:00 → 2026-12-19T21:59:28.345024+00:00 | 0 | — | [Chat](../agents/bbugyi200.athena.1ot--mon/chat.md) |

## Commits

| Role | Repo | Commit | Subject | Committed |
|---|---|---|---|---|
| mon-1 | sase | [`4d2ad9d`](https://github.com/sase-org/sase/commit/4d2ad9de2ae6cb2066d16f6f164eb676160c8637) | fix(monitor): prevent deleted members from reappearing after relaunch | 2026-12-19 18:48:55 EST |
