# Chat History - ace-run (1lj)

- **TIMESTAMP:** 2026-12-09 10:54:29 EST
- **MODEL:** claude/opus
- **AGENT:** 1lj

## Prompt

#gh:gh_sase-org__sase Why does the bob-cli project have so many more decisions memory strands than this
project does. See the decisions_strand_edits_sase_vs_bob_cli.md file in the research
sidecar repo for context. Make sure your report is concise, easy to understand, and
contains great visuals. 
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

Opening bob-cli to compare its decisions web with sase's.

Volume isn't the driver: bob-cli and sase landed similar commit counts since Sep 30, but bob-cli wrote 116 records to sase's 8. Now checking what instructs bob-cli agents to write records.

Reading sase's docs-routing note and decisions roster to compare with bob-cli's.

Found a key mechanism: bob-cli plans carry a `decision_record` memory decision that offers to mint a new record. Now counting how often each project's plans do that.

Bob-cli records aren't smaller (median 378 words vs 315), so it records more choices, not finer slices. Now sorting records by product area.

Most records in both repos are authorized by plans. One bob-cli record, `decision-rules-are-read-at-planning-time`, looks like it tells planners to offer new records. Reading it.

Bob-cli's records spread across six product areas: capture, albums/cards, the review walk, calendar, tasks, and references. Now building the plan funnel and weekly timeline for the charts.

In the shared Oct–Dec window, sase added 8 records and bob-cli added 111. Confirming whether bob-cli's roster growth is what motivated sase's `rosters-load-on-demand` decision.

I have the evidence. Loading the diagram and chart skills before drawing the figures.

Building the timeline chart: cumulative records on top, weekly plans below.

Found a distortion: a Sep 9 "backfill missing plan archives" commit added ~380 old sase plans at once, so git add dates are unreliable. Switching to the plans' month directories.

The timeline chart reads well. Before the second chart, spot-checking the "no existing record governs X" plan phrasing I plan to cite.

Dropping that phrasing stat: those plans mostly just say no record covers a topic, which doesn't show minting. Now drawing the per-plan rate chart.

Now the Mermaid loop figure showing why bob-cli's count compounds.

Loop figure renders; tightening its labels for one revision.

All three figures pass. Checking the research repo's conventions before writing the report.

Writing the report and figures into the research checkout.

Report written. Registering it as a durable artifact.

Registration succeeded. Finishing the turn through the SASE final declaration.

I wrote the report. It's at `research:202612/why_bob_cli_has_more_decisions/why_bob_cli_has_more_decisions.md` and is registered as artifact `explicit:0393a4147a56be935079cb67`. The host commits it to the research repo after this turn.

**Short answer:** it isn't different rules, an older web, or more planning. Bob-cli's plans write memory far more often, and Bob's rules keep changing.

**What doesn't explain it:**
- **Same rules.** Both projects use the same plan and memory-write skills, the same "design decision → decision record" docs routing, and the same "records are immutable" sentence.
- **Age.** Bob-cli's web is 5 weeks younger (launched Sep 30; sase's launched Aug 24).
- **Planning volume.** After each web launched, both wrote about 1,500 plans (sase at least 1,478, bob-cli 1,559).
- **Records split elsewhere.** sase-core, sase-github, sase-telegram and sase-nvim have no decisions webs of their own.

**What does:**
1. **Bob-cli plans write memory about 3× as often.** Plans in both projects offer Bryan design choices at the same rate (29% vs 30%). But bob-cli plans offer 46 memory edits per 100 plans to sase's 14, which works out to **7.1 new records per 100 plans versus 1.2**. Bob-cli plans offered to create a new record 99 times and Bryan accepted 45; sase plans offered 6 times and he accepted 2.
2. **Changing a rule means writing a new record.** Bob is made of many small rules a user touches, such as close keys, capture syntax and calendar sync. When one changes, the old record can't be edited, so a successor gets written. **64 of bob-cli's 116 records replace an older one**, fully or partly; in sase, 9 of 32 do.
3. **Bryan's planning moved to bob-cli.** sase plans fell from 953 in August to 209 in November, while bob-cli's rose to 733. Since Oct 1, sase has added **8** records and bob-cli **111**.

**Visuals in the report:**
- a timeline chart of cumulative records over monthly plan counts, showing the gap opening in October
- a bar chart of per-100-plan rates, showing equal design choices but very different memory writes
- a diagram of the loop that keeps adding records in bob-cli
- small tables of the monthly numbers and the replaced-record counts

**Caveats:**
- I counted plans by their month folder, not by git date: a Sep 9 sase commit re-added about 380 old plans at once.
- The 99 and 6 offer counts are lower bounds, because only about a third of plans have the file that records whether a proposed record already existed.
- The per-area counts in the report are approximate, since I grouped records by keywords in their names.

The report also covers the cost to bob-cli: its record list grew by about 40 a month in October and November, and its size is what led to the decision to load that list on demand. It suggests ways to bring the two projects closer, all at the planning step rather than in configuration.
