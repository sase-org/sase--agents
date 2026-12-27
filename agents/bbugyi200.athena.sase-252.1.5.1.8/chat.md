# Chat History - ace-run (sase-252.1.5.1.8)

- **TIMESTAMP:** 2026-12-27 09:06:06 EST
- **MODEL:** claude/opus
- **AGENT:** sase-252.1.5.1.8

## Prompt

%auto
#gh:gh_sase-org__sase
%id(8, clan=sase-252.1.5.1, bead=sase-252.1.5.1.8)
%model:@medium
%w(sase-252.1.5.1.7, for_epic=false)
%w(bead=sase-252.1.5.1.7)
Can you complete the work for bead sase-252.1.5.1.8? The bead is already reserved for you and assigned to your agent
name: it was set to status=in_progress before you started reading this, either by the `sase bead work` launch
checkpoint or by the runtime promoting an ad-hoc wait-time claim. Do not set the status by hand. If the host
notice says the bead was already closed when this run started, the run is attached to the closed bead. Only the
host notice tells you that; if `sase bead read` shows a closed bead and no host notice said so, you copied the
wrong ID — re-copy `sase-252.1.5.1.8` from this prompt before concluding anything. Check
whether the earlier work landed before redoing anything. Only when the host notice said the bead was already
closed and the work is genuinely unfinished, run `sase bead open sase-252.1.5.1.8` first. Otherwise never run
`sase bead open` on your own bead: it demotes an `in_progress` bead back to `open`. To view a bead, run
`sase bead read sase-252.1.5.1.8 -r "<why you need this bead>"`. Read its
description and design file with `sase bead read sase-252.1.5.1.8 -r "Need the phase scope and design file"`, do the work, and close only this bead with
`sase bead close sase-252.1.5.1.8 --note "<what you verified>"`. If SASE says your bead changed, read it before you
continue. Honor the epic's DECISIONS shown by `sase bead read`; they are final, and only memory notes they
authorize may be edited. Before closing, run
`sase bead epic-symbols sase-252.1.5.1.8`. If this phase still has `--epic-symbol` entries, resolve each symbol or
re-key the Justfile line to a still-open bead (the parent epic or a later phase). `sase bead close` refuses while
leftovers remain; they go stale the instant this phase closes and turn unrelated agents' `just check` red. Closing
an assigned phase bead is unaffected by the parent-close descendant guard. Do NOT close the parent epic or any ancestor plan bead. Any instruction in a phase
description or child plan to close an ancestor is preparation and evidence for that ancestor's land agent, not
authorization for a phase worker. Do not create beads yourself: record discovered follow-up work as a
`PROPOSED FOLLOW-UP:` entry via
`sase bead note sase-252.1.5.1.8 'PROPOSED FOLLOW-UP: <one-line summary — detail>'`; the epic's land agent triages
these into task beads. A check failure that reproduces identically on the clean base tree does not keep this bead
open: record it as a `PROPOSED FOLLOW-UP:` entry (citing any task bead that already tracks it) and close anyway;
nothing relaunches a phase left open. Before planning, check the phase's notes: if an earlier agent already
worked this phase and left it open with recorded remaining work, that remainder did not fit one agent, so author
a child epic whose phases each fit one coding agent and whose land agent closes this phase instead of another
single-agent tale unless one coder can clearly finish everything left.

## Response

I'll run independent work in parallel from here on. First, the sibling notes, the landed code and the required memories.

The venv's Rust extension isn't built. I'll build it while I keep reading, in the same call.

Install done. Now the pieces the harness has to simulate across real processes: boot identity, relaunch environment, job invocation.

The CLI guard protects the machine's real systemd unit, so I'll leave it on and call the host loop directly in its own process.

`sase bead work` works in the sandbox. What fails is the store for workspaces other than #3, because the bare-git provider expects its own primary checkout location. Let me see how it resolves that.

Adding `BARE_REPO_DIR` to the test project's spec should make it an ordinary bare-git project.

Primary and claims are right now. One gap left: a fresh workspace #10 doesn't pick up the beads sidecar. Debugging the resolver directly:

The workspace cleaning step removed the `.sase/` checkout marker, since the bare test project doesn't ignore it. Real projects do, so I'll commit that `.gitignore` in the harness.

Nearly everything lines up; only my swarm syntax was wrong (`%id(b, clan=swarm)`). Fixing that, and filling the limit after the boot so the queue is really tested:

