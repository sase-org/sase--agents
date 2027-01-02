# Agent: sase-2bh--review

[Agent Hoods](../../README.md) / [bbugyi200](../../users/bbugyi200/README.md) / [apollo](../../users/bbugyi200/machines/apollo/README.md) / [sase-2bh](../../users/bbugyi200/machines/apollo/hoods/sase-2bh/README.md) / [sase-2bh](../../sessions/bbugyi200.apollo.sase-2bh.md) / sase-2bh--review

**Global name:** `bbugyi200.apollo.sase-2bh--review` · **State:** completed · **Source run:** `run-36ea7534ffe02388a5174363cef3ea11`

**Owner:** `bbugyi200.apollo` · **Project:** sase · **Hood:** sase-2bh

## Summary

- Bead: [sase-2bh](https://github.com/sase-org/sase--beads/blob/main/pages/sase-2bh/README.md)
- Model: gpt-6.3-astra
- Provider: codex
- Timing: 2027-01-02T02:58:04.047531+00:00 → 2027-01-02T03:12:05.922694+00:00
- Commits: 0
- Variables: [1](#variables)

## Files

[Chat](chat.md)

## Variables

| Variable | Value |
|---|---|
| `grill_notes` | \[Clarified that @followers uses local records because another machine’s live followers are invisible to the writer., Specified exact session IDs, retry order, name collisions and self-exclusion so a… |

#### grill_notes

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

Values are truncated for display; see [meta.json](meta.json) for the full values.
