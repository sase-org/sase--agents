# Session: sase-250

[Agent Hoods](../README.md) / [bbugyi200](../users/bbugyi200/README.md) / [athena](../users/bbugyi200/machines/athena/README.md) / [sase-250](../users/bbugyi200/machines/athena/hoods/sase-250/README.md) / sase-250

Owner: `bbugyi200.athena` · Hood: `sase-250` · Members: 4 · Bead: [sase-250](https://github.com/sase-org/sase--beads/blob/main/pages/sase-250/README.md)

## Lineage

```mermaid
flowchart TD
  n0["sase-250--plan [completed]"]
  n1["sase-250--code [completed]"]
  n0 --> n1
  n2["sase-250--review [completed]"]
  n0 --> n2
  n3["sase-250--gate [completed]"]
  n0 --> n3
```

The diagram is an optional enhancement; the ordered table below contains the same lineage in accessible text.

| Role | Agent | State | Model / provider | Timing | Commits | Prompt | Chat |
|---|---|---|---|---|---:|---|---|
| <a id="member-plan"></a>plan | sase-250--plan | completed | opus / claude | 2026-12-26T11:24:46.425531+00:00 → 2026-12-26T11:45:54.161223+00:00 | 0 | [Prompt](../agents/bbugyi200.athena.sase-250--plan/prompt.md) | [Chat](../agents/bbugyi200.athena.sase-250--plan/chat.md) |
| <a id="member-code"></a>code | sase-250--code | completed | opus / claude | 2026-12-26T12:01:11.121722+00:00 → 2026-12-26T13:57:45.415255+00:00 | [1](../agents/bbugyi200.athena.sase-250--code/README.md#commits) | [Prompt](../agents/bbugyi200.athena.sase-250--code/prompt.md) | [Chat](../agents/bbugyi200.athena.sase-250--code/chat.md) |
| <a id="member-review"></a>review | sase-250--review | completed | gpt-6.3-astra / codex | 2026-12-26T11:37:06.837500+00:00 → 2026-12-26T11:45:54.161223+00:00 | 0 | — | [Chat](../agents/bbugyi200.athena.sase-250--review/chat.md) |
| <a id="member-gate"></a>gate | sase-250--gate | completed | gpt-6.3-astra / codex | 2026-12-26T11:59:12.113517+00:00 → 2026-12-26T12:00:39.150788+00:00 | 0 | — | [Chat](../agents/bbugyi200.athena.sase-250--gate/chat.md) |

## Commits

| Role | Repo | Commit | Subject | Committed |
|---|---|---|---|---|
| code | sase | [`f770381`](https://github.com/sase-org/sase/commit/f770381dacd2308e39d2e003f8b837e52e6e17fe) | fix(tui): show DONE for sessions that end on a custom gate | 2026-12-26 08:56:54 EST |

## Variables

| Role | Variable | Value |
|---|---|---|
| review | `grill_notes` | \[Clarified that gate labels take precedence over state and added tests for real typed gates, missing kinds and recoverable failures to protect the existing rules., Covered WAITING and QUEUED because… |

#### grill_notes

**Role:** `review`

```yaml
- Clarified that gate labels take precedence over state and added tests for real typed gates, missing kinds and recoverable failures to protect the existing rules.
- Covered WAITING and QUEUED because both bypass session mirroring and runner-slot refresh also rewrites an authored QUEUED label.
- Separated live workflow roots from roots backed by done.json because only the former regain RUNNING after mirroring DONE.
- Restricted the compact flag to gate metadata because project_turn also processes done markers and monitors, which cannot supply this evidence.
- Matched the launcher's nonempty prompt check because whitespace-only prompts still request a follow-up.
- Added a real compact scan across the settlement window and separate old-core and failure cases to catch premature DONE labels.
- Qualified the remote behavior and test with owner-supplied gate facts because legacy summaries can bypass the gate projection.
- Named the screenshot tests that exercise the gate helpers so verification runs the tests that use the shared fixture.
- Moved the coder's return and close before the final declaration because host-created commit SHAs are unavailable during the coding turn.
```

Values are truncated for display; see each member's agent meta.json for the full values.
