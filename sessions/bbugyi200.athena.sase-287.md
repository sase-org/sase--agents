# Session: sase-287

[Agent Hoods](../README.md) / [bbugyi200](../users/bbugyi200/README.md) / [athena](../users/bbugyi200/machines/athena/README.md) / [sase-287](../users/bbugyi200/machines/athena/hoods/sase-287/README.md) / sase-287

Owner: `bbugyi200.athena` · Hood: `sase-287` · Members: 4 · Bead: [sase-287](https://github.com/sase-org/sase--beads/blob/main/pages/sase-287/README.md)

## Lineage

```mermaid
flowchart TD
  n0["sase-287--review [completed]"]
  n1["sase-287--gate [completed]"]
  n0 --> n1
  n2["sase-287--code [completed]"]
  n0 --> n2
  n3["sase-287--plan [completed]"]
  n0 --> n3
```

The diagram is an optional enhancement; the ordered table below contains the same lineage in accessible text.

| Role | Agent | State | Model / provider | Timing | Commits | Prompt | Chat |
|---|---|---|---|---|---:|---|---|
| <a id="member-review"></a>review | sase-287--review | completed | gpt-6.3-astra / codex | 2026-12-30T05:18:08.138173+00:00 → 2026-12-30T05:24:55.315418+00:00 | 0 | — | [Chat](../agents/bbugyi200.athena.sase-287--review/chat.md) |
| <a id="member-gate"></a>gate | sase-287--gate | completed | gpt-6.3-astra / codex | 2026-12-30T05:30:06.168731+00:00 → 2026-12-30T05:36:57.984513+00:00 | 0 | — | [Chat](../agents/bbugyi200.athena.sase-287--gate/chat.md) |
| <a id="member-code"></a>code | sase-287--code | completed | opus / claude | 2026-12-30T10:27:19.141270+00:00 → 2026-12-30T12:35:34.483166+00:00 | [1](../agents/bbugyi200.athena.sase-287--code/README.md#commits) | [Prompt](../agents/bbugyi200.athena.sase-287--code/prompt.md) | [Chat](../agents/bbugyi200.athena.sase-287--code/chat.md) |
| <a id="member-plan"></a>plan | sase-287--plan | completed | opus / claude | 2026-12-30T05:10:06.716623+00:00 → 2026-12-30T05:24:55.315418+00:00 | 0 | [Prompt](../agents/bbugyi200.athena.sase-287--plan/prompt.md) | [Chat](../agents/bbugyi200.athena.sase-287--plan/chat.md) |

## Commits

| Role | Repo | Commit | Subject | Committed |
|---|---|---|---|---|
| code | sase | [`9e4cc61`](https://github.com/sase-org/sase/commit/9e4cc6194dbf8595f97bdd19f4aefc6ff3fa750a) | feat(notifications): record the run's model and effort on agent notices | 2026-12-30 07:33:58 EST |

## Variables

| Role | Variable | Value |
|---|---|---|
| review | `grill_notes` | \[Corrected /agents to /list in the approval question and tests because the bot registers /list and /show., Specified the final recorded model on retries and guarded against stale providers because fi… |

#### grill_notes

**Role:** `review`

```yaml
- Corrected /agents to /list in the approval question and tests because the bot registers /list and /show.
- Specified the final recorded model on retries and guarded against stale providers because finalization can replace the original model.
- Added the intermediate plan gate builder and the staged creator’s saved fallback fields so effort and model come from the proposing turn.
- Covered resurfaced failures and used the final completion status because a deferred epic launch can fail after the first notification is built.
- Passed alias overrides and shared the eight-second wait across names and models so launching several agents cannot multiply the timeout.
- Skipped provisional selections and used Agent for unconfirmed pools because pacing can change the model and the resolver can point to the next slot.
- Specified exact effort suffixes and provider stripping on resolver errors so high and xhigh stay distinct and raw provider names stay out of titles.
- Updated the test instructions for old resolver mocks, Markdown titles and HTML views so the tests exercise the new code paths.
- Named the guarded check command and allowed a SASE evidence reference because the host creates commits after the coding turn ends.
```

Values are truncated for display; see each member's agent meta.json for the full values.
