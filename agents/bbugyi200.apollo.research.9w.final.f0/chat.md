# Chat History - ace-run (research.9w.final.f0)

- **TIMESTAMP:** 2026-12-20 13:04:17 EST
- **MODEL:** claude/opus
- **AGENT:** research.9w.final.f0

## Prompt

#gh:gh_sase-org__sase 
%macros_enabled:false
# Previous Continuation

This fork uses versioned continuation replay. Blocks are stable, parent-first projections of exact continuation nodes; any historical source without recoverable node provenance is represented as an opaque legacy boundary.

- **Projection version:** `1`
- **Ordered nodes:** `1`

## Continuation Block `block:v1:ecebd50effd4a7ddae166336f61e1de1`

- **Node:** `agent-delta:20261220111948:6ce47408b3707ffe`
- **Kind:** `agent_delta`
- **Parents:** (none)
- **Content:** `local:continuation/records/agent_delta/agent-delta:20261220111948:6ce47408b3707ffe.json`

### User

**Protected user instruction.** Carry this request unless an explicit attributed update supersedes it.

%clan(research.9w, tribe=research, summary=[[[bold]RESEARCH SWARM[/bold]]]) %id:research.9w.final %m:@xxlarge
%wait:research.9w.cdx %wait:research.9w.cld %wait:research.9w.grk %wait:research.9w.gem %q(1.5x, w=0.25)
#gh:gh_sase-org__sase 
You are the lead researcher: 4 independent researchers have reported on the request
below, and you will add your own research and merge every perspective into one
consolidated report.

SASE derives your plan's links from the artifacts you read this turn; use
`sase artifact read` for context you actually used.

Research request:

Can you do some research with the goal of helping me determine how similar sase is to
paperclip? Also, can you find any other tools / GitHub projects that are even more
similar to sase? Give paperclip and every other similar project you think is worth
flagging a similarity score between 1-10.

When you author or carry over Mermaid diagrams, load `/mermaid_diagrams` before
drafting, even when no image or diagrams companion runs. The skill has the shared
figure-selection, styling, and PDF-render review rules. If the provider skill is not
deployed, verify the edited plugin's guide with `sase macro show skill/mermaid_diagrams --format raw` (or
`sase macro show /mermaid_diagrams --format raw`) and use the form this host supports.
This guidance does not enable a companion diagrams agent.

The researchers' registered reports:

{% for a in wait.artifacts if a.kind == "markdown" and a.label and a.label.startswith("research:") %}
- wait_name={{ a.wait_name }} label={{ a.label }} source_path={{ a.source_path }} path={{ a.path }} ref={{ a.ref }}
{% endfor %}

Month directory (create it if missing):

First run `sase repo open research -r "Write the swarm research reports"` and use
the path it prints as `<research checkout>`. The month directory is
`<research checkout>/202612`; create it if missing.

Steps:

1. From the registered reports above, identify exactly one report per expected suffix
   in cdx, cld, grk, gem, belonging to this
   dispatch's `research.9w.cdx`, `research.9w.cld`, `research.9w.grk`, `research.9w.gem` dependencies, matching by `wait_name` and the canonical research
   label's existing `__<suffix>.md` suffix. Never reassign suffixes from list order.
   Read each report through its canonical research reference (or the `ref` field's
   `file:<id>` reference if the original has
   moved) using `sase artifact read`. Do not read predecessor chat transcripts. If the
   records above do not identify exactly one report per expected suffix, stop and report
   the missing or ambiguous input instead of guessing.
2. Research the request yourself, prioritizing gaps, weak evidence, and disagreements
   between the reports.
3. Pick a descriptive stem `<name>` that collides with nothing in the month directory
   (do NOT end the name with `_consolidated` or `_<YYYYmmdd>` or anything similar unless
   it relates to the research topic), create `<month-dir>/<name>/`, and move each report
   inside it as `<name>__<suffix>.md`, preserving its existing suffix. Each report's
   `source_path` is provenance for where it lives in your own opened research checkout;
   resolve its canonical repo-relative path there before moving it. Never modify the
   other agents' checkouts or the stored snapshot recorded at `ref` — only the copy in
   your own checkout moves. Preserve every file and never overwrite: on any collision,
   pick a different stem first.
4. Write the consolidated report to `<name>/<name>__final.md`: merge the strongest findings
   from every report above and your own research, resolve conflicts, cut duplication,
   and add missing critical context without unnecessary length.

   Do not create `<name>/<name>.md`, not even as a placeholder, because the linker
   agent `research.9w.linker` publishes it from your report.

