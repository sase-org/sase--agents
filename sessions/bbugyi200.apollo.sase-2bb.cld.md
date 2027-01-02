# Session: sase-2bb.cld

[Agent Hoods](../README.md) / [bbugyi200](../users/bbugyi200/README.md) / [apollo](../users/bbugyi200/machines/apollo/README.md) / [sase-2bb](../users/bbugyi200/machines/apollo/hoods/sase-2bb/README.md) / sase-2bb.cld

Owner: `bbugyi200.apollo` · Hood: `sase-2bb` · Members: 3

## Lineage

```mermaid
flowchart TD
  n0["sase-2bb.cld--mon [completed]"]
  n1["sase-2bb.cld--0 [completed]"]
  n0 --> n1
  n2["sase-2bb.cld--1 [completed]"]
  n0 --> n2
```

The diagram is an optional enhancement; the ordered table below contains the same lineage in accessible text.

| Role | Agent | State | Model / provider | Timing | Commits | Prompt | Chat |
|---|---|---|---|---|---:|---|---|
| <a id="member-mon"></a>mon | sase-2bb.cld--mon | completed | opus / claude | 2027-01-02T00:14:06.020875+00:00 → 2027-01-02T00:41:29.886111+00:00 | 0 | — | [Chat](../agents/bbugyi200.apollo.sase-2bb.cld--mon/chat.md) |
| <a id="member-0"></a>0 | sase-2bb.cld--0 | completed | opus / claude | 2027-01-01T23:47:44.449622+00:00 → 2027-01-02T00:15:23.224277+00:00 | 0 | [Prompt](../agents/bbugyi200.apollo.sase-2bb.cld--0/prompt.md) | [Chat](../agents/bbugyi200.apollo.sase-2bb.cld--0/chat.md) |
| <a id="member-1"></a>1 | sase-2bb.cld--1 | completed | opus / claude | 2027-01-02T00:41:29.585953+00:00 → 2027-01-02T00:46:15.579704+00:00 | 0 | [Prompt](../agents/bbugyi200.apollo.sase-2bb.cld--1/prompt.md) | [Chat](../agents/bbugyi200.apollo.sase-2bb.cld--1/chat.md) |

## Variables

| Role | Variable | Value |
|---|---|---|
| 1 | `artifacts` | \[{kind: markdown, label: research:202701/sase\_delete\_things\_critique\_\_cld.md, path: /home/bryan/.sase/artifacts/agents/gh\_sase-org\_\_sase/20270101194030/sase\_delete\_things\_critique\_\_cld-88c86cd785b5.m… |

#### artifacts

**Role:** `1`

```yaml
- kind: markdown
  label: research:202701/sase_delete_things_critique__cld.md
  path: /home/bryan/.sase/artifacts/agents/gh_sase-org__sase/20270101194030/sase_delete_things_critique__cld-88c86cd785b5.md
  ref: file:explicit:7efbdf66460123d91e1e1cf3
  source_path: /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_17/sase/repos/research/202701/sase_delete_things_critique__cld.md
```

Values are truncated for display; see each member's agent meta.json for the full values.

## Neighbors

| Agent | Relation | State |
|---|---|---|
| [sase-2bb.cdx](../agents/bbugyi200.apollo.sase-2bb.cdx/README.md) | sase-2bb hood | completed |
| [sase-2bb.final](../agents/bbugyi200.apollo.sase-2bb.final/README.md) | sase-2bb hood | completed |
| [sase-2bb.gem](bbugyi200.apollo.sase-2bb.gem.md) (session · 5) | sase-2bb hood | completed 4, failed 1 |
| [sase-2bb.grk](../agents/bbugyi200.apollo.sase-2bb.grk/README.md) | sase-2bb hood | completed |
| [sase-2bb.image](bbugyi200.apollo.sase-2bb.image.md) (session · 3) | sase-2bb hood | completed 2, failed 1 |
| [sase-2bb.linker](../agents/bbugyi200.apollo.sase-2bb.linker/README.md) | sase-2bb hood | completed |
