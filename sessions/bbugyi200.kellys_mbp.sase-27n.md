# Session: sase-27n

[Agent Hoods](../README.md) / [bbugyi200](../users/bbugyi200/README.md) / [kellys\_mbp](../users/bbugyi200/machines/kellys_mbp/README.md) / [sase-27n](../users/bbugyi200/machines/kellys_mbp/hoods/sase-27n/README.md) / sase-27n

Owner: `bbugyi200.kellys_mbp` · Hood: `sase-27n` · Members: 3 · Bead: [sase-27n](https://github.com/sase-org/sase--beads/blob/main/pages/sase-27n/README.md)

## Lineage

```mermaid
flowchart TD
  n0["sase-27n--plan [completed]"]
  n1["sase-27n--gem [completed]"]
  n0 --> n1
  n2["sase-27n--cdx [active]"]
  n0 --> n2
```

The diagram is an optional enhancement; the ordered table below contains the same lineage in accessible text.

| Role | Agent | State | Model / provider | Timing | Commits | Prompt | Chat |
|---|---|---|---|---|---:|---|---|
| <a id="member-plan"></a>plan | sase-27n--plan | completed | opus / claude | 2026-12-29T18:01:23.058661+00:00 → 2026-12-29T18:55:10.911944+00:00 | 0 | [Prompt](../agents/bbugyi200.kellys_mbp.sase-27n--plan/prompt.md) | [Chat](../agents/bbugyi200.kellys_mbp.sase-27n--plan/chat.md) |
| <a id="member-gem"></a>gem | sase-27n--gem | completed | gemini-4-neon-xhigh / agy | 2026-12-29T18:43:38.490771+00:00 → 2026-12-29T18:55:10.911944+00:00 | 0 | — | [Chat](../agents/bbugyi200.kellys_mbp.sase-27n--gem/chat.md) |
| <a id="member-cdx"></a>cdx | sase-27n--cdx | active | gpt-6.3-astra / codex | 2026-12-29T18:13:03.726954+00:00 | 0 | — | [Chat](../agents/bbugyi200.kellys_mbp.sase-27n--cdx/chat.md) |

## Variables

| Role | Variable | Value |
|---|---|---|
| cdx | `artifacts` | \[{kind: markdown, label: research:202612/release\_branch\_merge\_back/release\_branch\_merge\_back\_\_cdx.md, path: /Users/bbugyi/.sase/artifacts/agents/gh\_sase-org\_\_sase/20261229131303/release\_branch\_merge\_… |
| gem | `artifacts` | \[{kind: markdown, label: research:202612/release\_branch\_merge\_back/release\_branch\_merge\_back.md, path: /Users/bbugyi/.sase/artifacts/agents/gh\_sase-org\_\_sase/20261229134338/release\_branch\_merge\_back-… |
| plan | `artifacts` | \[{kind: markdown, label: research:202612/release\_branch\_merge\_back/release\_branch\_merge\_back\_\_cld.md, path: /Users/bbugyi/.sase/artifacts/agents/gh\_sase-org\_\_sase/20261229130056/release\_branch\_merge\_… |

#### artifacts

**Role:** `cdx`

```yaml
- kind: markdown
  label: research:202612/release_branch_merge_back/release_branch_merge_back__cdx.md
  path: /Users/bbugyi/.sase/artifacts/agents/gh_sase-org__sase/20261229131303/release_branch_merge_back__cdx-9fd113a2e3f9.md
  ref: file:explicit:b13e7bcc1bd1a72d94ebf097
  source_path: /Users/bbugyi/Library/Application Support/sase/workspaces/sase-org/sase/sase_10/sase/repos/research/202612/release_branch_merge_back/release_branch_merge_back__cdx.md
```

#### artifacts

**Role:** `gem`

```yaml
- kind: markdown
  label: research:202612/release_branch_merge_back/release_branch_merge_back.md
  path: /Users/bbugyi/.sase/artifacts/agents/gh_sase-org__sase/20261229134338/release_branch_merge_back-43f04366d3f5.md
  ref: file:explicit:0e2538e9f90adb543bd89111
  source_path: /Users/bbugyi/Library/Application Support/sase/workspaces/sase-org/sase/sase_10/sase/repos/research/202612/release_branch_merge_back/release_branch_merge_back.md
```

#### artifacts

**Role:** `plan`

```yaml
- kind: markdown
  label: research:202612/release_branch_merge_back/release_branch_merge_back__cld.md
  path: /Users/bbugyi/.sase/artifacts/agents/gh_sase-org__sase/20261229130056/release_branch_merge_back__cld-a7ac980c9307.md
  ref: file:explicit:5232ec4aa83e2967500ebcae
  source_path: /Users/bbugyi/Library/Application Support/sase/workspaces/sase-org/sase/sase_10/sase/repos/research/202612/release_branch_merge_back/release_branch_merge_back__cld.md
```

Values are truncated for display; see each member's agent meta.json for the full values.
