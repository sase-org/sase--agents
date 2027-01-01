# Session: sase-2at

[Agent Hoods](../README.md) / [bbugyi200](../users/bbugyi200/README.md) / [athena](../users/bbugyi200/machines/athena/README.md) / [sase-2at](../users/bbugyi200/machines/athena/hoods/sase-2at/README.md) / sase-2at

Owner: `bbugyi200.athena` · Hood: `sase-2at` · Members: 4 · Bead: [sase-2at](https://github.com/sase-org/sase--beads/blob/main/pages/sase-2at/README.md)

## Lineage

```mermaid
flowchart TD
  n0["sase-2at--code [completed]"]
  n1["sase-2at--plan [completed]"]
  n0 --> n1
  n2["sase-2at--review [completed]"]
  n0 --> n2
  n3["sase-2at--gate [completed]"]
  n0 --> n3
```

The diagram is an optional enhancement; the ordered table below contains the same lineage in accessible text.

| Role | Agent | State | Model / provider | Timing | Commits | Prompt | Chat |
|---|---|---|---|---|---:|---|---|
| <a id="member-code"></a>code | sase-2at--code | completed | opus / claude | 2027-01-01T14:16:43.215714+00:00 → 2027-01-01T21:08:05.070466+00:00 | [1](../agents/bbugyi200.athena.sase-2at--code/README.md#commits) | [Prompt](../agents/bbugyi200.athena.sase-2at--code/prompt.md) | [Chat](../agents/bbugyi200.athena.sase-2at--code/chat.md) |
| <a id="member-plan"></a>plan | sase-2at--plan | completed | opus / claude | 2027-01-01T13:56:51.579741+00:00 → 2027-01-01T14:13:55.902829+00:00 | 0 | [Prompt](../agents/bbugyi200.athena.sase-2at--plan/prompt.md) | [Chat](../agents/bbugyi200.athena.sase-2at--plan/chat.md) |
| <a id="member-review"></a>review | sase-2at--review | completed | gpt-6.3-astra / codex | 2027-01-01T14:05:17.867780+00:00 → 2027-01-01T14:13:55.902829+00:00 | 0 | — | [Chat](../agents/bbugyi200.athena.sase-2at--review/chat.md) |
| <a id="member-gate"></a>gate | sase-2at--gate | completed | gpt-6.3-astra / codex | 2027-01-01T14:15:35.500602+00:00 → 2027-01-01T14:16:33.677509+00:00 | 0 | — | [Chat](../agents/bbugyi200.athena.sase-2at--gate/chat.md) |

## Commits

| Role | Repo | Commit | Subject | Committed |
|---|---|---|---|---|
| code | sase | [`2d92de7`](https://github.com/sase-org/sase/commit/2d92de7087f51a1766102bb17284ac0fcb53b159) | feat(tui): show a role's capacity limit on running agents and explain it | 2027-01-01 16:05:43 EST |

## Variables

| Role | Variable | Value |
|---|---|---|
| review | `grill_notes` | \[Clarified that the saved share stays fixed while c24\* follows the current machine limit, so Queue and both rows still agree after a limit change., Added the missing role flag to the compact waiting… |

#### grill_notes

**Role:** `review`

```yaml
- Clarified that the saved share stays fixed while c24* follows the current machine limit, so Queue and both rows still agree after a limit change.
- Added the missing role flag to the compact waiting record and defined marker precedence so typed edits and removed defaults survive every loader and fleet projection.
- Separated detached and in-process successors, role grants and gate claims because they share stamp or claim code but receive their metadata at different times.
- Required claim-time updates to both memory and disk so recording the start cannot restore an outdated launch limit over a queued edit.
- Kept priority-only saves from clearing the role limit or copying it into the prompt because the wait dialog currently rewrites both capacity patches.
- Made session badges, requested weights and Queue follow the current turn even on a shared claim, preventing a previous planner's weight or limit from leaking through.
- Kept ▰4 c24* for matching standalone charges and specified the mismatch case so the row distinguishes units requested from units held.
- Reused Rust's role cap for fallback explanations and tightened source matching so queued and running rows show the correct limit and name the role once.
- Extended refresh and visual checks to folded whole-unit handoffs, identical values with different sources and the expanded screenshot so stale or clipped displays are caught.
```

Values are truncated for display; see each member's agent meta.json for the full values.
