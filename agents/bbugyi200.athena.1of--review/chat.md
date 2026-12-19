# Chat History - ace-run (1of--review)

- **TIMESTAMP:** 2026-12-18 14:05:59 EST
- **MODEL:** agy/gemini-4-neon-xhigh
- **AGENT:** 1of--review

**Plan:** /home/bryan/.sase/plans/202612/live_monitor_followup_wait_checks.md


## Proposed Plan Preview

*Plan submitted for review.*

**Plan file:** `/home/bryan/.sase/plans/202612/live_monitor_followup_wait_checks.md`

> # Respect Live Monitor Follow-Up Launch Receipts in Wait, Stranded-Work, and Escalation Checks
> ## Problem & Root Cause
> For a new ordinary continuation spawn with delivery records enabled,
> `src/sase/monitor/followup.py` calls `mark_receiver_spawned()` in
> `src/sase/monitor/delivery_receipts.py` before marking the delivery workspace. This
> best-effort atomic write under `<monitor_dir>/continuation/delivery/receivers/*.json`
> records the delivery key, reserved `identity`, `pid`, `process_identity`
> (`<boot_id>:<start_ticks>` when available), and optional `receiver_artifacts_dir`.
> Ordinary supervisor and proc settlement wait up to 60 seconds for `run_started_at` via
> `wait_for_followup_started` in `src/sase/turns/followup_starter.py`. They can then

*See full plan file for details.*

## Prompt

%model:codex/gpt-6.3-astra
#fork:1of
Review the validated tale plan in `sase_plan_live_monitor_followup_wait_checks.md` against the codebase and improve it iff you find improvements you have high confidence in.

Context:
- The plan fixes false `wait_checks:terminal-blocker` (`ExpireWaiters`) alerts, premature fork releases, false `stranded-bead` verdicts, and premature escalation reconciliation when a monitor has spawned its follow-up (recording a spawn-time launch receipt in `src/sase/monitor/delivery_receipts.py`) and written `done.json` before the follow-up finishes booting (slow bootstrap >60s or pre-boot code-swap deferral) and publishes `name`/`agent_session` to `agent_meta.json`.
- Evidence came from two incidents on `apollo` (`bob-cli-10s.4--mon` `20261218125839` -> `20261218131649` and `bob-cli-10s.1--mon-6` `20261218101406` -> `20261218103107`).
- The plan currently passes `sase plan validate sase_plan_live_monitor_followup_wait_checks.md` with 0 warnings.

Instructions:
1. Inspect `sase_plan_live_monitor_followup_wait_checks.md` and verify every referenced file, symbol, edge case, import boundary, and test plan item against the actual codebase.
2. Edit `sase_plan_live_monitor_followup_wait_checks.md` ONLY if you find improvements you have high confidence in (do not make cosmetic churn; remember never to mention any numbered workspace directory in the plan file).
3. If you edit the plan, revalidate with `sase plan validate sase_plan_live_monitor_followup_wait_checks.md` until it exits 0.
4. Propose the plan using `/sase_plan`: run `sase plan propose sase_plan_live_monitor_followup_wait_checks.md` and confirm it reports Staged.
5. Finish your turn through `/sase_final`.

## Response

I’ll use the SASE plan and memory skills to check the draft against the code and tests, then validate and propose it. I’ll use the SASE final skill to close the turn.

The draft passes schema validation. I’ll use the SASE repository skill to check how the linked Rust code handles `handoff_inflight`, alongside the Python paths that supply it.

I found two gaps that affect the fix. A completed monitor can still release a clan wait while its follow-up boots, and the existing liveness helper can accept a bare PID when identity evidence is missing. I’ll check both against the current behavior and tighten the plan’s tests.

I reproduced early fork releases and a false `ExpireWaiters` alert on a wait pinned to a failed session root. That alert uses a separate code path from name-based waits. I also confirmed the Rust reducer already recognizes an active handoff, so the plan can stay Python-only.

All 172 baseline tests passed. A separate check showed that the draft’s stale-snapshot fallback could keep a dead receiver marked as active because the collector matches sessions more strictly than the proposed check. I’ll revise that step to read the receiver’s actual lifecycle when the snapshot misses it.

I also verified that the ordinary settlement writers leave the follow-up name out of `done.json`. A scan that reads the monitor’s metadata before launch and its done marker afterward can miss the name entirely. The draft now pairs the name with the outcome and keeps older records readable.

The revised medium tale passed validation with zero warnings. I checked the file and symbol references and confirmed that only the plan changed. I’ll submit it for approval now.

Reviewed and improved `sase_plan_live_monitor_followup_wait_checks.md`.

The revised plan addresses additional verified gaps in PID validation, stale snapshots, root-pinned waits, and premature fork releases. It remains a **medium, Python-only tale**.

- 172 existing regression tests passed.
- Plan validation passed with zero warnings.
- `sase plan propose` confirmed **Staged**.
- `/sase_final` completed with no declaration required.

The plan is awaiting approval. No implementation code was changed.
