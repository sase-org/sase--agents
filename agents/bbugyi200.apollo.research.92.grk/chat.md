# Chat History - ace-run (research.92.grk)

- **TIMESTAMP:** 2026-12-11 11:43:04 EST
- **MODEL:** grok/grok-4.6
- **AGENT:** research.92.grk
- **PROMPT:** `~/.sase/multi_prompts/202612/gh_sase_org__sase-multiprompt-261211_113427.md`

## Prompt

%id(grk, clan=research.92)
%m:grok/grok-4.6@xhigh %q(1.5x, w=0.25)
#gh:gh_sase-org__sase 
You are researcher grk in a 4-researcher swarm.
The other researchers, `research.92.cdx`, `research.92.cld`, `research.92.mus`, are independently investigating the same request and will write their own self-named reports ending in `__cdx.md` and `__cld.md` and `__mus.md`. Your report will end in `__grk.md`.

Conduct your research independently and form your own conclusions. Do NOT attempt to
locate, open, read, or otherwise consult the other researcher's report from this swarm,
even if it becomes available before you finish. Do not obtain that peer's findings
indirectly through its chat transcript, summaries, or requests to the peer. You may
independently use the same external sources, shared input material, and unrelated prior
research. You may check filenames or file existence to avoid overwriting your own
output, but do not inspect the peer's report contents. If you encounter its filename,
leave the report alone. The lead researcher will read every report and synthesize their
findings after you have all finished.

Can you help me create an excellent summary of the "Beyond the Agent Harness" paper with
the goal of helping me understand everything that I should know about this paper before
writing the "Conclusion" section of the blog post (keep it concise and focus on
high-value ideas). See the sase_blog_conclusion_cue_cards.md file in the research
sidecar repo for context. 
First run `sase repo open research -r "Write this research report"` and use the path it prints as `<research checkout>`. Write this research to a new markdown file under `<research checkout>/202612/`.
Choose a descriptive filename stem yourself, but the filename MUST end with the
`__grk` suffix, i.e. `<stem>__grk.md` (double underscore before the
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

I'll start by opening the research sidecar and reading the skills this report depends on, then I'll work from the cue cards and the paper.

I’ll record the skills, read artifact memory, and open the research sidecar next so the cue cards and paper sit on an audited path.

The memory read failed on a spaced glossary selector; I’ll retry that and wait for the research repo open.

The research checkout is open. Next I’ll locate the cue cards, check existing `__grk` filenames, and gather the paper.

I’ll read the cue cards as an audited artifact, then locate the paper and the research-report conventions.

The cue cards point at arXiv:2611.06946. I’ll pull the paper and check whether Bryan already has notes on it.

I’ll pull the paper text, check Bryan’s library, and look at report conventions plus any independent prior notes.

The paper is queued in Bryan’s library. I’ll read his notes and the rest of the paper next, focusing on claims the Conclusion can actually use.

I have the paper’s claims and the cue-card constraints. Next I’ll draw the layer-assignment figure and write the report.

The first figure was too wide. I’ll compact the labels and rerender.

The figure reads cleanly. I’ll write the report around that assignment rule and the Conclusion’s three beats.

Hua’s paper is a **layer-assignment rule**, silent on engineers’ jobs. That silence is what the Conclusion should use.

**Report:** `research:202612/beyond_the_agent_harness_blog_conclusion/beyond_the_agent_harness_blog_conclusion__grk.md`  
**Snapshot:** `file:explicit:a48aa01d25b69fd930f4f397` (source left in the research repo)

### What to take into the sitting

Lei Hua, *Beyond the Agent Harness* (arXiv:2611.06946, 3 Nov 2026), argues that a layer above the coding-agent harness already exists. The missing piece is a **rule for which layer a mechanism or a failure belongs to**. A *run* is one agent session, dispatch to terminal status. Tests fire in order and stop at the first hit: plant → domain → factory harness (coordinates runs, hands state to a later run, or updates from outcomes) → agent harness (one run) → model.

The paper never uses “job,” “profession,” or “career.” “Software factory” in its neighborhood already names a vendor (factory.com), Shapiro’s dark-factory maturity rung, Pento’s “many agents against a backlog,” and Li et al.’s still-inside-the-harness cross-run machinery. Hua disclaims Factory the company.

### How to spend it in ~350–550 words

- **Beat 1 (factories).** Private contrast only. Disambiguate “software factory” in a clause, keep “ONLY” as a first-person narrowing, and answer the review/debug objection the way Hua’s own case does (operator still reviews intent and acceptance). Do not cite this paper as support for a profession-level prediction. Do not link arXiv:2611.06946; the two outward-link slots are already Harjot Gill and the decisions list.
- **Beat 2 (tree shaker).** The stealable idea is the **run boundary plus origin / control-gap / fix**. Leave System F, E1–E7 numbers, and κ scores out.
- **Beat 3.** No work for this paper.

H1 (“factory gates move outcomes more than harness swaps, model held fixed”) can privately stiffen confidence that the outer layer is the leverage. It is a mechanism-effectiveness hypothesis, not the spoken “ONLY job” sentence.

Library check: 1 of 1 candidates already in your library (0 finished); queued since 2026-12-03 under `sase_blog#^ref-beyond-the-agent-harness`.
