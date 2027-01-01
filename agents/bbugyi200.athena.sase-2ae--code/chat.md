# Chat History - ace-run (sase-2ae--code)

- **TIMESTAMP:** 2026-12-31 23:51:44 EST
- **MODEL:** claude/sonnet
- **AGENT:** sase-2ae--code

## Prompt

%queue(capacity=24)
%model:@small
#gh:gh_sase-org__sase
@plan:202612/queue_share_ceiling.md

The above plan has been reviewed and approved. Implement it now.

%macros_enabled:false
Reviewer decisions for this plan (final · reviewer via ACE):
- macros_memory = yes 🧠. Memory edits are authorized for macros.md only. Context: "Correct the rounding rule in the macros memory note?".
No other memory note may be edited.
Implement only the branches selected above.
%macros_enabled:true


## Response

I'm implementing the share-ceiling plan: I've read it, and next come the rules for the opened `sase-core` repo, then the Rust rounding change.

Now the resolver and its pinned tests.

The targeted tests pass so far. Next is the full `sase-core` gate, which runs the `runner_capacity` and binding tests too.

The `sase-core` check is still queued for a machine-wide slot; my tool timeout cut off the wait. I'll confirm the run survived, then make the Python-side edits while it waits.

It's still alive. Now the `sase` side.

The code has moved since the plan was written: scaled budgets now render as `c7.5*`, not `c1.5x=7.5`. I'll check the current rendering before editing.

`b25e0b4049` landed after the plan was approved, so rows now show `c13*` rather than `c5/8=13`. I'll keep the plan's behaviour and write the tests against today's format.

Source, docs and the memory note are updated. Next I'll republish memory as the plan directs, then move on to the tests.

Now the tests. I'll search for every one that pins a share value, since newer commits may have added some the plan doesn't list.

Next I'll run the affected test files. This also rebuilds `sase_core_rs` from the changed core.

All three follow from whole units: `0.1x` of 32 no longer needs a lift, and `1/999` and `1/1000` now both come to `1*`. I'll update those two tests.

The affected tests pass. Now `just fix`, the leftover search in both repos, and the Agents visual snapshot check.

What's left are references to the input multiplier's two decimal places, which still apply. Now the visual snapshots.

Goldens are unchanged. Next I'll wait for the queued `sase-core` check.

The `sase-core` gate passed. Now the `sase` check.

The check stopped at Symvision on nine symbols in files I didn't touch. I'll read the required notes before deciding what to do about it.

With the current `sase-bob` checked out, Symvision passes, so that failure was an artifact of this workspace. Re-running the full check.

Three tests failed. At least the share-rounding cache test is mine, so I'll look at all three.

Two of these are mine, both expected under whole units. The third is the import-size budget, which I'll check against the base.

The import-size budget is over by 429 bytes. I'll measure how much of that comes from my changes and how much was already on `master`.

The import-budget failure isn't mine: my diff adds 0 bytes against `HEAD`, and it's already tracked as `sase-29j`. Now fixing the two that are mine.

Both fixed tests pass. The only remaining full-check failure is the import budget that `master` already had at this commit. One last lint of the two files edited after that run:

Both repos are done. Recording the return and closing the bead, as the plan directs.

Shares of the machine limit now round up to a whole unit, in both admission and what the Agents tab shows. I recorded the return and closed `sase-2ae`; the host commits both repos after this turn.

**Your example:** `5/8` of 20 is 12.5, not 17.5, so it now gives 13. A 17.5 budget (for example `7/8` of 20) now gives 18.

**What changed**
- **Rounding (`sase-core`):** it now takes the ceiling of the exact ratio, so float drift can't turn `0.28x` of 25 into 8.
- **Header (`sase`):** it no longer applies its own floor.
- **Nodes:** they now show `c20*` for `0.6x` of 32, where they showed 19.2.
- **Docs and memory:** I updated the reference docs and the rounding sentence in `macros.md`, as you authorized.

**Differences from the plan**
- A commit that landed after the plan was approved changed how shares are displayed, so rows read `c13*` rather than `c5/8=13`.
- Two different shares can now show the same number, such as `1/999` and `1/1000` of 32, which both show `1*`.

**Checks**
- The `sase-core` check passed, and the Agents tab snapshots are unchanged.
- The full `sase` check had 75,748 passes and 3 failures.
  - Two tests still expected the old rounding. I fixed them and reran their files (59 passed), but didn't repeat the full check.
  - The third is the TUI import size limit, which my change adds 0 bytes to. It's already tracked in `sase-29j`, where I added a report.
- The first `sase` check stopped at the unused-code linter (Symvision) because `sase-bob` wasn't checked out here. That step passed once I opened it.

**To try it:** restart the TUI and service host, then queue a new agent with `%q(5/8)`. At a limit of 20 its row should read `c13*`. An agent that was already waiting may still use the old rule.

`sase memory init` skipped the home memory refresh because this is an agent run. Run it once yourself after the commits land.
