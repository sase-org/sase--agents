# Chat History - ace-run (1nm)

- **TIMESTAMP:** 2026-12-17 08:43:28 EST
- **MODEL:** agy/gemini-4-neon-xhigh
- **AGENT:** 1nm

## Prompt

#gh:gh_sase-org__sase Do agents get launched via a gate or by creating a bead (that triggers an agent
launch) when I tag an Obsidian task with `#agent`? See the sase-1yx epic bead for
context. Make sure your report is concise, easy to understand, and contains great
visuals. 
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

**Creating the bead never triggers an agent launch by itself.** When you tag an Obsidian task with `#agent`, `sase-bob` **always drafts an `open` `bob` task bead first** (for identity, deduplication, and the sanitized task snapshot—deliberately never `ready`, so it does not trigger `TaskTriage`), then relies on one host-wide `launch_authority` switch on `athena` that changes once during `sase-1yx`:

- **Today (live on `athena`, Epic 2 · `sase-1yx.5` closed, `authority = gate`):** **Launched via a human `custom` gate (`Launch <bead>?`).** The 60s `bob_dispatch` routine drafts the `open` bead, claims the Obsidian task line (`[[agents/<YYYY>/<bead>|🤖 <bead>]]`), stages the gate (chip: **Needs you**), and waits. Only when you tap **Launch** does the gate's command re-check invariants and run `sase bead work <bead>` via `submit_task_launch_for_project`.
  - *Only fallback:* After 24 h `held` or 2 failed launches, the bridge revokes its authority and moves the `open` bead to `ready`, handing it to ordinary `TaskTriage` (which still raises a human `TaskTriage` gate).
- **After `rollout-3` (built in Epic 3 · `sase-1yx.6`, going live in `sase-1yx.7`, `authority = approved`):** **Launched automatically via a host-local Approved-Launch Grant—no human gate.** Creating the `open` bead still launches nothing (grants are never stored in Git bead fields, and journal writers refuse inside agent runs). Instead, `sase-bob` writes a durable grant to `~/.sase/approved_launch.sqlite` (chip: **Queued**), and SASE's 5-minute `bead_task_triage` tick runs `sase-core`'s Rust admission evaluator (open, unblocked, fresh `bob-tag` report ≤ 10m, 12/NY day, 5/tick, hold at 8 unreviewed) before reserving and calling `sase bead work <bead>`.
- **Current `sase-1yx` status (verified on `athena`, 2026-12-17):** `authority` is still `gate` (`pending_gates: 0`) and the `approved_launch` beta flag is `off`. Epic 3 (`sase-1yx.6.1`) has 11/12 phases closed with only the e2e proof phase (`sase-1yx.6.1.12`) remaining before `rollout-3` (`sase-1yx.7`) runs `sase bob dispatch handoff --apply`.

### Full Research Report & Artifact

- **Report:** [bob_agent_tag_gate_vs_bead_launch.md](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_13/sase/repos/research/202612/bob_agent_tag_gate_vs_bead_launch.md) (includes two PDF-verified Mermaid flowcharts covering the dual launch paths and the `gate → approved` authority handoff, plus a side-by-side comparison table)
- **Registered artifact:** `file:explicit:585c20b14622c829d06a074d` (`research:202612/bob_agent_tag_gate_vs_bead_launch.md`)