5. After the write succeeds, register the consolidated report as a durable snapshot so
   the linker agent, `research.9w.linker`, can find it:

   sase artifact create -p "<absolute-report-path>" -l "research:<repo-relative-report-path>"

   Use the consolidated report's actual absolute path and its path relative to the
   research repo root, for example `research:202609/<name>/<name>__final.md`. Register
   only the consolidated report, and do not pass `--move`. If registration fails,
   report that failure; do not report the task as fully complete.

Final layout:

```text
<month-dir>/<name>/
├── <name>__cdx.md
├── <name>__cld.md
├── <name>__grk.md
├── <name>__gem.md
└── <name>__final.md
```

### Assistant

### Consolidated Verdict: SASE vs. Paperclip and Closer Peers

All four swarm reports (`cdx`, `cld`, `grk`, `gem`) have been audited, reconciled through direct repository inspection, organized under [`202612/sase_vs_paperclip_and_peer_orchestrators/`](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/sase/repos/research/202612/sase_vs_paperclip_and_peer_orchestrators), synthesized into [`sase_vs_paperclip_and_peer_orchestrators__final.md`](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/sase/repos/research/202612/sase_vs_paperclip_and_peer_orchestrators/sase_vs_paperclip_and_peer_orchestrators__final.md), and registered as durable snapshot `file:explicit:031ecfc7f6179a7ac983dd97` ([stored snapshot](file:///home/bryan/.sase/artifacts/agents/gh_sase-org__sase/20261220111948/sase_vs_paperclip_and_peer_orchestrators__final-8a94afffda43.md)) with label `research:202612/sase_vs_paperclip_and_peer_orchestrators/sase_vs_paperclip_and_peer_orchestrators__final.md`.

---

### 1. How similar is SASE to Paperclip? — **6.0 / 10**

- **Shared control-plane mechanics (`7.0 / 10`):** Both are vendor-neutral orchestrators over existing coding-agent CLIs (Paperclip wraps 5 of SASE's 7 CLIs — Claude Code, Codex, OpenCode, Grok Build, and Antigravity — plus Gemini, Cursor, Pi, Hermes, and OpenClaw), run bounded single-wake turns (heartbeats vs. single-turn runs), schedule cron/event routines, enforce non-blocking human review gates, monitor stopped subtrees via watchdogs, and verify deliverables. Enabling Paperclip's opt-in per-issue git worktrees (`enableIsolatedWorkspaces`) raises coding similarity to **`6.5 / 10`**.
- **Divergent product & landing model (`3.0 / 10`):** Paperclip is a web-and-Postgres "Corporate OS" for org charts of persistent AI "employees" with dollar budgets (*"Manage business goals, not pull requests"*). By default, agents share a checkout (`enableIsolatedWorkspaces` and `enableIsolatedWorkspacesByDefault` both default `false` in `feature-catalog.ts`; `paperclipai worktree` is for Paperclip's own dev-server instances), standard agents run `git` and `gh` directly (only the `low_trust_review` preset gained a controller-mediated `propose_pull_request` Draft-PR tool in commit `20289787cb` on 2026-12-19), and Paperclip explicitly refuses prompt/workflow DSLs (*"Not a prompt manager"*). SASE is one developer's keyboard TUI and git-native workbench where `#macros`/`%directives` compose turns and host finalizers own multi-repo commits.

---

### 2. Projects More Similar to SASE Than Paperclip (1–10 Leaderboard)

Across 32 evaluated repositories and tools, **18 software-engineering orchestrators score higher than Paperclip (`6.5–8.5 / 10`)**:

| Score | Project(s) | Why It Ranks Here vs. SASE |
|---:|---|---|
| **8.5** | **Gas City** (`gastownhall/gascity`) | Closest work-model peer: shared **Beads** lineage, v2 TOML **Formulas** (bead DAGs), scheduled **Orders** (`AXE` analog), **Packs**, multi-CLI Rigs, and Gastown **Refinery** verified merge queue. Lacks a Textual TUI, `#macros`, and host-owned worker commits; requires Dolt by default. |
| **8.5** | **Kraft** (`itsOmidKarami/kraft`) | Closest gated SDLC runner (lead source audit confirmed a Textual 8 TUI `kraft console`, `remote/` multi-machine workers, cron triggers, and `takeover.py` session hijack alongside YAML chains and `reviewed_head.py` exact-tip pinning). Uses SQLite rather than git-native Beads/Goals/Patches and lacks `#macros` and memory webs. |
| **8.0** | **Atlas ADE** (`The-Anthropocene/atlas-ade`, renamed from `ade`) | Closest philosophical twin: Python/`uv`, `ade cockpit` TUI, 5/7 SASE CLIs, driver-owned commits + single locked runway, `ade-records` git-plumbing branch, immutable path/standing Rulings, and non-blocking deadline questions. Deliberately omits a scheduler, notifications, and task DAGs (20k-LOC cap; 27 ★). |
| **8.0** | **Ordewell** (`ordewell/ordewell`) | Editable task DAGs across 6/7 SASE CLIs in TUI/Desktop/VS Code/CLI; core `WorktreeIsolation` owns all multi-repo Git commits on attempt-bound evidence verdicts, with quota-limit cross-runner carry-over. Run-scoped `.ordewell/` JSON state; no scheduler or memory web. |
| **8.0** | **Gas Town** (`gastownhall/gastown`) | Original Beads + worktrees + `gt feed` TUI + Witness/Deacon watchdogs + Refinery merge queue (~19.2k ★); now recommended as a Gas City pack. |
| **7.5** | **Orchestrator.inc** (`OrchestratorInc/agent-orchestrator`) · **Bernstein** (`sipyourdrink-ltd/bernstein`) · **Software Factory** (`agentrail-co/software-factory`) · **MAIster** (`maister-dev/maister`) | **Orchestrator.inc** (~16k ★) is the largest active peer above Paperclip and supports **all 7 SASE CLIs** with automated PR/CI/conflict repair loops (Desktop Kanban, no TUI/Beads). **Bernstein** leads on offline ED25519/FIDO2 receipts and `ArtifactSpec` non-code deliverables (`bernstein live` TUI). **Software Factory** leads on zero-credential sandboxes and `--network=none` base-commit gates. **MAIster** has the highest raw mechanics (`9.2`) inside a Next.js/Postgres team app. |
| **7.0** | **YYLO** (`yylo-dev/yylo`) · **Rove** (`Sma1lboy/rove`) · **Shep** (`shep-ai/shep`) · **Orca** (`stablyai/orca`) · **AWS CAO** (`awslabs/cli-agent-orchestrator`) · **Overstory** (`jayminwest/overstory`, archived) | **YYLO** adds inline `##slug` hydration from a git-native Ledger; **Rove** pairs a TUI-first multi-surface ADE with quota handoff, Routines, SSH hosts, and Mods; **Shep** ships `shep tui`, worktrees, `--parent` dependencies, and CI repair; **Orca** (~198k ★, web-verified) covers personal multi-repo worktrees and gates in a GUI; **AWS CAO** pairs `cao-tui`, 6/7 SASE CLIs, review panels, and 5-scope memory without default worktrees. |
| **6.5** | **NEEDLE** · **AI DevKit** · **Archon** · **Maestro** · **Contrabass** · **Crewplane** | Specialized single-pillar neighbors: atomic Rust bead state machine (**NEEDLE**), 18-CLI TUI + Telegram memory layer (**AI DevKit**), YAML DAG + `@alias` engine (**Archon**), fresh-session-per-task desktop runner (**Maestro**), Bubble Tea Symphony TUI (**Contrabass**), and Markdown DAG runner (**Crewplane**). |
| **6.0** | **Paperclip** *(benchmark)* · **Rudder** · **House Party Protocol** · **Agent Deck** · **Agent of Empires** · **Claude Code (native)** | Company boards (**Paperclip**, **Rudder**), TUI session multiplexers without engineering ledgers (**Agent Deck**, **Agent of Empires**), stdlib verification councils (**House Party Protocol**), and single-vendor native orchestration (**Claude Code**). |
| **4.5–5.5** | **Multica (`5.5`)** · **OpenAI Symphony (`5.5`)** · **Emdash / Ivy Tendril / Conductor / Paseo / T3 Code (`5.5`)** · **Vibe Kanban (`5.0`, sunsetting)** · **Claude Squad (`4.5`)** | Team Kanban boards, tracker polling specs, visual worktree GUIs, and baseline tmux/worktree multiplexers. *(Non-peer layers: **Ruflo** and standalone **Beads** at `4.0`; agent frameworks like **LangGraph/CrewAI** and single agents like **OpenHands/OpenClaw** at `2.0–3.0`.)* |

**Why nothing scores 9 or 10:** No external project combines SASE's inline `#macro`/`%directive` prompt algebra and `@xlarge`→`@xsmall` effort ladder, declarative multi-repo `/sase_final` host commits with prepared monitor completion, four-tier git-native `Goal → Plan → Bead → Patch/Stitch` records, audited Core/Reference/Web Markdown memory, and a solo-developer Textual TUI + Rust `sase-core` + `AXE` scheduler.

---

### Registered Layout & Artifacts

- **Consolidated report:** [`sase_vs_paperclip_and_peer_orchestrators__final.md`](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/sase/repos/research/202612/sase_vs_paperclip_and_peer_orchestrators/sase_vs_paperclip_and_peer_orchestrators__final.md) (`file:explicit:031ecfc7f6179a7ac983dd97`)
- **Moved swarm reports:** [`__cdx.md`](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/sase/repos/research/202612/sase_vs_paperclip_and_peer_orchestrators/sase_vs_paperclip_and_peer_orchestrators__cdx.md), [`__cld.md`](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/sase/repos/research/202612/sase_vs_paperclip_and_peer_orchestrators/sase_vs_paperclip_and_peer_orchestrators__cld.md), [`__grk.md`](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/sase/repos/research/202612/sase_vs_paperclip_and_peer_orchestrators/sase_vs_paperclip_and_peer_orchestrators__grk.md), [`__gem.md`](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/sase/repos/research/202612/sase_vs_paperclip_and_peer_orchestrators/sase_vs_paperclip_and_peer_orchestrators__gem.md)

---

%macros_enabled:true
# New Query

 Can you now help me do some research with the goal of
determining which of these projects is the most mature? Give each a maturity rating
between 1 and 10. Note that by maturity I mean feature completeness when it comes to
features that you determine are critical for software factories.

Make sure your report is concise, easy to understand, and contains great visuals.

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

I'm setting up a maturity rubric for the 31 peer projects from the last report, then sending out parallel feature audits. First I'm checking how to open external repos.

Almost done scoring SASE: it lands around 9 on the same rubric. I'm checking one last resilience detail, then pulling fresh GitHub star counts so the readiness signal is consistent.

The scores are settled. Gas City leads at 9.5, followed by a four-way tie at 9.25. I'm drawing the charts now: a ranked bar, a feature heatmap, and maturity against adoption.

The charts render cleanly. Next is the Mermaid rubric figure, rendered and measured with the skill's PDF recipe.

The rubric figure fits at 82%, above the 75% floor. Now I'm writing the report itself.

The report is written and registered as `file:explicit:8c7e9704fa19de025e99af1e`. Finishing the turn now.

## Most mature software factory: **Gas City, 9.5 / 10**

I rated 32 projects from the last survey against 10 features a software factory needs. Each feature scores 0–1, so the total is out of 10. Code that's opt-in, experimental, or enforced only by a prompt got at most half credit. Four parallel audits read each project's source and docs, then I evened out where they had scored differently.

| Rank | Project | Maturity | Readiness |
|---:|---|---:|---|
| 1 | **Gas City** | **9.5** | v1.5.3 · 1.7k ★ · active |
| T2 | Gas Town | 9.25 | 19.2k ★, the most used of the leaders |
| T2 | Kraft | 9.25 | 16 ★ · young |
| T2 | Bernstein | 9.25 | 1.2k ★ · beta, one maintainer |
| T2 | MAIster | 9.25 | 11 ★ · no tagged release |
| — | *SASE (reference, not ranked)* | *9.0* | — |
| T6 | Archon, Shep | 8.25 | |
| 8 | Claude Code (built-in features) | 8.0 | |
| T9 | Paperclip, Rove | 7.75 | |
| | … down to Claude Squad | 3.25 | |

- **Why Gas City wins:** it gets full marks on 8 of the 10 features. Gaps under 0.5 points are within the scoring noise, so release history and real-world use are what separate it from the four tied at 9.25.
- **Popular doesn't mean complete:** Paperclip (123k ★), Multica, Orchestrator.inc and Orca all score 6.75–7.75. They mostly lack automated merging, enforced checks, or default isolation.
- **Weakest features across the field:**
  - Getting code merged: only 5 projects automate both merging and fixing failed CI.
  - Automatic triggers: 6 projects have none at all.
  - Isolation: only 2 projects isolate each task by default with a sandbox or permission boundary.
- **SASE at 9.0:** it gets full marks on planning, orchestration, agent breadth, human approvals, triggers and observability. It loses a quarter point on each of four:
  - no sandbox
  - tests aren't enforced before landing
  - no merge queue or CI-repair loop
  - no watchdog for hung agents

  I scored SASE myself from its docs, so treat that one as a self-assessment.

**Corrections during calibration:**
- One audit reported Ordewell as 8.25, but its feature scores add up to 7.25.
- Gas City and Kraft dropped a quarter point on isolation because their sandboxes are off by default.
- Agent of Empires dropped a quarter point because its worktrees are opt-in.

This is a reading of code and docs, not live runs, and stars are only a rough stand-in for real-world use.

**Visuals in the report:** a ranked bar chart, a project-by-feature heatmap, a chart of maturity against GitHub stars, and a Mermaid diagram of the rubric. I looked at each rendered image; the diagram fits the PDF page at 82%.

The report is registered as `file:explicit:8c7e9704fa19de025e99af1e` under the label `research:202612/software_factory_maturity/software_factory_maturity.md`. The research repo commit happens automatically after this turn ends.

Files are in `202612/software_factory_maturity/`:
- software_factory_maturity.md
- software_factory_maturity_ranking.png
- software_factory_maturity_heatmap.png
- software_factory_maturity_vs_adoption.png
