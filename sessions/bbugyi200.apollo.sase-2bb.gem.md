# Session: sase-2bb.gem

[Agent Hoods](../README.md) / [bbugyi200](../users/bbugyi200/README.md) / [apollo](../users/bbugyi200/machines/apollo/README.md) / [sase-2bb](../users/bbugyi200/machines/apollo/hoods/sase-2bb/README.md) / sase-2bb.gem

Owner: `bbugyi200.apollo` · Hood: `sase-2bb` · Members: 5

## Lineage

```mermaid
flowchart TD
  n0["sase-2bb.gem--mon [failed]"]
  n1["sase-2bb.gem--2 [completed]"]
  n0 --> n1
  n2["sase-2bb.gem--1 [completed]"]
  n0 --> n2
  n3["sase-2bb.gem--mon-0 [completed]"]
  n0 --> n3
  n4["sase-2bb.gem--0 [completed]"]
  n0 --> n4
```

The diagram is an optional enhancement; the ordered table below contains the same lineage in accessible text.

| Role | Agent | State | Model / provider | Timing | Commits | Prompt | Chat |
|---|---|---|---|---|---:|---|---|
| <a id="member-mon"></a>mon | sase-2bb.gem--mon | failed | gemini-4-neon-xhigh / agy | 2027-01-02T00:04:50.968310+00:00 → 2027-01-02T00:16:13.669249+00:00 | 0 | — | [Chat](../agents/bbugyi200.apollo.sase-2bb.gem--mon/chat.md) |
| <a id="member-2"></a>2 | sase-2bb.gem--2 | completed | gemini-4-neon-xhigh / agy | 2027-01-02T00:43:02.220025+00:00 → 2027-01-02T00:47:54.371209+00:00 | 0 | [Prompt](../agents/bbugyi200.apollo.sase-2bb.gem--2/prompt.md) | [Chat](../agents/bbugyi200.apollo.sase-2bb.gem--2/chat.md) |
| <a id="member-1"></a>1 | sase-2bb.gem--1 | completed | gemini-4-neon-xhigh / agy | 2027-01-02T00:16:13.459464+00:00 → 2027-01-02T00:20:49.082560+00:00 | 0 | [Prompt](../agents/bbugyi200.apollo.sase-2bb.gem--1/prompt.md) | [Chat](../agents/bbugyi200.apollo.sase-2bb.gem--1/chat.md) |
| <a id="member-mon-0"></a>mon-0 | sase-2bb.gem--mon-0 | completed | gemini-4-neon-xhigh / agy | 2027-01-02T00:19:05.669019+00:00 → 2027-01-02T00:42:13.922407+00:00 | 0 | — | [Chat](../agents/bbugyi200.apollo.sase-2bb.gem--mon-0/chat.md) |
| <a id="member-0"></a>0 | sase-2bb.gem--0 | completed | gemini-4-neon-xhigh / agy | 2027-01-01T23:48:23.857346+00:00 → 2027-01-02T00:06:38.925407+00:00 | 0 | [Prompt](../agents/bbugyi200.apollo.sase-2bb.gem--0/prompt.md) | [Chat](../agents/bbugyi200.apollo.sase-2bb.gem--0/chat.md) |

## Variables

| Role | Variable | Value |
|---|---|---|
| 2 | `artifacts` | \[{kind: markdown, label: research:202701/critique\_sase\_delete\_things\_\_gem.md, path: /home/bryan/.sase/artifacts/agents/gh\_sase-org\_\_sase/20270101194112/critique\_sase\_delete\_things\_\_gem-ce8763365428.m… |

#### artifacts

**Role:** `2`

```yaml
- kind: markdown
  label: research:202701/critique_sase_delete_things__gem.md
  path: /home/bryan/.sase/artifacts/agents/gh_sase-org__sase/20270101194112/critique_sase_delete_things__gem-ce8763365428.md
  ref: file:explicit:c1ed66127c4c286766a8e3bb
  source_path: /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_19/sase/repos/research/202701/critique_sase_delete_things__gem.md
```

Values are truncated for display; see each member's agent meta.json for the full values.

## Neighbors

| Agent | Relation | State |
|---|---|---|
| [sase-2bb.cdx](../agents/bbugyi200.apollo.sase-2bb.cdx/README.md) | sase-2bb hood | completed |
| [sase-2bb.cld](bbugyi200.apollo.sase-2bb.cld.md) (session · 3) | sase-2bb hood | completed 3 |
| [sase-2bb.final](../agents/bbugyi200.apollo.sase-2bb.final/README.md) | sase-2bb hood | completed |
| [sase-2bb.grk](../agents/bbugyi200.apollo.sase-2bb.grk/README.md) | sase-2bb hood | completed |
| [sase-2bb.image](bbugyi200.apollo.sase-2bb.image.md) (session · 3) | sase-2bb hood | completed 2, failed 1 |
| [sase-2bb.linker](../agents/bbugyi200.apollo.sase-2bb.linker/README.md) | sase-2bb hood | completed |
