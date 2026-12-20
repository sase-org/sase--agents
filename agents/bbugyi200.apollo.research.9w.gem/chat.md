# Chat History - ace-run (research.9w.gem)

- **TIMESTAMP:** 2026-12-20 11:41:25 EST
- **MODEL:** agy/gemini-4-neon-xhigh
- **AGENT:** research.9w.gem
- **PROMPT:** `~/.sase/multi_prompts/202612/gh_sase_org__sase-multiprompt-261220_111942.md`

## Prompt

%id(gem, clan=research.9w)
%m:agy/gemini-4-neon-xhigh %q(1.5x, w=0.25)
#gh:gh_sase-org__sase 
You are researcher gem in a 4-researcher swarm.
The other researchers, `research.9w.cdx`, `research.9w.cld`, `research.9w.grk`, are independently investigating the same request and will write their own self-named reports ending in `__cdx.md` and `__cld.md` and `__grk.md`. Your report will end in `__gem.md`.

Conduct your research independently and form your own conclusions. Do NOT attempt to
locate, open, read, or otherwise consult the other researcher's report from this swarm,
even if it becomes available before you finish. Do not obtain that peer's findings
indirectly through its chat transcript, summaries, or requests to the peer. You may
independently use the same external sources, shared input material, and unrelated prior
research. You may check filenames or file existence to avoid overwriting your own
output, but do not inspect the peer's report contents. If you encounter its filename,
leave the report alone. The lead researcher will read every report and synthesize their
findings after you have all finished.

