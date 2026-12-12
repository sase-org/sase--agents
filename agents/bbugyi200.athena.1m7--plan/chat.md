# Chat History - ace-run (1m7--plan)

- **TIMESTAMP:** 2026-12-12 11:54:24 EST
- **MODEL:** claude/opus
- **AGENT:** 1m7--plan

**Plan:** /home/bryan/.sase/plans/202612/pytest_real_home_guard.md


## Proposed Plan Preview

*Plan submitted for review.*

**Plan file:** `/home/bryan/.sase/plans/202612/pytest_real_home_guard.md`

> # Plan: Stop tests from writing to the real ~/.sase, and clean up today's leak
> ## What went wrong
> The digest lists 13 errors from 3 causes. Twelve of them trace back to one leaked test
> project.
> At 09:41 on 2026-12-12 an agent checked an edge case with a throwaway test file in
> `/tmp`:
> ```bash
> pytest --rootdir . /tmp/test_probe_gate_failure.py
> ```
> pytest only loads `conftest.py` files that sit above the test file, so

*See full plan file for details.*

## Prompt

#gh:gh_sase-org__sase Is this something we can/should fix? If so, use your /sase_plan skill to plan the appropriate changes. See the ~/.sase/axe/error_digests/digest_20261212_112812_56dac490.txt file for context. %m:@xlarge

## Response

The main cause looks like a test fixture: `esc-republish` is a project name from `tests/test_escalation_republish.py`, and it has ended up in the real `~/.sase`. I'll trace how it got there.

The "disk full" failure isn't in the committed test, so an agent probably ran something ad hoc at 09:41. I'll look for that run and check how tests isolate the home directory.

A session in another workspace (`sase_10`) mentions the fixture project. I'll look at what it did around 09:41.

The 09:41 result was a 50-second pytest run printing "0 OSError disk full". Next I'll look at the exact command.

Only one module resolves it at import time. I'll try the guard without touching the tree, using a throwaway pytest plugin that wraps `sase_home()`, and check how the plugin repos isolate.

The pytest run printed nothing that matched, so I'll look at the raw output.

That subset is clean. My earlier command named a directory that doesn't exist. I'll rerun with real directories to size the fallout.

zsh doesn't word-split variables, so the directories were passed as a single argument. I'll use bash.

14,309 tests pass under the guard. I'll check which hits came from real code and whether the three failures also happen without the probe.

`sase-github` has 94 in-test hits, so today its suite touches the real `~/.sase` whenever a developer runs it. I'll confirm that a home fixture alone fixes it, and get the telegram suite importable.

I have what I need. First I'll add this incident to the existing bug bead, since it's a second, independent way into the same hole, so the evidence survives whatever happens to the plan.

Checking that was worth it. The doorbell module must stay stdlib-only, an AST test enforces that, and it bans function-local imports, so my proposed check there would fail. I'll correct the plan.

The plan validates and no repo has stray changes, so I'm submitting it.

Yes, we can and should fix this. I've submitted a plan for your approval, and nothing has been fixed or cleaned up yet.

**Cause:** 12 of the 13 errors come from one leaked test project. At 09:41 today an agent ran a throwaway test file from `/tmp`. pytest never loaded `tests/conftest.py` for it, so the suite's home isolation was off. The test wrote a fake project, `esc-republish`, into your real `~/.sase`.

| Digest cause | Errors | What happened |
|---|---:|---|
| `agent_state_refresh` with `errors=1` | 11 | The fake project has no checkout, so every run reports an error. |
| `agent_state_refresh: project_failed` | 1 | `roost` has no `roost--agents` repo on GitHub. It has been failing quietly (203 times in a row), and the leak made it visible. |
| `epic_liveness` timeout | 1 | One slow run during a live `sase` code swap. Recent runs take 3–9 seconds, so I'd leave it alone. |

This is the same gap as bug `sase-1xb`: a test run without that isolation deleted your shell completions earlier today. I added this incident to that bead.

**The plan:**
- **Guard:** `sase_home()` refuses to return your real `~/.sase` while a test is running. In a trial across about 14,300 `sase` tests, no test hit it.
- **Plugin tests:** `sase-github` and `sase-telegram` tests use your real `~/.sase` today. Each needs one small fixture, which must land no later than the guard or their CI will fail.
- **Cleanup:** the leaked files move to a rescue folder rather than being deleted, and the leftover index rows and ledger entry are removed.

The error digests will keep coming until the cleanup runs.

**Not covered:** `roost` is also missing its beads and plans repos, which will keep agent run pruning paused even after the cleanup. Bead `tailnet-29` owns that, so I left it out. To clear it sooner, run `sase repo init` in the `roost` checkout, or disable the project if you don't need it.
