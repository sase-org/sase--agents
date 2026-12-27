# Session: 1oe

[Agent Hoods](../README.md) / [bbugyi200](../users/bbugyi200/README.md) / [athena](../users/bbugyi200/machines/athena/README.md) / [1oe](../users/bbugyi200/machines/athena/hoods/1oe/README.md) / 1oe

Owner: `bbugyi200.athena` · Hood: `1oe` · Members: 10

## Lineage

```mermaid
flowchart TD
  n0["1oe--mon-2 [completed]"]
  n1["1oe--mon-1 [failed]"]
  n0 --> n1
  n2["1oe--mon [failed]"]
  n0 --> n2
  n3["1oe--gate [completed]"]
  n0 --> n3
  n4["1oe--3 [completed]"]
  n0 --> n4
  n5["1oe--2 [completed]"]
  n0 --> n5
  n6["1oe--mon-0 [failed]"]
  n0 --> n6
  n7["1oe--plan [completed]"]
  n0 --> n7
  n8["1oe--1 [completed]"]
  n0 --> n8
  n9["1oe--code [completed]"]
  n0 --> n9
```

The diagram is an optional enhancement; the ordered table below contains the same lineage in accessible text.

| Role | Agent | State | Model / provider | Timing | Commits | Prompt | Chat |
|---|---|---|---|---|---:|---|---|
| <a id="member-mon-2"></a>mon-2 | 1oe--mon-2 | completed | grok-4.6 / grok | 2026-12-18T21:15:57.726079+00:00 → 2026-12-18T21:45:34.563668+00:00 | 0 | — | — |
| <a id="member-mon-1"></a>mon-1 | 1oe--mon-1 | failed | grok-4.6 / grok | 2026-12-18T19:18:39.335671+00:00 → 2026-12-18T20:13:02.003282+00:00 | 0 | — | [Chat](../agents/bbugyi200.athena.1oe--mon-1/chat.md) |
| <a id="member-mon"></a>mon | 1oe--mon | failed | gpt-6-luna / codex | 2026-12-18T18:01:08.955420+00:00 → 2026-12-18T18:04:44.845642+00:00 | 0 | — | [Chat](../agents/bbugyi200.athena.1oe--mon/chat.md) |
| <a id="member-gate"></a>gate | 1oe--gate | completed | gpt-6.3-astra / codex | 2026-12-18T17:00:17.483690+00:00 → 2026-12-18T17:10:40.673416+00:00 | 0 | — | [Chat](../agents/bbugyi200.athena.1oe--gate/chat.md) |
| <a id="member-3"></a>3 | 1oe--3 | completed | grok-4.6 / grok | 2026-12-18T20:43:15.820727+00:00 → 2026-12-18T21:17:08.321011+00:00 | 0 | [Prompt](../agents/bbugyi200.athena.1oe--3/prompt.md) | [Chat](../agents/bbugyi200.athena.1oe--3/chat.md) |
| <a id="member-2"></a>2 | 1oe--2 | completed | grok-4.6 / grok | 2026-12-18T19:06:12.526574+00:00 → 2026-12-18T19:20:17.451214+00:00 | 0 | [Prompt](../agents/bbugyi200.athena.1oe--2/prompt.md) | [Chat](../agents/bbugyi200.athena.1oe--2/chat.md) |
| <a id="member-mon-0"></a>mon-0 | 1oe--mon-0 | failed | gpt-6-luna / codex | 2026-12-18T18:18:09.662282+00:00 → 2026-12-18T18:44:31.378475+00:00 | 0 | — | [Chat](../agents/bbugyi200.athena.1oe--mon-0/chat.md) |
| <a id="member-plan"></a>plan | 1oe--plan | completed | gpt-6.3-astra / codex | 2026-12-18T16:54:18.695677+00:00 → 2026-12-18T17:00:27.206250+00:00 | 0 | [Prompt](../agents/bbugyi200.athena.1oe--plan/prompt.md) | [Chat](../agents/bbugyi200.athena.1oe--plan/chat.md) |
| <a id="member-1"></a>1 | 1oe--1 | completed | gpt-6-luna / codex | 2026-12-18T18:14:36.140782+00:00 → 2026-12-18T18:19:00.182597+00:00 | 0 | [Prompt](../agents/bbugyi200.athena.1oe--1/prompt.md) | [Chat](../agents/bbugyi200.athena.1oe--1/chat.md) |
| <a id="member-code"></a>code | 1oe--code | completed | gpt-6-luna / codex | 2026-12-18T17:32:12.587037+00:00 → 2026-12-18T18:02:22.953148+00:00 | 0 | [Prompt](../agents/bbugyi200.athena.1oe--code/prompt.md) | [Chat](../agents/bbugyi200.athena.1oe--code/chat.md) |
