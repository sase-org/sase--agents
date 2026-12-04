# Chat History - ace-run (research.7l.cld)

- **TIMESTAMP:** 2026-12-04 10:03:22 EST
- **MODEL:** claude/opus
- **AGENT:** research.7l.cld
- **PROMPT:** `~/.sase/multi_prompts/202612/gh_sase_org__sase-multiprompt-261204_095426.md`

## Prompt

%id(cld, clan=research.7l)
%m:claude/opus@xhigh %q(1.5x, w=0.25)
#gh:gh_sase-org__sase 
You are researcher cld in a 5-researcher swarm.
The other researchers, `research.7l.cdx`, `research.7l.grk`, `research.7l.mus`, `research.7l.gem`, are independently investigating the same request and will write their own self-named reports ending in `__cdx.md` and `__grk.md` and `__mus.md` and `__gem.md`. Your report will end in `__cld.md`.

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
^agent-hijack-record task in the ~/bob/sase_blog.md file and the bob-cli project's "record note"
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

Still researching: I'm checking whether any hijack has actually succeeded on this machine, since the ledger directory here looks empty.

Status: I've confirmed that one real hijack is still sitting unresolved on athena (from Dec 3). Now checking the blog drafts and the "turn" section outline so the claim fits the post.

Status: evidence gathered. I'm checking the `bob records new` syntax so I can include a ready-to-paste command, then I'll write the report.

Status: claim drafted and dry-run validated with `bob records new` (nothing was written to the vault). Writing the report now.

I've written the report and registered it as an artifact. The research repo commit was accepted and lands when this turn ends.

## Recommended claim

> A SASE agent runs headless, so there's no Esc key to hit when one stalls, and killing it gives up the work along with the process. A hijack stops the turn but keeps the work — its workspace, half-finished diff, and place in the session — so I choose who takes the next turn: the same model, the same model with a hint, or a smarter one, even from another lab.

It's two sentences and 359 characters: the problem, then how hijack works and what it buys you. It's your Keep idea from 2026-10-30 ("kill a running agent and then run a smarter agent in the same workspace…") put in reader-facing words. It also answers the question the *Agents Are Single-Turn* record leaves open: what happens when a turn goes wrong. "Even from another lab" is accurate. Escalate moves up `@large` → `@xlarge`, those aliases include models from several providers, and at the top rung Escalate becomes Switch, which picks a different provider or model. I ran this exact claim through `bob records new zettel 'Agent Hijack' … --dry-run` and the output was clean. Nothing was written to your vault.

## Recommended section

**`turn` (🔁 Turn < Session < Clan < Tribe)**, which is what your task already says. Hijack is defined in turn terms: it stops the current turn, waits for a safe point between turns when one is finishing, and the successor is the next turn in the same session.

- **`the_agent_clis`** (your Dec 4 highlight comment) came second. I'd use it as a cross-link from *Auto-Retry Agent Failure*: auto-retry handles failures you can predict, and hijack handles the ones you can't.
- **The not-ready section:** the Nov 25 swarm's advice to treat hijack as a limitation came before the dependability fixes landed.

The title will sort first in the 🔁 section of Bob's walk. That doesn't matter, because `sase_blog_contents.md` sets the article order.

## Things you should know

- **It's still not reliable, so the claim promises nothing about reliability.**
  - "Fix agent hijacking!" is still open and scheduled for 12-08.
  - Apollo has no hijack records at all.
  - Athena has one, from a Codex agent on 12-03, and it's still unresolved (`held`).
  - That same morning the "provider disabled" escalation bug was filed from athena, and its fix landed at 09:58. I inferred the link from timing; I didn't confirm it in the transcript.
- **Cost:** about 88 commits, about 23k lines of hijack code in the sase repo and about 21.6k lines of tests, not counting the Rust side in sase-core.
- **It contradicts *Delete Stuff*,** which names agent hijacking as the first thing to delete. Either change that example, or keep both and say openly that hijack is your best recovery feature and also the most expensive keypress in SASE. That second framing fits well as a note on *SASE Is Too Complex*. Either way, keep it out of this record's claim.

The report also has three alternative claims (the shortest is one sentence of about 200 characters), suggested dated `## Notes` bullets, and a ready-to-run capture command.

**Report:** `202612/agent_hijack_zettel_claim__cld.md` in the research repo (artifact `research:202612/agent_hijack_zettel_claim__cld.md`)
