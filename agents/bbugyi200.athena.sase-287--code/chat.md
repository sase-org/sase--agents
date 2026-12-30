# Chat History - ace-run (sase-287--code)

- **TIMESTAMP:** 2026-12-30 07:35:23 EST
- **MODEL:** claude/opus
- **AGENT:** sase-287--code

## Prompt

%queue(capacity=5)
%model:@medium
#gh:gh_sase-org__sase
@plan:202612/telegram_model_effort_titles.md

The above plan has been reviewed and approved. Implement it now.

%macros_enabled:false
Reviewer decisions for this plan (final · reviewer via ACE):
- hide_body_line = no (planner default: no). Implement the "hide_body_line = no" branch; ignore "hide_body_line = yes". Context: "Should Telegram drop the first body line that repeats the title with the old CLAUDE(opus) label?".
- failed_title = yes (planner default: yes). Implement the "failed_title = yes" branch; ignore "failed_title = no". Context: "Should a failed agent's title say Failed instead of Complete?".
- match_lists = yes (planner default: yes). Implement the "match_lists = yes" branch; ignore "match_lists = no". Context: "Should /list and /show also write opus@high instead of opus @ high?".
Implement only the branches selected above.
%macros_enabled:true


## Response

The shell is now in the telegram checkout, so I'll use absolute paths from here.

The Rust build was killed while waiting for memory. I'll retry it in the background while I write code, and check what's already usable.

`ruff format` also touched the unrelated `bead_format.py`, so I'm reverting that one. Now the tests.

Replay is clean: 200 rows, no `PROVIDER(` titles. The telegram suite hit my 100s cap, so I'll let the official checks run fully, both repos at once.

Telegram's check passes. The symvision failure involves pragmas for `sase-bob`, which I haven't touched, so I'm checking whether that checkout is missing or stale.

All individual gates pass now. The related suites show 4 failures, so I'm looking at those before the full check.

The plan calls the parameter optional, so `_build_plan_gate_spec` should default it as well.

Every lint gate passes, and 74,200 tests pass with one failure in usage-pacing alerts. I need to know whether I caused it.

Telegram titles now show the model and effort the run recorded, such as `opus@high Complete`, with no provider. The work is finished and submitted, and SASE commits both repos when this turn ends. The running bot won't change until you reinstall sase and sase-telegram.

**What changed**
- **Finished and review titles:** these use the model, provider and effort saved in the agent's run record, instead of the runner's in-memory copy, which was sometimes wrong.
- **Failed agents:** the title now reads `❌ opus@high Failed`.
- **Launch titles:** a model named in the prompt shows right away. Otherwise the bot waits up to 8 seconds, shared across the whole launch, for the agent to record its model. If a pool or usage-paced choice is still open by then, the title says `Agent`.
- **`/list` and `/show`:** both now write `opus@high`.
- **First body line:** it still shows `CLAUDE(opus)`, as you decided.

I also fixed one case the plan didn't mention. In a prompt with several `---` segments, one agent's launch title could have shown another segment's model. Those agents now use only their own run record.

**Checks**
- **sase-telegram:** the full check passes.
- **sase:** the check exited with one test failure; all lint gates and the other 74,200 tests passed. The failure is a known flaky test (`sase-27z`, a lock timeout in usage pacing). It passed on every rerun, and I added this sighting to its bead.
- **Real notifications:** the 200 most recent agent and plan notifications all format without a provider in the title. They predate this change, so they show just the model.

**After you reinstall:** check that a finished title reads like `opus@high Complete` and that Telegram doesn't turn `@high` into a link. I couldn't test the link part from here.

`sase-287` is closed with its return recorded.
