# Session: sase-2ba.final

[Agent Hoods](../README.md) / [bbugyi200](../users/bbugyi200/README.md) / [apollo](../users/bbugyi200/machines/apollo/README.md) / [sase-2ba](../users/bbugyi200/machines/apollo/hoods/sase-2ba/README.md) / sase-2ba.final

Owner: `bbugyi200.apollo` · Hood: `sase-2ba` · Members: 3

## Lineage

```mermaid
flowchart TD
  n0["sase-2ba.final--1 [completed]"]
  n1["sase-2ba.final--0 [completed]"]
  n0 --> n1
  n2["sase-2ba.final--mon [completed]"]
  n0 --> n2
```

The diagram is an optional enhancement; the ordered table below contains the same lineage in accessible text.

| Role | Agent | State | Model / provider | Timing | Commits | Prompt | Chat |
|---|---|---|---|---|---:|---|---|
| <a id="member-1"></a>1 | sase-2ba.final--1 | completed | opus / claude | 2027-01-02T01:17:50.096439+00:00 → 2027-01-02T01:22:53.970113+00:00 | 0 | [Prompt](../agents/bbugyi200.apollo.sase-2ba.final--1/prompt.md) | [Chat](../agents/bbugyi200.apollo.sase-2ba.final--1/chat.md) |
| <a id="member-0"></a>0 | sase-2ba.final--0 | completed | opus / claude | 2027-01-02T00:52:07.949552+00:00 → 2027-01-02T01:13:04.554615+00:00 | 0 | [Prompt](../agents/bbugyi200.apollo.sase-2ba.final--0/prompt.md) | [Chat](../agents/bbugyi200.apollo.sase-2ba.final--0/chat.md) |
| <a id="member-mon"></a>mon | sase-2ba.final--mon | completed | opus / claude | 2027-01-02T01:12:17.218836+00:00 → 2027-01-02T01:17:50.360866+00:00 | 0 | — | [Chat](../agents/bbugyi200.apollo.sase-2ba.final--mon/chat.md) |

## Variables

| Role | Variable | Value |
|---|---|---|
| 1 | `artifacts` | \[{kind: markdown, label: research:202701/agents\_tab\_view\_bead/agents\_tab\_view\_bead\_\_final.md, path: /home/bryan/.sase/artifacts/agents/gh\_sase-org\_\_sase/20270101201705/agents\_tab\_view\_bead\_\_final-931… |

#### artifacts

**Role:** `1`

```yaml
- kind: markdown
  label: research:202701/agents_tab_view_bead/agents_tab_view_bead__final.md
  path: /home/bryan/.sase/artifacts/agents/gh_sase-org__sase/20270101201705/agents_tab_view_bead__final-9314f51e42ac.md
  ref: file:explicit:d3f096f4f2dfdaa561a7f7f3
  source_path: /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/sase/repos/research/202701/agents_tab_view_bead/agents_tab_view_bead__final.md
```

Values are truncated for display; see each member's agent meta.json for the full values.

## Neighbors

| Agent | Relation | State |
|---|---|---|
| [sase-2ba.cdx](bbugyi200.apollo.sase-2ba.cdx.md) (session · 2) | sase-2ba hood | completed 2 |
| [sase-2ba.cld](bbugyi200.apollo.sase-2ba.cld.md) (session · 3) | sase-2ba hood | completed 3 |
| [sase-2ba.gem](../agents/bbugyi200.apollo.sase-2ba.gem/README.md) | sase-2ba hood | completed |
| [sase-2ba.grk](../agents/bbugyi200.apollo.sase-2ba.grk/README.md) | sase-2ba hood | completed |
| [sase-2ba.image](../agents/bbugyi200.apollo.sase-2ba.image/README.md) | sase-2ba hood | completed |
| [sase-2ba.linker](../agents/bbugyi200.apollo.sase-2ba.linker/README.md) | sase-2ba hood | completed |
| [sase-2ba.plan](bbugyi200.apollo.sase-2ba.plan.md) (session · 3) | sase-2ba hood | completed 2, waiting 1 |
