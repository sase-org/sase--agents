# Session: sase-24w

[Agent Hoods](../README.md) / [bbugyi200](../users/bbugyi200/README.md) / [athena](../users/bbugyi200/machines/athena/README.md) / [sase-24w](../users/bbugyi200/machines/athena/hoods/sase-24w/README.md) / sase-24w

Owner: `bbugyi200.athena` · Hood: `sase-24w` · Members: 5 · Bead: [sase-24w](https://github.com/sase-org/sase--beads/blob/main/pages/sase-24w/README.md)

## Lineage

```mermaid
flowchart TD
  n0["sase-24w--mon [active]"]
  n1["sase-24w--gate [completed]"]
  n0 --> n1
  n2["sase-24w--code [completed]"]
  n0 --> n2
  n3["sase-24w--review [completed]"]
  n0 --> n3
  n4["sase-24w--plan [completed]"]
  n0 --> n4
```

The diagram is an optional enhancement; the ordered table below contains the same lineage in accessible text.

| Role | Agent | State | Model / provider | Timing | Commits | Prompt | Chat |
|---|---|---|---|---|---:|---|---|
| <a id="member-mon"></a>mon | sase-24w--mon | active | opus / claude | 2026-12-26T13:16:04.257812+00:00 | 0 | — | — |
| <a id="member-gate"></a>gate | sase-24w--gate | completed | gpt-6.3-astra / codex | 2026-12-26T11:04:18.079196+00:00 → 2026-12-26T11:05:20.398050+00:00 | 0 | — | [Chat](../agents/bbugyi200.athena.sase-24w--gate/chat.md) |
| <a id="member-code"></a>code | sase-24w--code | completed | opus / claude | 2026-12-26T11:06:35.874459+00:00 → 2026-12-26T13:18:02.308514+00:00 | [1](../agents/bbugyi200.athena.sase-24w--code/README.md#commits) | [Prompt](../agents/bbugyi200.athena.sase-24w--code/prompt.md) | [Chat](../agents/bbugyi200.athena.sase-24w--code/chat.md) |
| <a id="member-review"></a>review | sase-24w--review | completed | gpt-6.3-astra / codex | 2026-12-26T10:41:05.633808+00:00 → 2026-12-26T10:53:16.584285+00:00 | 0 | — | [Chat](../agents/bbugyi200.athena.sase-24w--review/chat.md) |
| <a id="member-plan"></a>plan | sase-24w--plan | completed | opus / claude | 2026-12-26T10:27:02.088655+00:00 → 2026-12-26T10:53:16.584285+00:00 | 0 | [Prompt](../agents/bbugyi200.athena.sase-24w--plan/prompt.md) | [Chat](../agents/bbugyi200.athena.sase-24w--plan/chat.md) |

## Commits

| Role | Repo | Commit | Subject | Committed |
|---|---|---|---|---|
| code | sase | [`973d10b`](https://github.com/sase-org/sase/commit/973d10bcce15ab195204b9aa3e5bc09dff8c7461) | fix(scheduler): let epic recoveries launch and stop link backfill timeouts | 2026-12-26 08:17:08 EST |

## Variables

| Role | Variable | Value |
|---|---|---|
| review | `grill_notes` | \[Limited the recovery diagnosis to observed failures and traced the local CLI path because only cross-project routing supplies a project key., Required a clean machine store, validation under both ke… |

#### grill_notes

**Role:** `review`

```yaml
- Limited the recovery diagnosis to observed failures and traced the local CLI path because only cross-project routing supplies a project key.
- Required a clean machine store, validation under both keys and a locked commit before pushing because the commit helper includes other bead changes.
- Added a local checkout identity check because routing alone cannot detect a mismatched claim on a local hit.
- Required zombie recovery to reject phase waves before cleanup because the guard and launch plan can read different stores.
- Separated the zombie and re-arm CLI tests and checked child environments because re-arm can launch waiters and only the proc should carry the guard.
- Removed the 14-day lifetime and January 7 prediction because finished procs are pruned by count and a claim can run again.
- Specified sender-aware inbox checks, dismissed rows and cursor recovery because a crash after posting could otherwise repeat a notice.
- Specified the land-agent jump fields and notification docs because JumpToAgent requires a nonempty cl_name even for name matching.
- Kept the daily backstop and made budget deferral explicit so stale fingerprints cannot bypass the check or change the estimate.
- Moved marker persistence to the aggregate callback because the cursor can revisit a killed project without reserving time for it.
- Preserved the priority estimate exemption and limited skipped drains to one turn because large estimates or repeated failures can starve queued work and other projects.
- Required explicit commit and keep decisions before the staged rollout wait because an inheriting monitor can carry uncommitted work.
- Added the installed-version check and apollo SSH PATH because a non-login remote shell could not find sase.
- Bound restart_w6 to one guarded land-only launch after a fresh proc and owner check because Bryan or the scheduler could already have restarted it.
- Kept the Bob return and vault restriction explicit so the rollout records verified work through the bead.
```

Values are truncated for display; see each member's agent meta.json for the full values.