Can you do some research with the goal of helping me determine how similar sase is to
paperclip? Also, can you find any other tools / GitHub projects that are even more
similar to sase? Give paperclip and every other similar project you think is worth
flagging a similarity score between 1-10. 
First run `sase repo open research -r "Write this research report"` and use the path it prints as `<research checkout>`. Write this research to a new markdown file under `<research checkout>/202612/`.
Choose a descriptive filename stem yourself, but the filename MUST end with the
`__gem` suffix, i.e. `<stem>__gem.md` (double underscore before the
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

I completed the independent research comparing **SASE** to **Paperclip** and the broader late-2026 coding-agent orchestration ecosystem, auditing 25 external GitHub repositories locally via `sase repo open` plus 2 additional projects via current documentation.

### Report & Registered Artifact

- **Research report:** [sase_vs_paperclip_and_similar_orchestrators__gem.md](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_13/sase/repos/research/202612/sase_vs_paperclip_and_similar_orchestrators__gem.md)
- **Artifact label:** `research:202612/sase_vs_paperclip_and_similar_orchestrators__gem.md`
- **Artifact ID / ref:** `explicit:94f3482dc872ea7a315f3a5a` (`file:explicit:94f3482dc872ea7a315f3a5a`)
- **Stored snapshot path:** [sase_vs_paperclip_and_similar_orchestrators__gem-d623c45b205f.md](file:///home/bryan/.sase/artifacts/agents/gh_sase-org__sase/20261220111947/sase_vs_paperclip_and_similar_orchestrators__gem-d623c45b205f.md)

---

### Headline Findings

#### 1. SASE vs. Paperclip (`paperclipai/paperclip`) — **6.0 / 10**
- **High control-plane convergence (~7.5 / 10):** By December 2026 (~123k ★, 10,444 commits), Paperclip has grown far beyond a thin org-chart wrapper — shipping a Rust runner (`paperclip-runner`), 12+ CLI adapters (including Claude Code, Codex, OpenCode, Gemini CLI, Grok Build, and Google Antigravity), git worktree tooling, Goals, Deep Planning with plan approvals, Task Watchdogs, Issue Monitors, Scheduled Routines, MCP Tool Gateway, and SHA-256-verified Artifacts (`register_deliverable`).
- **Sharp product & UX divergence (~3.0 / 10):** Paperclip is a Node.js + PostgreSQL + React web **Corporate OS for autonomous AI companies** (*"Manage business goals, not pull requests"*, org charts, employee hiring, monthly dollar budgets, multi-tenant SaaS connectors, Agent Chat, general business work). SASE is a **solo-developer, TUI/CLI/git-native software-engineering workbench** built around ephemeral numbered clones, Beads/Goals/Patches/Stitches, single-turn host-owned commit finalizers (`sase final submit`), `ToolRun` verdict receipts, Mentor code reviews, parameterized `#macro`/`%directive` workflows, and tiered audited Markdown memory.

#### 2. Projects Scoring Higher Than Paperclip (6.5–8.5 / 10)

| Score | Project | Repo | Why It Is Closer to SASE |
|---:|---|---|---|
| **8.5 / 10** | **Gas City** *(+ Gas Town: **8.0**)* | `gastownhall/gascity` *(+ `gastownhall/gastown`)* | Direct shared **Beads** lineage (`gastownhall/beads`), multi-CLI coding agents, multi-project Rigs, DAG workflow **Formulas**, scheduled **Orders** (AXE analog), convergence/review gates, composable Packs, CLI-first software-factory model. |
| **8.0 / 10** | **Atlas ADE** *(niche/early)* | `The-Anthropocene/ade` | Closest philosophical twin: Python/`uv` CLI + `ade cockpit` TUI, 5/7 exact SASE CLIs (incl. `agy`/Grok), deterministic host-owned `lane→build→review→test→land` loop, non-blocking questions, git-branch append-only records, immutable Rulings (`decisions` analog), opposite-engine review (deliberately omits a scheduler/daemon). |
| **7.5 / 10** | **Software Factory** | `agentrail-co/software-factory` | Closest on security & host-owned landing: zero-credential sandboxes, offline `--network=none` base-commit verifier gates, exact-SHA human approval, isolated Effector landing, YAML `fanout`/`gate`/`approval` workflows, path-scoped context records. |
| **7.5 / 10** | **Orchestrator.inc** *(ex-Composio)* | `OrchestratorInc/agent-orchestrator` | Largest active project above Paperclip (~16k ★): supports **all 7** SASE CLIs (40+ total), worktrees, automated PR reviewer, automatic CI/review feedback loops, remote Linux SSH hosts, mobile approvals, `ao` CLI + Desktop Kanban. |
| **7.5 / 10** | **MAIster** *(niche/early)* | `maister-dev/maister` | Host-owned worktrees & Git publication, multi-host supervisors, ACP harnesses (incl. `agy`), version-pinned Flow packages with gates/rework/consensus, persistent Markdown memory, typed artifact evidence, cron/webhook triggers. |
| **7.5 / 10** | **Kraft** *(niche/early)* | `itsOmidKarami/kraft` | Python/`uv`/POSIX, multi-CLI (incl. `agy`), non-skippable spec→plan→build→verify→MR YAML chains, non-bypassable human gates (refuses agent self-approval), separate verifier & reviewer nodes. |
| **7.5 / 10** | **Overstory** *(archived → Warren: **6.5**)* | `jayminwest/overstory` *(→ `jayminwest/warren`)* | Historical TUI + Beads/Seeds + Canopy prompts + Mulch memory + 11 CLI adapters + FIFO merge queue + 3-tier watchdog (archived May 2026). |
| **7.0 / 10** | **YYLO** | `yylo-dev/yylo` | Pi/`agy`/Claude/Codex BYO sub, model shortcuts, Git-native Ledger (`##slug` prompt hydration for tasks/wikis/artifacts), receipt-backed YAML loops, lease-token worktrees & deterministic Git merge landing. |
| **7.0 / 10** | **Rove** | `Sma1lboy/rove` | TUI-first multi-surface ADE, 20+ CLIs + quota-limit cross-engine handoff, worktrees, Kanban mod, scheduled/CI Routines, SSH remote machines, extensible Mods. |
| **6.5 / 10** | **NEEDLE**, **Maestro**, **Contrabass**, **AI DevKit**, **Crewplane** | `jedarden/NEEDLE`, `RunMaestro/Maestro`, `junhoyeo/contrabass`, `codeaholicguy/ai-devkit`, `crewplaneai/crewplane` | Strong overlap on specific slices: deterministic headless bead state machines (`NEEDLE`), fresh-session-per-task spec Auto Run (`Maestro`), TUI Symphony (`Contrabass`), unified multi-CLI + SQLite memory + SDLC skills (`AI DevKit`), and Markdown multi-agent DAG workflows with disk receipts (`Crewplane`). |

#### 3. Notable Benchmarks Scoring ≤ Paperclip (4.5–6.0 / 10)
- **6.0 / 10:** `paperclipai/paperclip`, `agent-of-empires/agent-of-empires` (`aoe`), `asheshgoplani/agent-deck`, `Undertone0809/rudder` (Paperclip fork)
- **5.5 / 10:** `openai/symphony`, `multica-ai/multica`, `generalaction/emdash`, `Ivy-Interactive/Ivy-Tendril`
- **5.0 / 10:** `BloopAI/vibe-kanban` *(officially sunsetting)*
- **4.5 / 10:** `smtg-ai/claude-squad`

Full dimension-by-dimension rubrics, a 10-dimension heatmap, detailed profiles, and SASE's unmatched differentiators are in [sase_vs_paperclip_and_similar_orchestrators__gem.md](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_13/sase/repos/research/202612/sase_vs_paperclip_and_similar_orchestrators__gem.md).
