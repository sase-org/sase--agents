# Session: sase-294

[Agent Hoods](../README.md) / [bbugyi200](../users/bbugyi200/README.md) / [athena](../users/bbugyi200/machines/athena/README.md) / [sase-294](../users/bbugyi200/machines/athena/hoods/sase-294/README.md) / sase-294

Owner: `bbugyi200.athena` · Hood: `sase-294` · Members: 3 · Bead: [sase-294](https://github.com/sase-org/sase--beads/blob/main/pages/sase-294/README.md)

## Lineage

```mermaid
flowchart TD
  n0["sase-294--gate [completed]"]
  n1["sase-294--plan [completed]"]
  n0 --> n1
  n2["sase-294--code [completed]"]
  n0 --> n2
```

The diagram is an optional enhancement; the ordered table below contains the same lineage in accessible text.

| Role | Agent | State | Model / provider | Timing | Commits | Prompt | Chat |
|---|---|---|---|---|---:|---|---|
| <a id="member-gate"></a>gate | sase-294--gate | completed | opus / claude | 2026-12-30T14:11:21.622972+00:00 → 2026-12-30T14:12:38.641896+00:00 | 0 | — | [Chat](../agents/bbugyi200.athena.sase-294--gate/chat.md) |
| <a id="member-plan"></a>plan | sase-294--plan | completed | opus / claude | 2026-12-30T14:04:24.566269+00:00 → 2026-12-30T14:11:00.589555+00:00 | 0 | [Prompt](../agents/bbugyi200.athena.sase-294--plan/prompt.md) | [Chat](../agents/bbugyi200.athena.sase-294--plan/chat.md) |
| <a id="member-code"></a>code | sase-294--code | completed | gemini-4-neon-xhigh / agy | 2026-12-30T14:13:12.179384+00:00 → 2026-12-30T15:30:58.222791+00:00 | [1](../agents/bbugyi200.athena.sase-294--code/README.md#commits) | [Prompt](../agents/bbugyi200.athena.sase-294--code/prompt.md) | [Chat](../agents/bbugyi200.athena.sase-294--code/chat.md) |

## Commits

| Role | Repo | Commit | Subject | Committed |
|---|---|---|---|---|
| code | sase | [`a950633`](https://github.com/sase-org/sase/commit/a950633841aace0e1104b780edc279efa05b88fe) | feat(chops): add with\_coder\_weight helper and weigh refresh\_docs agents | 2026-12-30 10:28:36 EST |
