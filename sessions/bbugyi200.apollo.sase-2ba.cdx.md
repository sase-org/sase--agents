# Session: sase-2ba.cdx

[Agent Hoods](../README.md) / [bbugyi200](../users/bbugyi200/README.md) / [apollo](../users/bbugyi200/machines/apollo/README.md) / [sase-2ba](../users/bbugyi200/machines/apollo/hoods/sase-2ba/README.md) / sase-2ba.cdx

Owner: `bbugyi200.apollo` · Hood: `sase-2ba` · Members: 2

## Lineage

```mermaid
flowchart TD
  n0["sase-2ba.cdx--plan [completed]"]
  n1["sase-2ba.cdx--worker [completed]"]
  n0 --> n1
```

The diagram is an optional enhancement; the ordered table below contains the same lineage in accessible text.

| Role | Agent | State | Model / provider | Timing | Commits | Prompt | Chat |
|---|---|---|---|---|---:|---|---|
| <a id="member-plan"></a>plan | sase-2ba.cdx--plan | completed | gpt-6.3-astra / codex | 2027-01-01T23:43:38.716244+00:00 → 2027-01-01T23:58:21.449855+00:00 | 0 | [Prompt](../agents/bbugyi200.apollo.sase-2ba.cdx--plan/prompt.md) | [Chat](../agents/bbugyi200.apollo.sase-2ba.cdx--plan/chat.md) |
| <a id="member-worker"></a>worker | sase-2ba.cdx--worker | completed | gpt-6.3-astra / codex | 2027-01-01T23:54:00.739718+00:00 → 2027-01-01T23:58:21.449855+00:00 | 0 | — | [Chat](../agents/bbugyi200.apollo.sase-2ba.cdx--worker/chat.md) |

## Variables

| Role | Variable | Value |
|---|---|---|
| plan | `artifacts` | \[{kind: markdown, label: research:202701/agents\_show\_assigned\_bead\_\_cdx.md, path: /home/bryan/.sase/artifacts/agents/gh\_sase-org\_\_sase/20270101184300/agents\_show\_assigned\_bead\_\_cdx-baf6efc94358.md, r… |

#### artifacts

**Role:** `plan`

```yaml
- kind: markdown
  label: research:202701/agents_show_assigned_bead__cdx.md
  path: /home/bryan/.sase/artifacts/agents/gh_sase-org__sase/20270101184300/agents_show_assigned_bead__cdx-baf6efc94358.md
  ref: file:explicit:ba39b2c9bd47785a263af1c7
  source_path: /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_12/sase/repos/research/202701/agents_show_assigned_bead__cdx.md
```

Values are truncated for display; see each member's agent meta.json for the full values.

## Neighbors

| Agent | Relation | State |
|---|---|---|
| [sase-2ba.cld](bbugyi200.apollo.sase-2ba.cld.md) (session · 3) | sase-2ba hood | completed 3 |
| [sase-2ba.final](bbugyi200.apollo.sase-2ba.final.md) (session · 3) | sase-2ba hood | completed 3 |
| [sase-2ba.gem](../agents/bbugyi200.apollo.sase-2ba.gem/README.md) | sase-2ba hood | completed |
| [sase-2ba.grk](../agents/bbugyi200.apollo.sase-2ba.grk/README.md) | sase-2ba hood | completed |
| [sase-2ba.image](../agents/bbugyi200.apollo.sase-2ba.image/README.md) | sase-2ba hood | completed |
| [sase-2ba.linker](../agents/bbugyi200.apollo.sase-2ba.linker/README.md) | sase-2ba hood | completed |
| [sase-2ba.plan](bbugyi200.apollo.sase-2ba.plan.md) (session · 3) | sase-2ba hood | completed 2, waiting 1 |
