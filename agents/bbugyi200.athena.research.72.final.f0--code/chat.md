# Chat History - ace-run (research.72.final.f0--code)

- **TIMESTAMP:** 2026-12-17 11:58:10 EST
- **MODEL:** muse/muse-spark-1.3-contributor
- **AGENT:** research.72.final.f0--code

# Monitor handoff

This agent delegated the remaining work to a monitor turn.
Monitor ID: dfcctc35w801
Inspect with: sase monitor show dfcctc35w801
Monitor turn: research.72.final.f0--mon
Directory: /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_18

Command:

```sh
sase tool run check
```

Reason:

Finish check for agy completion guard

Next action:

Report check result; fix any NEW failures, then reply to user.


## Prompt

%model:@medium
#gh:gh_sase-org__sase @plan:202612/agy_completion_guard.md

The above plan has been reviewed and approved. Implement it now.


## Response

Implemented the approved `agy_completion_guard` plan.

What I changed:
- [Guard in the retry path](src/sase/llm_provider/_agy_invocation.py): snapshots `final_submission_signature()` at entry, then on a no-progress cycle checks `staged_handoff_blocks_continuation()` first and fresh submission second, before budget/nudge. Stage or fresh declaration returns the current reply with accumulated usage (`None` for text mode) and a `wait_guard_log.jsonl` entry, including at zero budget. Malformed stage still raises, and old/rejected/missing submissions still retry.
- [ERROR settles tools](src/sase/llm_provider/_subprocess_agy_stream_events.py) and [state](src/sase/llm_provider/_subprocess_agy_stream_state.py): `ERROR` alongside `DONE` writes the ToolUse row if missing, forces `failure` even without error detail, preserves id/input/duration, and clears pending so EOF won't add a phantom `interrupted` row. [Parser comment](src/sase/llm_provider/_subprocess_agy_stream.py) updated.
- [Docs](docs/reference/providers/agy.md): print-mode recovery now notes host takeover on stage/declaration, and structured artifacts notes `ACTIVE` opens while `DONE`/`ERROR` settle.

Tests:
- New [test_agy_completion_guard.py](tests/llm_provider/test_agy_completion_guard.py) covers incident reproduction with real parser lines (two unmatched commands + `ACTIVE`/`ERROR` read + success), single-command variant, new/replaced submissions, stage alone, malformed stage, zero budget, empty stdout, legacy text mode, retry-then-accept usage, unchanged/rejected/missing submission, exhaustion, interrupt/nonzero/failed-result paths, and `ERROR` isolation plus unknown-state control.
- Focused suites pass: 23 new tests, plus 55 in `test_agy_stream`, `test_agy_no_progress`, `test_agy_provider_core`, and `test_agy_trajectory`.
- `sase tool run check` hit a Markdown formatting failure I fixed with Prettier, then kept running past the sync ceiling, so I joined run `ab8c78d6a4e3b12675656324339e6141` to staged monitor `dfcctc35w801` for the follow-up to report.
