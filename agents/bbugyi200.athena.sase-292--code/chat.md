# Chat History - ace-run (sase-292--code)

- **TIMESTAMP:** 2026-12-30 15:16:57 EST
- **MODEL:** claude/opus
- **AGENT:** sase-292--code

## Prompt

%model:@medium
#gh:gh_sase-org__sase
@plan:202612/capacity_multiplier_units.md

The above plan has been reviewed and approved. Implement it now.


## Response

Plan and code are read. I'm starting the implementation with the scan-cache fix and the units helper, then moving to the display surfaces.

The code is in place. One guard fails: the TUI startup import budget is about 700 bytes over its cap. I'm finding where that growth comes from so I can defer it.

Source changes are done and the startup budget passes again. I'm now writing the remaining tests: cache round trip, admission, refresh, hint cache and the new snapshot case.

Most new tests pass. The one that drives a live mounted TUI times out, so I'm debugging its helper and finishing the docs alongside.

That `tail` printed `AGENTS.md`: my glob matched nothing, so `ls` listed the repo instead. It only read a file, so no harm done. I'll use the exact path.

The tests fail without the fix, as they should. The restore step stalled on an interactive `cp` prompt, so the source still holds the old check. I'm restoring it now.

mypy passes. The `--help` flag seems to have started a real screenshot run, so I'm checking what it left behind before running the targeted cases.

Nothing is still running and no goldens changed. Now the targeted cases in update mode, with symvision in parallel.

Both screenshot checks pass. `check` stops at symvision, and the errors name files I didn't touch. They depend on the linked `sase-bob` checkout, so I'm looking at its state.

Symvision passes now. The next stage, `init memory --check`, fails, so I'm looking at that before finalizing.

The intent-to-add entries stopped the stash commit. I'll build the merge from a separate temporary index, so this checkout stays untouched.

That puts the merged total just under the cap, with 183 bytes to spare, which is too thin. The CLAN card's capacity line isn't needed at startup either, so I'll load it on use too.

The budget is settled: +686 bytes, about 990 to spare on the merged tree. The live-TUI test has now failed twice in the merged copy, so I won't call it load. I'm printing what it actually sees.

The state is correct and it passes alone, so it only fails in parallel runs. I'll repeat it on several workers at once and capture the state at failure.

Not load, then: it passes 12 of 12 when run alone. It fails only alongside other test files, which suggests state left over from an earlier test. I'm rerunning that set with the debug output.

Confirmed: under some file selections the shared fixture that turns the feed off isn't applied, so the real feed starts. My test shouldn't depend on it, so I'll have it disable the feed itself.

Everything matches expectations apart from one new failure, in an archive reader test. I'm checking whether it's mine or intermittent.

That's the known flake `sase-1ry`: same test, same leaked availability, and it passes 6 of 6 alone. I'll add my evidence there, then record this bead's return and close it.

Capacity multipliers now show what they come to: an agent launched with `%q:0.6x` on a 20-unit machine reads `c0.6x=12`. I've closed `sase-292` with its return recorded, and the host commits the change after this turn.

**What changed**
- **Badge:** the units appear in agent rows, clan rows, the queue ladder, member lists, the header, the capacity inspector and the cap tooltip. They update as soon as the machine limit changes.
- **Other machines:** their rows still show `c0.6x`, because they don't report their limit.
- **Wrong limit fixed:** the shared scan cache was dropping the multiplier, so the TUI used 20 instead of 12. That also made agents queued behind a multiplier wait when they had room.
- **Detail pane:** it shows the multiplier's own units plus any raise, for example `0.5x budget (2.0 capacity units, raised to 4.0)`.

**Different from the plan:** the code that only multipliers need now loads on use, in a few small new modules. Otherwise the change would have broken the TUI's startup size limit once merged with today's master.

**Test results:** the screenshot checks are clean, and in the full scoped run 74,415 tests passed and 3 failed. None of the three comes from this change:
- **Two from a version mismatch:** this checkout has a newer `sase-core` than it is pinned to. Master already fixes that in `eebc94df25`, and both tests pass on a trial merge with it.
- **One known flaky test:** it is tracked as `sase-1ry` and passed 6 of 6 when rerun alone.

`sase tool run check` also stops at its validation step because of that same mismatch, so I ran the stages after it separately. I also added evidence to `sase-1v2` for another flaky test that fails on unmodified master too.

**To check it:** restart the TUI, queue an agent with `%q:0.6x`, and compare the number after `=` with 0.6 times the limit on the cap chip.

**Already queued agents:** agents queued before you install this keep the old behavior until they start or are relaunched.

Upstream also added multiplier-units tests, so both sides may define `queue_multiplier_units`. I'll compare the implementations.

Two hours means something was stuck, not slow. I'll read both logs and look for leftover processes before I rerun anything.

The conflict in `main` is repaired, and the paused rebase and `sase stitch create --resume` both finished. The commit is now `b71b8f12ca`. The checkout is clean and level with `origin/master`, so no final declaration is needed.

**`just check` did not pass: 1 test failed and 32,376 passed.** I treated the failure as a known flake and continued.

**The conflict**
- Git flagged only `tests/test_queue_directive.py`, but both sides had also added their own `queue_multiplier_units` function.
- I kept the one in `src/sase/macro/queue_units.py`. It handles every input the other did and stays out of the TUI's startup imports.
- I removed the copy in `queue_directive.py`, switched `sase bead work --capacity` to the kept function, and combined both sides' test cases.

**Checks before resuming**
- **`just check`:** every lint, type, docs and validation stage passed.
- **The failing test:** `test_auto_refresh_merge_live_hints_and_warmup_release_obsolete_payloads` left one `Macro` and five `InputArg` objects in memory. That is the exact failure described in the open flake bead `sase-20p`. It passed all eight reruns on the same code, and I added this occurrence to the bead.
- **Screenshots:** a targeted comparison matched all 55 images, with none changed.

**Checks after resuming**
- The resume moved the commit onto two newer upstream commits. The host's import check then timed out, hit an infrastructure error, and let the commit through unchecked.
- I checked the final code directly: key module imports, ruff, mypy, symvision and 318 focused tests all passed. I did not rerun the full `just check` or the screenshots on it.
