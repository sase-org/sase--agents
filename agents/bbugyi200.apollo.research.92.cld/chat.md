# Chat History - ace-run (research.92.cld)

- **TIMESTAMP:** 2026-12-11 11:42:07 EST
- **MODEL:** claude/opus
- **AGENT:** research.92.cld
- **PROMPT:** `~/.sase/multi_prompts/202612/gh_sase_org__sase-multiprompt-261211_113427.md`

## Prompt

%id(cld, clan=research.92)
%m:claude/opus@xhigh %q(1.5x, w=0.25)
#gh:gh_sase-org__sase 
You are researcher cld in a 4-researcher swarm.
The other researchers, `research.92.cdx`, `research.92.grk`, `research.92.mus`, are independently investigating the same request and will write their own self-named reports ending in `__cdx.md` and `__grk.md` and `__mus.md`. Your report will end in `__cld.md`.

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

I'm gathering context: I've read the cue-cards report, and now I'm checking earlier research for mentions of the paper before I fetch the paper itself.

I'm reading the paper: about a third of the way through its 37 pages. So far I've covered its core framework and the first case evidence.

Report written and registered. Now finishing the turn through `/sase_final`.

I've written the summary to `research:202612/beyond_the_agent_harness_for_the_conclusion__cld.md` and registered it as artifact `explicit:5fc36ebc90cc12bcdff5ea49`. The commit is declared and lands when this turn ends. I read all 37 pages from the copy in your library; arXiv lists only v1 (3 Nov 2026).

**What the paper is.** It's a one-author preprint by Lei Hua, not peer reviewed. Despite the title, it's mostly a set of rules for deciding whether a mechanism or failure belongs to:
- the agent harness (one run),
- a "factory harness" above it (anything that coordinates runs, carries state from one run to a later one, or learns from run outcomes),
- or a domain layer above that (rules, eval sets).

It tests these rules on a one-person setup: Hua alone runs six projects with three swappable harnesses, which is close to your situation. Every result is hedged, it makes no claim about engineers' jobs, and none of its seven hypotheses has been tested.

**The four ideas that matter for the Conclusion:**
1. **A concrete definition of "the factory":** everything that coordinates runs, carries state between them, or learns from how they turned out. The intro owns the definition, so put this precision in the intro fold (`swes_build_the_software_factory`) or §1, not the Conclusion.
2. **An answer to the objection in beat 1.** In Hua's setup, reviewing becomes reviewing intent and acceptance evidence, and debugging becomes turning failures into checks. Talking to users becomes the domain layer. One caveat: "the operator reviews only intent" comes from Hua's own earlier talk, and in one case the work still wasn't unattended.
3. **The honest limit on "ONLY" (§9).** A factory adds little when work is interactive single sessions with a human reviewing every change. It becomes necessary once runs are unattended, numerous, or share resources. That's the condition under which your personal account becomes the general claim.
4. **The strongest counterargument, which is Hua's own hypothesis.** The factory's structure settles early, and later work shifts to the domain layer. Hua's own data doesn't show this yet (about 40 factory fixes in the first month), and neither do your ~19K commits. That makes it a natural setup for the "SASE's purpose is to build the next SASE" kicker, if you want it.

**Recommendation:** don't cite the paper in the Conclusion; beat 1's one outward link is already the Harjot Gill episode. Use it as background for beat 1, and cite it in §1 (`sase_is_a_meta_harness`, sitting 3). In the paper's terms, SASE is a meta-harness (it wraps several agent CLIs) that grew a factory harness. Its single-turn agents also make the paper's "one run" boundary explicit.

The report also covers what not to borrow (tiny unblinded samples, about four weeks of history, agreement measured only between two AI models of the same family), a table mapping SASE onto the paper's five layers, and a 15-minute skim path with page numbers. One thing I noticed along the way: your Dec 4 `sase listen` render of this paper failed at the script step (Gemini 404), so there's no audio version.
