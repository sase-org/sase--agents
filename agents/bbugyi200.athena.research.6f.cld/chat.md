# Chat History - ace-run (research.6f.cld)

- **TIMESTAMP:** 2026-12-11 19:59:08 EST
- **MODEL:** claude/opus
- **AGENT:** research.6f.cld
- **PROMPT:** `~/.sase/multi_prompts/202612/gh_sase_org__sase-multiprompt-261211_194358.md`

## Prompt

%id(cld, clan=research.6f)
%m:claude/opus@xhigh %q(1.5x, w=0.25)
#gh:gh_sase-org__sase 
You are researcher cld in a 4-researcher swarm.
The other researchers, `research.6f.cdx`, `research.6f.grk`, `research.6f.mus`, are independently investigating the same request and will write their own self-named reports ending in `__cdx.md` and `__grk.md` and `__mus.md`. Your report will end in `__cld.md`.

Conduct your research independently and form your own conclusions. Do NOT attempt to
locate, open, read, or otherwise consult the other researcher's report from this swarm,
even if it becomes available before you finish. Do not obtain that peer's findings
indirectly through its chat transcript, summaries, or requests to the peer. You may
independently use the same external sources, shared input material, and unrelated prior
research. You may check filenames or file existence to avoid overwriting your own
output, but do not inspect the peer's report contents. If you encounter its filename,
leave the report alone. The lead researcher will read every report and synthesize their
findings after you have all finished.

I want to work the ^escalate-stranded-and-qs task in the ~/bob/sase.md file.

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

Reading the task notes and SASE's memory/glossary now. Next I'll map how stranding, questions, plan proposal, handoff, and the existing hijack escalation ladder work in code.

Checking a `sase autonomy` command I just spotted — it may already model "who is allowed to escalate to a human".

Now pulling real data: question gates and plan proposals by originating model alias.

Data mining underway: 167 question gates so far; refining the join to each asking turn's model/alias, then doing the same for plan proposals and stranded beads.

Found that sub-`@large` plan proposals are rare (~25 of ~3,900), but the epic ones are mostly `@medium` land agents whose epics got auto-approved. Now checking stranded-bead data by model.

Data done: ~157 stranded beads outstanding (103 from sub-`@xlarge` workers, mostly historical), ~3/week newly stranded. One last count on recent question volume, then I'll write the report.

Writing the report next. I'll check the house style for Mermaid figures first, since one flow diagram will help.

Mermaid render hit a browser-path environment issue; retrying with the system Chrome, then writing the report.

Report written; registering it as an artifact snapshot now.

Registration succeeded. Now finishing the turn through `/sase_final`.

The report is written and registered as an artifact (`file:explicit:aae2bf696dd9dfee8d30940b`). The host commits it to the research repo when this turn ends.

**Verdict:** I'd build this, but the host should enforce it. An `/sase_escalate` skill on its own won't hold. The weakest models follow meta-instructions least reliably, and agents usually don't know their own tier: 974 of 1,595 December runs have no model alias recorded. A crashed turn can't run a skill at all.

**What the athena data shows:**
- **Questions:** 58 of the 117 questions with a known asker came from agents below `@xlarge`. I sampled 8 recent ones. 3 were instruction or procedure conflicts a stronger model could likely have settled. The other 5 needed you: a physical click on the Mac, a secret, or authority to overwrite a protected build. On Nov 26 you replied to one `@medium` agent with "think hard about doing this programmatically", which is this escalation done by hand.
- **Plans:** agents below `@large` proposed only about 25 of roughly 3,900 plans. But all 10 such epic plans since Oct 24 were auto-approved by `%auto` with no human review. They came from `@medium` coders working under land agents, including the deep "Finish…" chains. This is where escalation helps most.
- **Stranded beads:** 157 are stranded now, and 103 were last run below `@xlarge`. In sase, 60 of 71 stranded phases were last run below `@large`. About 3 a week are newly stranded by those agents.
- **Cost:** about 30–40 extra `@xlarge` turns a month, roughly one a day.

**Requirement changes I'd make (each is marked in the report):**
- **How to tell an agent's tier:** go by capability. For the same model, a higher effort setting counts as at least as strong. Add a list of top models such as Fable. Today's alias check would treat `opus@max` and Fable runs as unknown and force them to escalate.
- **Models you pin yourself:** exempt sessions where you typed the prompt and pinned a specific model. These are often provider tests. It's a config switch you can turn off if you really mean "always".
- **Which strands escalate:** only judgment strands, where the agent left the bead open or kept it. Not crashes, and never runs you stopped yourself. Don't sweep the 103-bead backlog automatically; give the stranded-bead dialog a manual "Escalate" option for it instead.
- **Plan targets:** tale plans escalate to `@large`, epic plans to `@xlarge`. `@large` agents keep proposing epics, as your rule says.
- **How questions escalate:** the `@xlarge` agent takes over the work. It doesn't answer the weaker agent's question for you. You see at most one round of questions, and they come from `@xlarge`. This keeps your Oct 24 rule that no agent answers a question meant for you.
- **New additions:** if no `@xlarge` model is available, the question goes to you as today. Any weak agent can escalate voluntarily when stuck. Each escalation records whether it resolved the issue or had to forward it to you, so you can judge after a month whether it's worth it.

**Recommended solution:** an epic in five phases.
1. **Shared policy in sase-core:** generalize the existing hijack "Escalate" ladder into one escalation policy, and add an `escalation:` config section.
2. **`sase agent escalate` and `/sase_escalate`:** the voluntary path. "Escalate" alone would be ambiguous, because `sase tool run` already uses "escalation" for handing a long command to a monitor.
3. **Automatic conversion:** when an agent below the required tier runs `sase questions` or `sase plan propose`, it gets an escalation successor in the same session instead of a question or plan gate.
4. **A `stranded_escalation` background job:** modeled on the existing `epic_liveness` job, it relaunches each judgment-stranded bead once on `@xlarge` before it reaches you.
5. **Measurement:** track outcomes, then record the decision in memory.

Phases 3–4 change what you see, so they'd ship behind a beta flag.

**Side finding:** in today's hijack recovery panel, I believe "Escalate" on an `opus@max` or Fable run would pick `claude/opus@high`, which is a downgrade. The cause is the same alias check. I found this by reading the code and didn't reproduce it. I didn't file a bead because four researchers might each file one, so that's your call; phase 1 fixes it either way.

**Open questions for you:**
- Keep the pinned-model exemption, or escalate truly always?
- Should the `@xlarge` agent finish the work after resolving a question, or hand it back down?
- Should epic plans require `@xlarge`?

Report: `sase/repos/research/202612/escalate_stranded_and_questions_to_xlarge__cld.md` (label `research:202612/escalate_stranded_and_questions_to_xlarge__cld.md`)
