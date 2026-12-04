# Chat History - ace-run (research.66.cld)

- **TIMESTAMP:** 2026-12-04 10:03:02 EST
- **MODEL:** claude/opus
- **AGENT:** research.66.cld
- **PROMPT:** `~/.sase/multi_prompts/202612/gh_sase_org__sase-multiprompt-261204_095148.md`

## Prompt

%id(cld, clan=research.66)
%m:claude/opus@xhigh %q(1.5x, w=0.25)
#gh:gh_sase-org__sase 
You are researcher cld in a 5-researcher swarm.
The other researchers, `research.66.cdx`, `research.66.grk`, `research.66.mus`, `research.66.gem`, are independently investigating the same request and will write their own self-named reports ending in `__cdx.md` and `__grk.md` and `__mus.md` and `__gem.md`. Your report will end in `__cld.md`.

Conduct your research independently and form your own conclusions. Do NOT attempt to
locate, open, read, or otherwise consult the other researcher's report from this swarm,
even if it becomes available before you finish. Do not obtain that peer's findings
indirectly through its chat transcript, summaries, or requests to the peer. You may
independently use the same external sources, shared input material, and unrelated prior
research. You may check filenames or file existence to avoid overwriting your own
output, but do not inspect the peer's report contents. If you encounter its filename,
leave the report alone. The lead researcher will read every report and synthesize their
findings after you have all finished.

Can you do some research with the goal of helping me think of the best possible claim
(one or two sentences--or three or four--use your best judgement) and section for this
new ~/bob/sase_blog_zettel/ record note that I am planning on adding? See the
^record-alternations task in the ~/bob/sase_blog.md file and the bob-cli project's "record note"
glossary memory web strand for context.

End your analysis with a recommended claim and section for this new record note. 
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

Status: confirmed this swarm itself was launched through a macro. Now searching Bryan's prompt history for real `%{…}` alternation uses so the claim rests on how they're actually used.

Status: research done — writing the report now. Checking that my target filename doesn't already exist first.

Registration succeeded. Now finishing the turn through the finalizer.

I recommend putting the Alternations record in the `macros` section, with a claim built on your own line, "Alternations allow for 'vibe evals'". You highlighted that line in your 2026-10-19 notes and commented "YES".

**Section:** `macros` (📜 Prompt language (macros)). It's the section your task names, and it's the right home because `%{…}` is prompt syntax alongside `%wait` and `%m`. The planned "The Wait Directive" record pairs with it: alternations fan work out, `%wait` brings it back together.

**Claim:**
```text
An alternation like `%{A | B | C}` launches one agent per branch, and several alternations multiply into every combination. That turns a "vibe eval" (the same task on my own code, run side by side across models, effort levels, or with and without one instruction) into a few keystrokes instead of a project. Cheap comparison is how comparing models stopped being an experiment and became a habit.
```

What backs it up:
- **The feature started as model comparison.** The first commit (`5623183997`, 2026-04-12) generalized the old two-model shortcut `%m(opus,sonnet)` into `%alt`. The single-branch version, which launches one agent with a sentence and one without it, was added the same day. That makes it a one-sentence test of whether an instruction matters.
- **Your prompt history shows the habit.** It starts on 2026-07-06, so these counts are a minimum:
  - You typed `%{…}` in 17 prompts: model comparisons, running one prompt over a list of tasks, and continuing several earlier sessions at once.
  - `#m_opus_codex`, your macro for `%{%m:opus | %m:#codex}`, was used 25 times, 23 of them in July.
  - On 2026-07-24 you chained two models' diagnoses into a third agent that judged them. `#research_swarm` then took over, with 410 uses and growing every month through October.
  - The swarm macro is not built on `%{…}` itself; it's a separate, reusable version of the same pattern.
- **It doesn't repeat the neighboring records.** Model Alias Pools picks one model from a pool, while an alternation runs all of them. Agent Control Flow is about agents coordinating, while alternation branches run independently and you compare the results. The claim also complements "Evals" (Future Work) rather than contradicting it, since real metric-backed evals are still missing.

The report also has shorter one- and two-sentence versions, the other claims I considered, an optional title ("Alternations Are Vibe Evals"), and ideas for dated Notes. One thing to know: the screenshot `20260619_214831.png` that the earlier drafts point to as the alternations example no longer exists, so it needs to be re-shot.

The report is at `202612/alternations_zettel_claim/alternations_zettel_claim__cld.md` in the research repo. It's registered as `research:202612/alternations_zettel_claim/alternations_zettel_claim__cld.md` (`file:explicit:d5626f30d3aac39165e58711`), and the commit is declared.

Sources:
- [Vibe Checks Are All You Need](https://olshansky.substack.com/p/vibe-checks-are-all-you-need)
- [In defense of vibes-based evaluations](https://frontierai.substack.com/p/in-defense-of-vibes-based-evaluations)
- [The Pragmatic Engineer: evals](https://newsletter.pragmaticengineer.com/p/evals)
- [VibeCheck (arXiv 2410.12851)](https://arxiv.org/pdf/2410.12851)
