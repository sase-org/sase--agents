# Session: sase-27v

[Agent Hoods](../README.md) / [bbugyi200](../users/bbugyi200/README.md) / [athena](../users/bbugyi200/machines/athena/README.md) / [sase-27v](../users/bbugyi200/machines/athena/hoods/sase-27v/README.md) / sase-27v

Owner: `bbugyi200.athena` · Hood: `sase-27v` · Members: 7 · Bead: [sase-27v](https://github.com/sase-org/sase--beads/blob/main/pages/sase-27v/README.md)

## Lineage

```mermaid
flowchart TD
  n0["sase-27v--1 [completed]"]
  n1["sase-27v--review [completed]"]
  n0 --> n1
  n2["sase-27v--plan [completed]"]
  n0 --> n2
  n3["sase-27v--mon [failed]"]
  n0 --> n3
  n4["sase-27v--mon-0 [completed]"]
  n0 --> n4
  n5["sase-27v--gate [completed]"]
  n0 --> n5
  n6["sase-27v--code [completed]"]
  n0 --> n6
```

The diagram is an optional enhancement; the ordered table below contains the same lineage in accessible text.

| Role | Agent | State | Model / provider | Timing | Commits | Prompt | Chat |
|---|---|---|---|---|---:|---|---|
| <a id="member-1"></a>1 | sase-27v--1 | completed | gemini-4-neon-xhigh / agy | 2026-12-30T11:06:22.882575+00:00 → 2026-12-30T11:12:29.172586+00:00 | 0 | [Prompt](../agents/bbugyi200.athena.sase-27v--1/prompt.md) | [Chat](../agents/bbugyi200.athena.sase-27v--1/chat.md) |
| <a id="member-review"></a>review | sase-27v--review | completed | gpt-6.3-astra / codex | 2026-12-30T05:11:02.900543+00:00 → 2026-12-30T05:17:53.460964+00:00 | 0 | — | [Chat](../agents/bbugyi200.athena.sase-27v--review/chat.md) |
| <a id="member-plan"></a>plan | sase-27v--plan | completed | opus / claude | 2026-12-30T05:00:48.653192+00:00 → 2026-12-30T05:17:53.460964+00:00 | 0 | [Prompt](../agents/bbugyi200.athena.sase-27v--plan/prompt.md) | [Chat](../agents/bbugyi200.athena.sase-27v--plan/chat.md) |
| <a id="member-mon"></a>mon | sase-27v--mon | failed | gemini-4-neon-xhigh / agy | 2026-12-30T10:28:55.198707+00:00 → 2026-12-30T11:06:09.039395+00:00 | 0 | — | [Chat](../agents/bbugyi200.athena.sase-27v--mon/chat.md) |
| <a id="member-mon-0"></a>mon-0 | sase-27v--mon-0 | completed | gemini-4-neon-xhigh / agy | 2026-12-30T11:11:29.226139+00:00 → 2026-12-30T11:45:40.232849+00:00 | [1](../agents/bbugyi200.athena.sase-27v--mon-0/README.md#commits) | — | [Chat](../agents/bbugyi200.athena.sase-27v--mon-0/chat.md) |
| <a id="member-gate"></a>gate | sase-27v--gate | completed | gpt-6.3-astra / codex | 2026-12-30T05:31:30.798660+00:00 → 2026-12-30T05:32:52.463645+00:00 | 0 | — | [Chat](../agents/bbugyi200.athena.sase-27v--gate/chat.md) |
| <a id="member-code"></a>code | sase-27v--code | completed | gemini-4-neon-xhigh / agy | 2026-12-30T10:13:53.807195+00:00 → 2026-12-30T10:30:04.822279+00:00 | 0 | [Prompt](../agents/bbugyi200.athena.sase-27v--code/prompt.md) | [Chat](../agents/bbugyi200.athena.sase-27v--code/chat.md) |

## Commits

| Role | Repo | Commit | Subject | Committed |
|---|---|---|---|---|
| mon-0 | sase | [`9366034`](https://github.com/sase-org/sase/commit/9366034afb46ff7783e9bf174797043d4ad28dd2) | fix(release-cut): refuse candidates with changes absent from master | 2026-12-30 06:44:38 EST |

## Variables

| Role | Variable | Value |
|---|---|---|
| review | `grill_notes` | \[Required exact tree replay for every non-version repair because git cherry treats meaningful whitespace changes inside strings as equivalent., Added a path-limited search of master when a source hin… |

#### grill_notes

**Role:** `review`

```yaml
- Required exact tree replay for every non-version repair because git cherry treats meaningful whitespace changes inside strings as equivalent.
- Added a path-limited search of master when a source hint is missing or wrong so ordinary cherry-picks can pass without trusting their messages.
- Specified NUL-delimited path handling because Repo.lines can strip a trailing space and misclassify a file as a version file.
- Added a documented refusal for candidate-only merges with three or more parents because git show --remerge-diff skips them.
- Strengthened regression tests for direct and buried repairs, default PR selection, forged source hints, whitespace and merges so only the intended blocker satisfies the tests.
- Separated the real-ref check from release availability so the published v0.20.0 can verify acceptance of both landed repairs.
```

Values are truncated for display; see each member's agent meta.json for the full values.
