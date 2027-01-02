# Session: sase-2bb.image

[Agent Hoods](../README.md) / [bbugyi200](../users/bbugyi200/README.md) / [apollo](../users/bbugyi200/machines/apollo/README.md) / [sase-2bb](../users/bbugyi200/machines/apollo/hoods/sase-2bb/README.md) / sase-2bb.image

Owner: `bbugyi200.apollo` · Hood: `sase-2bb` · Members: 3

## Lineage

```mermaid
flowchart TD
  n0["sase-2bb.image--mon [failed]"]
  n1["sase-2bb.image--0 [completed]"]
  n0 --> n1
  n2["sase-2bb.image--1 [completed]"]
  n0 --> n2
```

The diagram is an optional enhancement; the ordered table below contains the same lineage in accessible text.

| Role | Agent | State | Model / provider | Timing | Commits | Prompt | Chat |
|---|---|---|---|---|---:|---|---|
| <a id="member-mon"></a>mon | sase-2bb.image--mon | failed | gpt-6.3-astra / codex | 2027-01-02T01:13:39.293750+00:00 → 2027-01-02T01:15:41.388575+00:00 | 0 | — | [Chat](../agents/bbugyi200.apollo.sase-2bb.image--mon/chat.md) |
| <a id="member-0"></a>0 | sase-2bb.image--0 | completed | gpt-6.3-astra / codex | 2027-01-02T01:09:35.907241+00:00 → 2027-01-02T01:14:24.532915+00:00 | 0 | [Prompt](../agents/bbugyi200.apollo.sase-2bb.image--0/prompt.md) | [Chat](../agents/bbugyi200.apollo.sase-2bb.image--0/chat.md) |
| <a id="member-1"></a>1 | sase-2bb.image--1 | completed | gpt-6.3-astra / codex | 2027-01-02T01:15:41.231296+00:00 → 2027-01-02T01:20:32.725632+00:00 | 0 | [Prompt](../agents/bbugyi200.apollo.sase-2bb.image--1/prompt.md) | [Chat](../agents/bbugyi200.apollo.sase-2bb.image--1/chat.md) |

## Variables

| Role | Variable | Value |
|---|---|---|
| 1 | `artifacts` | \[{kind: image, label: What SASE should delete — infographic, path: /home/bryan/.sase/artifacts/agents/gh\_sase-org\_\_sase/20270101201457/what\_sase\_should\_delete\_infographic-29414c2a7512.png, ref: file:… |

#### artifacts

**Role:** `1`

```yaml
- kind: image
  label: What SASE should delete — infographic
  path: /home/bryan/.sase/artifacts/agents/gh_sase-org__sase/20270101201457/what_sase_should_delete_infographic-29414c2a7512.png
  ref: file:explicit:17199e0f602893bdb87900be
  source_path: /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/sase/repos/research/202701/what_sase_should_delete/what_sase_should_delete_infographic.png
```

Values are truncated for display; see each member's agent meta.json for the full values.

## Neighbors

| Agent | Relation | State |
|---|---|---|
| [sase-2bb.cdx](../agents/bbugyi200.apollo.sase-2bb.cdx/README.md) | sase-2bb hood | completed |
| [sase-2bb.cld](bbugyi200.apollo.sase-2bb.cld.md) (session · 3) | sase-2bb hood | completed 3 |
| [sase-2bb.final](../agents/bbugyi200.apollo.sase-2bb.final/README.md) | sase-2bb hood | completed |
| [sase-2bb.gem](bbugyi200.apollo.sase-2bb.gem.md) (session · 5) | sase-2bb hood | completed 4, failed 1 |
| [sase-2bb.grk](../agents/bbugyi200.apollo.sase-2bb.grk/README.md) | sase-2bb hood | completed |
| [sase-2bb.linker](../agents/bbugyi200.apollo.sase-2bb.linker/README.md) | sase-2bb hood | completed |
