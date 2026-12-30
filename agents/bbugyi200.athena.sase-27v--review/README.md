# Agent: sase-27v--review

[Agent Hoods](../../README.md) / [bbugyi200](../../users/bbugyi200/README.md) / [athena](../../users/bbugyi200/machines/athena/README.md) / [sase-27v](../../users/bbugyi200/machines/athena/hoods/sase-27v/README.md) / [sase-27v](../../sessions/bbugyi200.athena.sase-27v.md) / sase-27v--review

**Global name:** `bbugyi200.athena.sase-27v--review` · **State:** completed · **Source run:** `run-447ccc9efa5c0d3dd1d010dcd8e0c2b9`

**Owner:** `bbugyi200.athena` · **Project:** sase · **Hood:** sase-27v

## Summary

- Bead: [sase-27v](https://github.com/sase-org/sase--beads/blob/main/pages/sase-27v/README.md)
- Model: gpt-6.3-astra
- Provider: codex
- Timing: 2026-12-30T05:11:02.900543+00:00 → 2026-12-30T05:17:53.460964+00:00
- Commits: 0
- Variables: [1](#variables)

## Files

[Chat](chat.md)

## Variables

| Variable | Value |
|---|---|
| `grill_notes` | \[Required exact tree replay for every non-version repair because git cherry treats meaningful whitespace changes inside strings as equivalent., Added a path-limited search of master when a source hin… |

#### grill_notes

```yaml
- Required exact tree replay for every non-version repair because git cherry treats meaningful whitespace changes inside strings as equivalent.
- Added a path-limited search of master when a source hint is missing or wrong so ordinary cherry-picks can pass without trusting their messages.
- Specified NUL-delimited path handling because Repo.lines can strip a trailing space and misclassify a file as a version file.
- Added a documented refusal for candidate-only merges with three or more parents because git show --remerge-diff skips them.
- Strengthened regression tests for direct and buried repairs, default PR selection, forged source hints, whitespace and merges so only the intended blocker satisfies the tests.
- Separated the real-ref check from release availability so the published v0.20.0 can verify acceptance of both landed repairs.
```

Values are truncated for display; see [meta.json](meta.json) for the full values.
