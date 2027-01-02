# Session: sase-2bh

[Agent Hoods](../README.md) / [bbugyi200](../users/bbugyi200/README.md) / [apollo](../users/bbugyi200/machines/apollo/README.md) / [sase-2bh](../users/bbugyi200/machines/apollo/hoods/sase-2bh/README.md) / sase-2bh

Owner: `bbugyi200.apollo` · Hood: `sase-2bh` · Members: 4 · Bead: [sase-2bh](https://github.com/sase-org/sase--beads/blob/main/pages/sase-2bh/README.md)

## Lineage

```mermaid
flowchart TD
  n0["sase-2bh--review [completed]"]
  n1["sase-2bh--code [completed]"]
  n0 --> n1
  n2["sase-2bh--plan [completed]"]
  n0 --> n2
  n3["sase-2bh--gate [completed]"]
  n0 --> n3
```

The diagram is an optional enhancement; the ordered table below contains the same lineage in accessible text.

| Role | Agent | State | Model / provider | Timing | Commits | Prompt | Chat |
|---|---|---|---|---|---:|---|---|
| <a id="member-review"></a>review | sase-2bh--review | completed | gpt-6.3-astra / codex | 2027-01-02T02:58:04.047531+00:00 → 2027-01-02T03:12:05.922694+00:00 | 0 | — | [Chat](../agents/bbugyi200.apollo.sase-2bh--review/chat.md) |
| <a id="member-code"></a>code | sase-2bh--code | completed | opus / claude | 2027-01-02T12:06:11.800757+00:00 → 2027-01-02T18:51:18.976890+00:00 | [1](../agents/bbugyi200.apollo.sase-2bh--code/README.md#commits) | [Prompt](../agents/bbugyi200.apollo.sase-2bh--code/prompt.md) | [Chat](../agents/bbugyi200.apollo.sase-2bh--code/chat.md) |
| <a id="member-plan"></a>plan | sase-2bh--plan | completed | opus / claude | 2027-01-02T02:47:24.391866+00:00 → 2027-01-02T03:12:05.922694+00:00 | 0 | [Prompt](../agents/bbugyi200.apollo.sase-2bh--plan/prompt.md) | [Chat](../agents/bbugyi200.apollo.sase-2bh--plan/chat.md) |
| <a id="member-gate"></a>gate | sase-2bh--gate | completed | gpt-6.3-astra / codex | 2027-01-02T12:05:31.586869+00:00 → 2027-01-02T12:06:02.427566+00:00 | 0 | — | [Chat](../agents/bbugyi200.apollo.sase-2bh--gate/chat.md) |

## Commits

| Role | Repo | Commit | Subject | Committed |
|---|---|---|---|---|
| code | sase | [`08667ba`](https://github.com/sase-org/sase/commit/08667ba016379b9a96b6ce2ff1125437245c9892) | feat(bead): let an agent tag a bead's followers in a note | 2027-01-02 13:50:04 EST |

## Variables

| Role | Variable | Value |
|---|---|---|
| review | `grill_notes` | \[Clarified that @followers uses local records because another machine’s live followers are invisible to the writer., Specified exact session IDs, retry order, name collisions and self-exclusion so a… |

#### grill_notes

**Role:** `review`

```yaml
- Clarified that @followers uses local records because another machine’s live followers are invisible to the writer.
- Specified exact session IDs, retry order, name collisions and self-exclusion so a tag cannot go to the wrong agent.
- Added warnings for empty groups, skipped names and tracking failures because a saved note can reach no follower.
- Kept existing file reads and protected explicit attachments because a filename such as demo-7.opus can also be a tag.
- Separated batch scanning from per-bead matching so one note cannot attach a tag as a file on another bead.
- Put matching and read eligibility in Rust so the store query, reminders, refusals and delivery agree without waking unrelated followers.
- Distinguished omitted tags from an explicit empty edit and required cache invalidation so replay and cached notes agree.
- Preserved positional origin calls and documented mixed-version limits because old cores can read a note but lose tags on rewrite.
- Matched edits by note ID and included finished and unknown recipients so old read times and incomplete counts cannot mislead the author.
- Added tests for sync, monitor handoffs, cutoffs and recovery because the change must reach the right session until read.
- Pointed verification at isolated bead stores because SASE_HOME alone does not select the store.
```

Values are truncated for display; see each member's agent meta.json for the full values.
