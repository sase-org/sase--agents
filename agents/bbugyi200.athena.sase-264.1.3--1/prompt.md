#fork:sase-264.1.3
%model:gemini-4-neon-xhigh

%macros_enabled:false
# Gate answered

**Decision:** Tag v0.20.0 and publish sase 0.20.0 to PyPI?

| | |
| --- | --- |
| **Outcome** | ANSWERED — Tag v0.20.0 and publish to PyPI |
| **Answered via** | tui |
| **Opened** | 2026-12-28T21:53:00Z |
| **Answered** | 2026-12-28T22:05:53Z |
| **Commands** | 1 of 1 completed |
| **Gate** | custom/custom-d2d03894-2152-4f46-a6b7-979238e7c6ed |

## Results

### publish — `commands/publish`

```json
{
  "base": "314a642d83d7a2948a15c458220be87be8a093cd",
  "core": "0.47.4",
  "notes_sha256": "71d237e501cfc4c1adf24d5d243bc40ee2d67579d861ba8628391a4331825aa8",
  "publisher": "verified",
  "release_draft": true,
  "release_url": "https://github.com/sase-org/sase/releases/tag/untagged-f8e633f7e44c0a906f4b",
  "run_id": 52395511537,
  "run_url": "https://github.com/sase-org/sase/actions/runs/52395511537",
  "sha": "777a4833fd7f67a2004a68154485ae00cbede799",
  "status": "dispatched",
  "steward": "disabled_manually",
  "tag": "v0.20.0",
  "tree": "bf0fec1d50d5fb5877187ecbe645924d2794a155"
}
```

## Your next action

Continue only sase-264.1.3. Use /sase_memory_read for sase_beads.md and sase_artifacts.md, and re-read sase-264.1.3 (`sase bead read sase-264.1.3 -r ...`) and Phase: publish in `sase artifact read plan:202612/release_train_frozen_commit.md ...`. No new beads; record any follow-ups as `PROPOSED FOLLOW-UP:` notes on sase-264.1.3. Never close sase-264.1 or sase-264. Never move a tag, never merge PR 327, and never set RELEASE_STEWARD_MERGE_ENABLED. Finish every turn via /sase_final. 1) Verify the approved publish gate result against live GitHub: `refs/tags/v0.20.0` equals 777a4833fd7f67a2004a68154485ae00cbede799 (tree bf0fec1d50d5fb5877187ecbe645924d2794a155, base 314a642d83d7a2948a15c458220be87be8a093cd, core 0.47.4), draft release v0.20.0 exists, the release.yml mode=release run exists for tag v0.20.0 at that exact SHA, and release-steward.yml remains disabled_manually. Record the gate outcome, publisher answer, feedback, tag SHA, base, draft release URL, and release.yml run URL on sase-264.1.3. 2) Watch the release.yml run to completion using /sase_monitor with -w 0, --start-status 'WATCHING RELEASE', --stop-status 'WATCHED RELEASE', --timeout 4h (poll the GitHub Actions run status via `gh api repos/sase-org/sase/actions/runs/<id>` until status is completed so ANSI escape filtering cannot abort watch early). 3) When the run completes, inspect EVERY job individually (identity, build, stash, exercise, qualify, publish, confirm-install on Ubuntu & macOS, confirm) and follow the plan's Phase: publish table: - Green through confirm (and release un-drafted): collect all 5 proof items with commands and raw output into `sase-0.20.0-pypi-proof.md`, attach it with `sase bead attach sase-264 sase-0.20.0-pypi-proof.md`, run `tools/release_watch --once` to confirm it reads v0.20.0 as released and proposes no action, then stage the second human /sase_gate to turn the steward back on (AND branch with both default-selected: enable release-steward.yml AND add a tag ruleset blocking moving or deleting v* tags while allowing creation; or leave steward off with reason if release_watch did not read v0.20.0 cleanly). - Tests failed, nothing uploaded: approval in this gate already covers retries at tag v0.20.0 (check note 7 on sase-264.1.2 for carried-job caveats before choosing `gh run rerun --failed` vs `mode=release` with `rebuild=true`), then watch with /sase_monitor -w 0. - PyPI refused upload: nothing published; stage a human /sase_gate asking Bryan to fix PyPI trusted publisher (sase-org/sase, release.yml, environment pypi) and run `mode=resume`. - Uploaded, but confirm failed: run `mode=resume`; if the workflow itself is at fault, collect the 5-point proof by hand and gate the un-draft. - release.yml broken before upload or PUBLISH_CONFLICT: 0.20.0 is burned; keep the tag, tell Bryan, and follow the plan's 0.20.1 recovery. 4) Only after proof is attached to sase-264 and the steward-restart gate has settled, run `sase bead epic-symbols sase-264.1.3` and close only sase-264.1.3 with a verification note.
%macros_enabled:true