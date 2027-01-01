- **AGENTS:**
  - [bbugyi200.athena.sase-29w](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-29w.md)

%queue(weight=4) #fork:sase-29w--1 %model:opus@high

%macros_enabled:false

# Monitored command finished

**Command:**

```text
sase tool run check
```

**Directory:**

```text
/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_15
```

|              |                                                                                                                                                                                                               |
| ------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Outcome**  | COMPLETED — exit 0                                                                                                                                                                                            |
| **Started**  | 2027-01-01T01:32:44.121188+00:00                                                                                                                                                                              |
| **Finished** | 2027-01-01T02:06:34.516543Z                                                                                                                                                                                   |
| **Elapsed**  | 33m 12s of a 4h 0m 0s budget                                                                                                                                                                                  |
| **Output**   | 14 KiB · evidence refs: `file:monitor-diagnostic-manifest:g401kbt869m8`, `file:monitor-retained-log:g401kbt869m8` · raw output omitted: `facts_only` · full log: `sase monitor show g401kbt869m8 --all-lines` |
| **Tool run** | sase tool show a5d26269ebb80cf9743d7a8613456368                                                                                                                                                               |

**Why this was monitored:** Final repo check for sase-29w on the rebased tree before
committing and closing the bead

## Failure triage

verdict: pass

KNOWN 0; FLAKY 0

sase tool show a5d26269ebb80cf9743d7a8613456368 -j

## Continuation checkpoint

- **Ref:** `local:continuation/checkpoints/monitor_start-b875a64cca51d6e6.json`

**Checkpoint (JSON):**

```text
{
  "kind": "monitor_start",
  "payload": {
    "command": "sase tool run check",
    "cwd": "/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_15",
    "member_agent_name": "sase-29w--mon-0",
    "monitor_id": "g401kbt869m8",
    "next_output": "auto",
    "parent_node_ids": [
      "agent-delta:20261231201101:c9b87da19e18a4b1"
    ],
    "project_name": "gh_sase-org__sase",
    "request_fingerprint": "sha256:7ef0aa23a357ecf5a180184df1f4ee70b36ff9fb2b8028fe6f19acc59540637b",
    "starter_agent": "sase-29w--1",
    "starter_artifacts_dir": "/home/bryan/.sase/projects/gh_sase-org__sase/artifacts/ace-run/202612/31/20261231201101"
  },
  "recorded_at_epoch": 1798767202.2067554,
  "schema_version": 1
}
```

## Your next action

Finish bead sase-29w. All code, tests, docs and goldens for
plan:202612/monitor_ended_sessions_done.md are done and uncommitted in this workspace,
already rebased onto b25e0b4049. The only open item is the result of this check.

Done since the last check: the agent-statuses.md word-budget error is fixed (the monitor
detail moved to "Sessions that end on a monitor" in
docs/reference/automation/monitor-operations.md), and my row_is_queued edit was ported
to src/sase/ace/tui/models/_queue_budget.py, where upstream had moved that function. On
the rebased tree the lints, docs build, validation, related tests and the 20 affected
screenshots pass.

Expected failure, not ours:
tests/ace/tui/test_app_import_budget.py::test_tui_app_import_stays_under_startup_budget.
Plain b25e0b4049 measures 11,367,816 bytes against the 11,366,949 cap; this change
lowers that to 11,367,378. It is tracked in sase-29j. Do not raise the cap. sase-275 and
sase-28p are known leak-guard failures. Treat any other UNKNOWN or NEW failure as ours
until shown otherwise: fix it and run the check again. Do not run lint or setup recipes
at the same time as tests in this checkout; 22 bead tests hit setup errors in such a run
and passed when rerun without it.

If only failures that are not ours remain, record the return and close the bead: sase
bead return sase-29w -o done -s 'Agents that end on a successful monitor read DONE, and
cleanup dismisses settled monitors instead of killing them' -v 'Mark a finished agent
whose last turn was a monitor and press x: the dialog says Dismiss, with no Kill line'
-e plan:202612/monitor_ended_sessions_done.md sase bead close sase-29w --note '<what was
verified, with the check run id and any failures that are not ours>'

Then submit /sase_final with a commit decision for the main repo, using this message:

fix(tui): show and clean up monitor-ended sessions as done

A session whose last turn was a monitor copied that monitor's free-text stop label, such
as TESTED. Cleanup looked the label up as a status, found no match, and offered to kill
an agent that had already finished.

The session row now reads DONE when the monitor passed with no follow-up, or when the
host completed the session. The monitor row keeps its label. Cleanup judges a settled
monitor by its state, so x, Kill & Dismiss All, kill-and-edit, the cleanup panel, its
filters and the footer count all agree. Sessions that ended on a failed, timed-out, lost
or stopped monitor are dismissed too.

The new rules load on demand to stay out of the startup import budget.

UNRELATED_SCREENSHOT_UPDATES=agents_archive_help_120x40.png was already stale:
d2d9e9580d added a help row without recapturing it

In the reply, mention that the gate version of this bug was filed as sase-2ad, and that
the startup budget failure is sase-29j if it appeared. Never edit Bob vault files.
%macros_enabled:true
