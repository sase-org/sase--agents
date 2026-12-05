# Chat History - ace-run (research.7s.cld)

- **TIMESTAMP:** 2026-12-05 07:40:58 EST
- **MODEL:** claude/opus
- **AGENT:** research.7s.cld
- **PROMPT:** `~/.sase/multi_prompts/202612/gh_sase_org__sase-multiprompt-261205_072346.md`

## Prompt

%id(cld, clan=research.7s)
%m:claude/opus@xhigh %q(1.5x, w=0.25)
#gh:gh_sase-org__sase 
You are researcher cld in a 5-researcher swarm.
The other researchers, `research.7s.cdx`, `research.7s.grk`, `research.7s.mus`, `research.7s.gem`, are independently investigating the same request and will write their own self-named reports ending in `__cdx.md` and `__grk.md` and `__mus.md` and `__gem.md`. Your report will end in `__cld.md`.

Conduct your research independently and form your own conclusions. Do NOT attempt to
locate, open, read, or otherwise consult the other researcher's report from this swarm,
even if it becomes available before you finish. Do not obtain that peer's findings
indirectly through its chat transcript, summaries, or requests to the peer. You may
independently use the same external sources, shared input material, and unrelated prior
research. You may check filenames or file existence to avoid overwriting your own
output, but do not inspect the peer's report contents. If you encounter its filename,
leave the report alone. The lead researcher will read every report and synthesize their
findings after you have all finished.

I want to add `research.<id>.plan` agent and `plan=true` to `#research_swarm`. See the
^plans-in-research-swarms task in the ~/bob/sase.md file for context.

Can you do some research with the goal of helping me decide the best way to implement
this? Also, critique this plan in general. Is this a good idea? Would you take a
different approach? Make any adjustments to the requirements that you think are
justified but clearly call these out. End your analysis with a recommended solution. 
First run `sase repo open research -r "Write this research report"` and use the path it prints as `<research checkout>`. Write this research to a new markdown file under `<research checkout>/202612/`.
Choose a descriptive filename stem yourself, but the filename MUST end with the
`__cld` suffix, i.e. `<stem>__cld.md` (double underscore before the
suffix). Create the report without overwrite: if the exact file already exists, pick a
different stem instead of replacing it.


After the write succeeds, register the report as a durable snapshot:

sase artifact create -p "<absolute-report-path>" -l "research:<repo-relative-report-path>"

Use the report's actual absolute path under the opened research checkout and its path relative to the research repo root
(for example
`research:202609/topic__a.md`),
including any subdirectory the steps above put it in. Do not derive the label from
the current month, the clock, or a guessed name.
Do not pass `--move`; the source stays in the research repo for later reorganization. If
registration itself fails, report that failure — do not report the research task as
fully complete.

## Response

I've got the task context (the follow-up plan prompt pattern). Now locating the `#research_swarm` macro definition.

Read the macro and `#plan`/`#beau`; now checking decisions, glossary, and directive semantics (`%w`, `#fork`, project tags).

Confirmed audited reads auto-link the plan to the research report. Now checking the plugin's config, tests, and docs that a `plan=true` change would touch.

Still verifying one mechanic: whether the tale coder launched after plan approval inherits the research clan and `w=0.25` queue weight.

Strong evidence in prompt history: ~113 plan follow-ups after research swarms. Breaking down their wait targets, `%auto` usage, and models.

The live manual follow-up is `research.7r.final.w0`: no clan, no tribe, queue weight 1.0 — a useful baseline. Checking whether the plan format has a source/research field.

I have enough evidence. Writing the report now.

Report written and registered (`file:explicit:267f02ab90f6b7d52614749f`). Now filing the stale research-lineage side finding through `/sase_new_task`.

The finding is an existing bead (`sase-15r`, READY). Corroborating it with my new details instead of filing a duplicate.

Corroborated `sase-15r` (now +2) rather than creating a duplicate. Finishing through `/sase_final`.

I wrote the report and registered it. Short version: build `plan=true`. It automates a follow-up you already type by hand, and the plan still waits for your approval.

- **Report:** `202612/research_swarm_plan_agent__cld.md` in the research checkout
- **Registered as:** `research:202612/research_swarm_plan_agent__cld.md` (`file:explicit:267f02ab90f6b7d52614749f`)
- **Commit:** declared; the host commits it after this turn.

**What your prompt history shows:**
- About 36% of swarms (121 of 337) got a hand-typed `#plan` follow-up.
- 117 of those 121 used `%m:@xlarge`.
- The follow-ups are almost copies of the swarm prompt: the median similarity is 0.97, and about 12–19% were genuinely custom.
- Every follow-up since Dec 2 waits on `.final`; older ones mostly waited on `.linker`.
- You stopped auto-approving these plans: 33 of 48 in October used `%auto`, but only 2 of 72 since November.
- The follow-up is queued before the research finishes. The `7r` one was typed at 07:19, before the lead registered its report at 07:28, and is running now as `research.7r.final.w0`. So "I agree with all of the requirements" is a commitment you make before reading, and your real review is already the plan-approval step. Moving this into the macro removes typing and the file-name guessing, not review.

**Changes I'd make to the request (all called out in the report):**
1. **Reusable `#research/plan` macro.** Put the planner's instructions there, the same way `#research/audio` works; the swarm step just points to it. The custom follow-ups can then use it on their own.
2. **Wait only on `.final`.** The planner reads `__final.md` and runs alongside the image, audio and linker agents.
3. **Replace the blanket "I agree" with explicit rules:**
   - The report's called-out requirement changes are adopted.
   - Its open questions become plan decisions, defaulting to the report's recommendation.
   - Any memory-file changes become a decision that defaults to no.
   - If the report says "don't build", no plan is proposed.
4. **Two fixes that `plan=true` needs:**
   - The lead only registers its report when the linker runs, so with everything else off the planner would get no report.
   - The swarm's shared queue weight (0.25) would probably carry over to the coder after you approve. The planner should get its own queue setting at the normal weight.
5. **`plan_model` input, default `@xlarge`.** Add no `plan_auto` or `plan_note` in v1. Note that a `%auto` typed before the macro only reaches the first researcher, so auto-approval would later need its own input.
6. **Link the plan back to the research report** through the plan's `links:` field (`derives-from`).

**Rejected alternatives:**
- **The lead writes the plan itself:** the image and audio agents fork the lead and the linker waits on it, so all three would be held until the plan is approved and coded.
- **Giving the planner the lead's full conversation:** it fills the planner's context before it can explore the code.

**Trade-off:** keeping `research.<id>.plan` in the research clan means the clan stays open through plan review and coding. Your history has no forks of a whole research clan, so I'd accept that.

No sase or sase-core change is needed; everything it uses already ships at the plugin's `sase>=0.18.0` floor. I did not confirm that the post-approval coder inherits the 0.25 weight; the planner's own queue setting avoids it either way.

**Side finding:** research-report lineage links only look for `__a`/`__b` file suffixes, so they never fire for current swarms. That is already tracked as `sase-15r`; I added a +1 with the new details instead of filing a duplicate.
