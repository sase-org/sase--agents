# Session: pw.f0

[Agent Hoods](../README.md) / [bbugyi200](../users/bbugyi200/README.md) / [athena](../users/bbugyi200/machines/athena/README.md) / [pw](../users/bbugyi200/machines/athena/hoods/pw/README.md) / pw.f0

Owner: `bbugyi200.athena` · Hood: `pw` · Members: 2

## Lineage

```mermaid
flowchart TD
  n0["pw.f0--plan [dismissed]"]
  n1["pw.f0--code [completed]"]
  n0 --> n1
```

The diagram is an optional enhancement; the ordered table below contains the same lineage in accessible text.

| Role | Agent | State | Model / provider | Timing | Commits | Prompt | Chat |
|---|---|---|---|---|---:|---|---|
| <a id="member-plan"></a>plan | pw.f0--plan | dismissed | opus / claude | 2026-07-31T07:02:11.859082 → 2026-07-31T07:25:28.508945 | 0 | [Prompt](../agents/bbugyi200.athena.pw.f0--plan/prompt.md) | [Chat](../agents/bbugyi200.athena.pw.f0--plan/chat.md) |
| <a id="member-code"></a>code | pw.f0--code | completed | sonnet / claude | 2026-07-31T11:09:17.186233+00:00 | [1](../agents/bbugyi200.athena.pw.f0--code/README.md#commits) | — | [Chat](../agents/bbugyi200.athena.pw.f0--code/chat.md) |

## Commits

| Role | Repo | Commit | Subject | Committed |
|---|---|---|---|---|
| code | — | `e5361f4` | feat(llm-provider): hide fakey from model pickers and %model completion | 2026-07-31 07:22:44 EDT |

## Neighbors

| Agent | Relation | State |
|---|---|---|
| [pw](bbugyi200.athena.pw.md) (session · 2) | ancestor | completed 1, dismissed 1 |
