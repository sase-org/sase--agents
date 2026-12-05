# Chat History - ace-run (ho)

- **TIMESTAMP:** 2026-12-05 14:18:25 EST
- **MODEL:** claude/opus
- **AGENT:** ho

## Prompt

#gh:gh_sase-org__sase Why do I keep seeing researchers say that speedup claims for sase shouldn't be
made? In particular, the sase_blog_from_album_to_v1.md file in the research sidecar repo
says the "METR-style literature" makes this case unwinnable. Make sure your report is
concise, easy to understand, and contains great visuals. 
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
fully complete. %m:@xlarge
%q(1.5x,w=0.3)

## Response

Found the line — it's a one-sentence aside credited to the "mus" swarm report. Next I'm checking what mus actually argued and how often other research reports make the same point.

Clear pattern: METR shows up in roughly a dozen research threads since September, mostly the blog and launch-post ones. Pulling the exact passages through audited reads now.

Internal picture is clear. Now verifying the external METR facts against the primary sources and loading the diagram and chart conventions.

Key nuance surfaced: METR's Feb 2026 update calls the 19% slowdown outdated and says speedups now seem likely, just unmeasurable. Checking the sign convention and a brand-new METR note from Nov 30.

**(a) Sign convention and framing in the 2026-02-24 uplift update**

The page never defines the sign convention in one sentence. Its usage implies that negative means less time (a speedup). It contrasts the early-2025 result, which it says "causes tasks to take 19% longer," with the new estimate, "we now estimate a speedup of -18%." Its own wording therefore treats negative as faster. Both new intervals include zero (-38% to +9%, and -15% to +9%), so neither is statistically significant. That is my reading, not a figure the page states.

Relevant sentences:
- Headline on direction: "it is likely that developers are more sped up from AI tools now — in early 2026 — compared to our estimates from early 2025."
- Strength of evidence: "because of the selection effects in our experiment, our data is only very weak evidence for the size of this increase."
- Raw results: "Our raw results show some evidence for speedup."
- Outdated: the early-2025 post carries the banner "These results are out of date." It adds: "We believe these historical results no longer reflect the current impact of AI models on open-source developer productivity."

**(b) Research note "Measuring AI Uplift on a Fixed Research Task" (2026-11-30)**

URL read: https://metr.org/notes/2026-11-30-measuring-ai-uplift-on-a-fixed-research-task/

- **Setup:** 17 developers were randomly assigned to Fable 5 or Opus 4.6. After exclusions, 14 remained (7 per model). The task was RE-Bench's `ai_rd_optimize_llm_foundry`, reducing the runtime of a fine-tuning script that originally took about 298 seconds. Hybrid runs had eight hours of active human time and used Claude Code. There were also five autonomous ReAct agents per model, each with a 240M-token budget.
- **Headline:** "reached Opus 4.6's eight-hour performance after roughly 4.4 hours of active human work (1.81x speed-up, 95% CI: 0.98–3.70x)." Runtime improvement was 2.01x (95% CI: 0.97–4.51x).
- **Significance:** Neither result was significant. The note says "neither difference is statistically significant."
- **Caveats:**
  - "Our participants were not ML experts."
  - "the task was relatively easy for current models to hill-climb."
  - "our autonomous scaffolding was not fully optimized for performance at higher expenditure budgets."
  - Runtime is "only a rough proxy for the actual value of research output."
  - The note is unreviewed: "They do not necessarily reflect the views of METR as a whole."

Chart v1 rendered; fixing label collisions and spacing before drawing the two explanatory diagrams.

Chart is clean. Now drawing the "why the claim can't be won" diagram and rendering it to check fit.

Both figures pass checks. Writing the report now.

Report written. Registering it as a durable artifact.

Registered. Finishing the turn.

The researchers aren't saying SASE is slow. They're saying you can't currently back a speedup number with evidence, and a skeptic can rebut any such number with a single link to METR. That imbalance is what "unwinnable" means.

**Why you keep seeing it:** it's one argument repeated, not several independent findings. It started in cdx's Oct 7 launch-post research ("a reason to avoid performance promises"). The Nov 25 album-additions report and three Dec 4 reports carried it forward with the same two METR facts and the same fix. The album-to-v1 line comes from the mus swarm report.

**Why it holds up:** each way you could support a number fails.
- **Your own sense of speed:** in METR's 2025 study, developers felt about 20% faster but were measured about 19% slower.
- **Before vs. after SASE:** models improved over the same months, so you can't separate the tool's effect from the models'.
- **Counting agent output:** passing tests isn't the same as mergeable work. None of 15 agent PRs METR reviewed was mergeable as-is.
- **A proper study:** you're the only user. METR also says its 2026 estimates are "unreliable" for developers who run several agents at once, which is how SASE is used.

**One correction to the earlier reports:** several present the "19% slowdown" as the main fact. METR now marks that result as out of date and says speedups now seem likely, though its new numbers are too weak to show it. The stronger reason to avoid a speedup claim is the 2026 problem with measuring parallel agents. If you cite METR, date it and lead with that.

**Recommendation:** keep the no-speedup rule. Use the planned timed case study (`^one-bob-e2e-feature`) instead: one real task with human minutes, elapsed time and what went wrong. The report includes a "say this instead" table.

**Visuals:**
- A chart comparing what developers believed with what METR measured in 2025 and 2026, with confidence intervals.
- A diagram showing each way of backing a speedup number failing.
- A table tracing the warning back through the earlier reports.

The report was registered as `research:202612/sase_speedup_claims_and_metr/sase_speedup_claims_and_metr.md` (artifact `explicit:df5ae854784fad25911b9d92`), and the commit to the research repo is declared. The report and its figure files are in `202612/sase_speedup_claims_and_metr/` in the research checkout:
- `sase_speedup_claims_and_metr.md`
- `feelings_vs_measurements.png`
- `why_speedup_claims_fail.svg`

Sources:
- [METR: Early-2025 AI experienced OS dev study](https://metr.org/blog/2025-07-10-early-2025-ai-experienced-os-dev-study/)
- [METR: We are changing our developer productivity experiment design](https://metr.org/blog/2026-02-24-uplift-update/)
- [METR: Algorithmic vs. holistic evaluation](https://metr.org/blog/2025-08-12-research-update-towards-reconciling-slowdown-with-time-horizons)
- [METR: Many SWE-bench-passing PRs would not be merged](https://metr.org/notes/2026-03-10-many-swe-bench-passing-prs-would-not-be-merged-into-main/)
- [METR: Measuring AI uplift on a fixed research task](https://metr.org/notes/2026-11-30-measuring-ai-uplift-on-a-fixed-research-task/)
- [METR on X: slowdown finding now outdated](https://x.com/METR_Evals/status/2026355544668385373)
