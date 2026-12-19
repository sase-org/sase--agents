# Session: 1on

[Agent Hoods](../README.md) / [bbugyi200](../users/bbugyi200/README.md) / [athena](../users/bbugyi200/machines/athena/README.md) / [1on](../users/bbugyi200/machines/athena/hoods/1on/README.md) / 1on

Owner: `bbugyi200.athena` · Hood: `1on` · Members: 4

## Lineage

```mermaid
flowchart TD
  n0["1on--code [completed]"]
  n1["1on--gate [completed]"]
  n0 --> n1
  n2["1on--review [completed]"]
  n0 --> n2
  n3["1on--plan [completed]"]
  n0 --> n3
```

The diagram is an optional enhancement; the ordered table below contains the same lineage in accessible text.

| Role | Agent | State | Model / provider | Timing | Commits | Prompt | Chat |
|---|---|---|---|---|---:|---|---|
| <a id="member-code"></a>code | 1on--code | completed | gemini-4-hydrogen-xhigh / agy | 2026-12-19T15:49:12.406347+00:00 → 2026-12-19T17:14:55.650320+00:00 | [1](../agents/bbugyi200.athena.1on--code/README.md#commits) | [Prompt](../agents/bbugyi200.athena.1on--code/prompt.md) | [Chat](../agents/bbugyi200.athena.1on--code/chat.md) |
| <a id="member-gate"></a>gate | 1on--gate | completed | gpt-6.3-astra / codex | 2026-12-19T15:34:08.805383+00:00 → 2026-12-19T15:48:25.813019+00:00 | 0 | — | [Chat](../agents/bbugyi200.athena.1on--gate/chat.md) |
| <a id="member-review"></a>review | 1on--review | completed | gpt-6.3-astra / codex | 2026-12-19T15:25:01.720807+00:00 → 2026-12-19T15:33:52.359541+00:00 | 0 | — | [Chat](../agents/bbugyi200.athena.1on--review/chat.md) |
| <a id="member-plan"></a>plan | 1on--plan | completed | gemini-4-neon-xhigh / agy | 2026-12-19T15:10:17.232969+00:00 → 2026-12-19T15:33:52.359541+00:00 | 0 | [Prompt](../agents/bbugyi200.athena.1on--plan/prompt.md) | [Chat](../agents/bbugyi200.athena.1on--plan/chat.md) |

## Commits

| Role | Repo | Commit | Subject | Committed |
|---|---|---|---|---|
| code | sase | [`a7a1a99`](https://github.com/sase-org/sase/commit/a7a1a9926b317c97163e18bc2f31e004cd499862) | fix(tui): skip cursor update when snippet expansion has no stops | 2026-12-19 12:13:31 EST |
