# Chat History - ace-run (ih)

- **TIMESTAMP:** 2026-12-09 12:57:19 EST
- **MODEL:** claude/opus
- **AGENT:** ih

## Prompt

#gh:gh_sase-org__sase Why have research agents been so insistent that I dictate the sections instead of
type them? See the sase_blog_next_steps.md file in the research sidecar repo (and
related reports in that repo) for context. Make sure your report is concise, easy to
understand, and contains great visuals. 
First run `sase repo open research -r "Write this research report"` and use the path it prints as `<research checkout>`. Write this research to a new markdown file under `<research checkout>/202612/`.


After the write succeeds, register the report as a durable snapshot:

sase artifact create -p "<absolute-report-path>" -l "research:<repo-relative-report-path>"

Use the report's actual absolute path under the opened research checkout and its path relative to the research repo root
(for example
`research:202609/topic.md`),
including any subdirectory the steps above put it in. Do not derive the label from
the current month, the clock, or a guessed name.
Do not pass `--move`; the source stays in the research repo for later reorganization. If
registration itself fails, report that failure — do not report the research task as
fully complete. %m:@xlarge %q(1.5x,w=0.3)

## Response

I'm tracing where the "dictate" advice first shows up in the research repo. It starts in July and gets repeated in every blog report after that, so next I'm reading the reports that introduced it.

I've traced the chain to a single July data point. Now I'm checking the vault directly to see how the ledger evidence holds up.

The lineage is clear. One June data point got repeated through five months of reports and ended up in the vault's own schema. Next I'm drawing the figures.

Now I'm drawing the hero timeline in matplotlib and the lock-in loop in Mermaid.

The timeline renders cleanly. Next is the Mermaid loop that shows why the claim never got re-tested, and then the report itself.

Both figures look right. Now I'm writing the report.

The agents keep insisting because of a single June task, and none of them ever re-tested it. The report is at `202612/why_agents_say_dictate/why_agents_say_dictate.md` in the research repo. It's registered as `research:202612/why_agents_say_dictate/why_agents_say_dictate.md`, and the commit runs after this turn ends.

**How it happened:**
- **Where it started:** the July 28 authorship-gap report found one blog task that had finished on time without an agent: your WisprFlow brain-dump on June 11–14. From that one task, it declared "Dictation is non-negotiable." But that brain-dump was a list of what the post should contain, done in one sitting, not drafted prose.
- **Inherited, never tested:** each later report built on the previous one. August said "carried forward because they are correct," October said "Dictate zero drafts," and December said "reliably produces finished writing." By December, 3 of the 6 blog-planning reports said "dictate" without citing any evidence at all. Research swarms made it look stronger than it was: five provider drafts reading the same earlier reports is one source repeated, not five confirmations.
- **Failures were blamed on something else:**
  - The August 1 "dictate 18 answers" attempt stalled in a day. The next report blamed keeping everything in one file.
  - The four October "dictate ≥150 words" tasks were never started and were cancelled on November 20. The December report didn't mention them and then called dictation reliable.
  - The only dictation that ever worked is that one June task.
- **Now it's in your vault:** the album schema says "dictate it in the spine, never here," and old task titles say "dictate." Agents read those as your own rule, so the loop keeps going.

**What actually predicts finishing:** the October report's own data shows that tasks finished when they had one concrete output and fit in one sitting. They stalled when they asked for judgment over the whole document. That explains the brain-dump better than the fact that you spoke it.

**My recommendation:** type the December 10–19 sittings. Keep the rules that dictation was standing in for:
- you write every sentence, and agents never draft prose;
- no deleting or looking things up mid-draft — drop a `[VERIFY]` tag instead;
- one section per sitting;
- read the finished draft aloud on the rewrite pass.

To stop agents from prescribing it again, change "dictate it in the spine" to "write it in the spine" in `sase_blog_zettel.md`, and add a dated note to `sase_blog.md` saying you draft by typing. I didn't edit your vault; I only read it.

The report includes two figures: a timeline showing every "dictate" recommendation tracing back to the June task, and a diagram of why the claim never got re-tested.