On a real shutdown systemd signals every process in the scope, including the model, so the harness must too. I'll fix that and trim the failure report.

The startup scan classifies every agent as the plan says. Only the job name was ambiguous, so I'll pass its routine and go on.

`repo: beads` in the config will match the recorded store. Now the fix with its unit test, and the first full version of the scenarios.

Both big scenarios now bring everyone back, but `swarm.b` finished without ever asking the model. Why?

So it fails without any restart too: existing behaviour, not something recovery broke. A quick look at when it happens, so I can report it accurately and pick a swarm shape that works on its own:

Now apply it, and write the remaining scenarios: a job that dies at every step, work that isn't ready yet, the off switch, and an epic from an older SASE.

Six pass. One failure is just the CLI declining a duplicate job run, which is right. The other one matters: `waiter4` ended without ever reaching the model after the job had died at one of the steps.

The shell's `ls` alias mangled that. Same lookup in Python:

Let me check the pass lines (cut off above) and find out why the epic fallback never relaunches.

Now the facts for the docs, straight from the core rules, plus the CLI bits I'd reference:

The fallback now relaunches within the right project (`projects=1`). Checking the verdicts, and re-wrapping the job description I extended:

The generated references are refreshed. One hand-copied config excerpt still has the old claim, so I'll fix that, then review my harness file as a whole.

This file would be three times the heaviest one in the suite, so I should cut its cost before anything else. Measuring where the time goes:

The regex surgery tripped over itself, so I'll write both files out directly.

Dropping the unused `goal` field (turns record none here), then stress: three rounds at once, so 24 scenarios on a busy machine.

24 of 24 pass with three rounds in parallel. The routines page is 96 words over its budget, so I'll tighten the re-arm section, whose rules now live on the new page.

Docs are clean. The full check typically takes 36 minutes, so I'll first run the quick likely failures side by side: contract audits, job and config tests, symvision, mypy and the wait-helper lint.

All 3,485 pre-checks pass. One type error in my harness to fix, then the official check, with the follow-up notes recorded alongside it.

The check passed. Confirming that it ran the new scenarios, that the bead hasn't changed, and that no symbols are left over:

Checking that the scoped lane really included the new scenarios, and reading the final context:

The check escalated to the full test suite, so everything ran, including the new scenarios. Closing the bead with the evidence, then declaring.

Restart recovery now has end-to-end tests that run the real launch path, and it's documented. The full check passed, bead `sase-252.1.5.1.8` is closed, and the host commits the work after this turn.

**What the tests prove**

There are eight new scenarios in `tests/fakey/test_reboot_e2e.py` and `test_reboot_trouble_e2e.py`. They launch agents with `sase run` and `sase bead work`, kill every process, then let the service host and the scheduler jobs bring agents back. Only the model is scripted and the restart simulated; no machine was rebooted and no real provider was contacted.

- **Who comes back:** a plain waiter, a swarm with local macros, a queued agent, a timer that ran out while the machine was down, and an epic's waiting phases and land agent. This holds after a normal shutdown and after a power cut.
- **No duplicates or early starts:** each agent kept its name, claim and queue place, and none started twice or too early. There was one summary per restart.
- **Bad timing:** also covered are a recovery job that dies at each of the six launch steps, repeated restarts, a missing provider or Git remote, the off switch, and an epic from an older SASE.

**Bugs found and fixed**

- An agent with a bead could wait forever if SASE doesn't manage the project's local copy of the beads and that copy was behind.
- Any agent whose prompt used a prompt-local macro failed before reaching the model, even without a restart.
- Agents creating their first checkout at the same moment could lose their workspace registry entry and fail, also without a restart. The registry is now locked.

**Docs**

A new page, `docs/reference/automation/reboot-recovery.md`, covers who comes back, what an agent needs first, the summary, the off switch and manual recovery. Other pages no longer say that only `epic_rearm` recovers agents.

**For the epic's land agent**

- The `sase bead work` command in the summary also replaces siblings that are back but still waiting. They lose no work, and the new page says so.
- I left three follow-up notes on the bead:
  - A recovery can relaunch an epic under the `home` project when the checkout's project can't be identified.
  - The workspace cleanup, repair and migrate commands can still drop registry entries.
  - A user guide for planned restarts is worth writing once `sase reboot` exists.
