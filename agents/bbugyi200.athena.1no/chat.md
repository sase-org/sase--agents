# Chat History - ace-run (1no)

- **TIMESTAMP:** 2026-12-17 09:38:23 EST
- **MODEL:** agy/gemini-4-neon-xhigh
- **AGENT:** 1no

## Prompt

#gh:gh_sase-org__sase Tell me more about the "Agent dash". See the bob_loop_epic5_delight.md file in the
research sidecar repo for context. Make sure your report is concise, easy to understand,
and contains great visuals. 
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
fully complete. %m:gemini-4-neon-xhigh %q(1.5x,w=0.3)

## Response

I wrote and registered the research report on the **Agents dash** ("Agent dash"):

- **Report:** [bob_loop_agents_dash.md](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_12/sase/repos/research/202612/bob_loop_agents_dash.md)
- **Registered snapshot:** `file:explicit:6c91e774486568feb2f3a323` (`research:202612/bob_loop_agents_dash.md`)

### Key Takeaways

- **What it is:** A read-only, attention-ordered Obsidian dashboard for all active Bob → SASE delegations—scheduled to build in **Epic 4 · Real mix (`sase-1yx.8`)** and turn on only when you approve **Go live 4 (`sase-1yx.9`)**.
- **Strict attention order (5 sections + calm zero state):**
  1. **Needs you** (`needs_you`) — pending human gate (plan approval, question, or launch gate)
  2. **Failed** (`failed`) — host or finalizer failure (never disguised as Review)
  3. **Ready to review** (`review`, `review_thin`) — host-attested completion ready for `↵ Accept & close`, `r Request changes`, or `d Drop`
  4. **Held** (`held`) — caps, unknown store visibility, route drift, or unreviewed backpressure (carries the exact fix)
  5. **Running** (`running`, `queued`, `claimed`) — live workers, honest `Checking · seen Nm ago` when no host sighting landed in 3 minutes, and queued runs
  - Settled (`accepted`, `dropped`) and superseded (`next` set) notes stay hidden from active queues; when nothing is active, the dash shows a calm zero state with no badge.
- **One row per delegation (no turn or swarm noise):** Direct (`#agent`), Plan (`#agent_plan`, stepping `Needs you` → `Epic · k/n` → `Review`), Research (`#agent_research`, binding the swarm lead only while the canonical report enters `#ref`), and Redo chains (`next:` hiding superseded generations) each render as **one row**.
- **Zero live polling & strict boundaries:** Athena's 60-second `sase-bob` harvest writes agent notes (`agents/<YYYY>/<bead-id>.md`) exclusively through writer-pinned `bob-cli` verbs; Obsidian renders the Agents dash purely from cached frontmatter, clicking through to the **Agent Card** for actions. Pre-pickup refusals stay inline on their tasks (`⚠️ AGENT: …`), never as a second inbox.
- **How Epic 5 ("Delight", `sase-1yx.10`) builds on it:** Desktop status-bar counts (`🤖 2 · ? 1 · ✓ 3`) jump directly into the Agents dash filtered to that queue (and hide at zero), while clicking a `Needs you` row lets you answer the gate right inside the Agent Card.
- **What `sase-1yx.8` still decides when it plans:** Placement inside `dash.md` vs. a sibling child page (`dash_agents.md` alongside `dash_projects.md`, `dash_references.md`, and `dash_stats.md`), plain Dataview vs. a read-only `bob-ledger-tools` block, and the filtered-queue contract for Epic 5 status-bar clicks.

### Visuals Included in the Report

- **Active & zero-state UI wireframe** (synthetic fixture showing all 5 buckets, calm zero state, and Epic 5 status-bar entry point)
- **Figure 1:** Agent-note frontmatter states → 5 attention-ordered dash sections + excluded states (Mermaid CLI 12.0.0 PDF-verified, `86.2%` fit)
- **Figure 2:** One-row delegation grouping across Direct, Plan, Research, and Redo modes (`86.5%` fit)
- **Figure 3:** Zero-polling data pipeline from SASE host + `sase-bob` + `bob-cli` to Obsidian's cached Agents dash, Status Bar, and Agent Card (`100.0%` fit)
