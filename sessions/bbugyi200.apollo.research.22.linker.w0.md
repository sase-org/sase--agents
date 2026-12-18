# Session: research.22.linker.w0

[Agent Hoods](../README.md) / [bbugyi200](../users/bbugyi200/README.md) / [apollo](../users/bbugyi200/machines/apollo/README.md) / [research.22](../users/bbugyi200/machines/apollo/hoods/research.22/README.md) / research.22.linker.w0

Owner: `bbugyi200.apollo` · Hood: `research.22` · Members: 3

## Lineage

```mermaid
flowchart TD
  n0["research.22.linker.w0--mon [failed]"]
  n1["research.22.linker.w0--1 [completed]"]
  n0 --> n1
  n2["research.22.linker.w0--0 [dismissed]"]
  n0 --> n2
```

The diagram is an optional enhancement; the ordered table below contains the same lineage in accessible text.

| Role | Agent | State | Model / provider | Timing | Commits | Prompt | Chat |
|---|---|---|---|---|---:|---|---|
| <a id="member-mon"></a>mon | research.22.linker.w0--mon | failed | opus / claude | 2026-10-18T17:08:50.516005+00:00 → 2026-10-18T17:45:07.457803+00:00 | 0 | — | [Chat](../agents/bbugyi200.apollo.research.22.linker.w0--mon/chat.md) |
| <a id="member-1"></a>1 | research.22.linker.w0--1 | completed | opus / claude | 2026-10-18T17:45:15.487616+00:00 → 2026-10-18T19:44:57.796367+00:00 | [1](../agents/bbugyi200.apollo.research.22.linker.w0--1/README.md#commits) | [Prompt](../agents/bbugyi200.apollo.research.22.linker.w0--1/prompt.md) | [Chat](../agents/bbugyi200.apollo.research.22.linker.w0--1/chat.md) |
| <a id="member-0"></a>0 | research.22.linker.w0--0 | dismissed | opus / claude | 2026-10-18T12:46:59.159158 → 2026-10-18T13:09:59.320011 | 0 | [Prompt](../agents/bbugyi200.apollo.research.22.linker.w0--0/prompt.md) | [Chat](../agents/bbugyi200.apollo.research.22.linker.w0--0/chat.md) |

## Commits

| Role | Repo | Commit | Subject | Committed |
|---|---|---|---|---|
| 1 | sase | [`457dd72`](https://github.com/sase-org/sase/commit/457dd728d517ddba3ece2cabe30bdaff8e6a9db4) | fix(publish): build release artifacts from the release-please tagged commit | 2026-10-18 15:32:32 EDT |

## Variables

| Role | Variable | Value |
|---|---|---|
| 0 | `artifacts` | \[{kind: markdown, label: research:202610/pypi\_release\_reliability\_track0\_remaining\_work.md, path: /home/bryan/.sase/artifacts/agents/gh\_sase-org\_\_sase/20261018123306/pypi\_release\_reliability\_track0\_r… |
| 1 | `artifacts` | \[{kind: markdown, label: research:202610/pypi\_release\_reliability\_track0\_remaining\_work.md, path: /home/bryan/.sase/artifacts/agents/gh\_sase-org\_\_sase/20261018134407/pypi\_release\_reliability\_track0\_r… |

#### artifacts

**Role:** `0`

```yaml
- kind: markdown
  label: research:202610/pypi_release_reliability_track0_remaining_work.md
  path: /home/bryan/.sase/artifacts/agents/gh_sase-org__sase/20261018123306/pypi_release_reliability_track0_remaining_work-66aea90f53f4.md
  ref: file:explicit:9ec15ff6537641c902fde5de
  source_path: /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_12/sase/repos/research/202610/pypi_release_reliability_track0_remaining_work.md
```

#### artifacts

**Role:** `1`

```yaml
- kind: markdown
  label: research:202610/pypi_release_reliability_track0_remaining_work.md
  path: /home/bryan/.sase/artifacts/agents/gh_sase-org__sase/20261018134407/pypi_release_reliability_track0_remaining_work-4a686bddc7a0.md
  ref: file:explicit:18fbcdab4efda8e2f4a334c6
  source_path: /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_12/sase/repos/research/202610/pypi_release_reliability_track0_remaining_work.md
```

Values are truncated for display; see each member's agent meta.json for the full values.

## Neighbors

| Agent | Relation | State |
|---|---|---|
| [research.22.linker](../agents/bbugyi200.apollo.research.22.linker/README.md) | ancestor | dismissed |
| [research.22.cdx](../agents/bbugyi200.apollo.research.22.cdx/README.md) | research.22 hood | dismissed |
| [research.22.cld](../agents/bbugyi200.apollo.research.22.cld/README.md) | research.22 hood | dismissed |
| [research.22.final](../agents/bbugyi200.apollo.research.22.final/README.md) | research.22 hood | dismissed |
| [research.22.gem](../agents/bbugyi200.apollo.research.22.gem/README.md) | research.22 hood | dismissed |
| [research.22.grk](../agents/bbugyi200.apollo.research.22.grk/README.md) | research.22 hood | dismissed |
| [research.22.image](../agents/bbugyi200.apollo.research.22.image/README.md) | research.22 hood | dismissed |
