# Chat History - ace-run (research.9p.gem)

- **TIMESTAMP:** 2026-12-18 13:04:53 EST
- **MODEL:** agy/gemini-4-neon-xhigh
- **AGENT:** research.9p.gem
- **PROMPT:** `~/.sase/multi_prompts/202612/gh_sase_org__sase-multiprompt-261218_124919.md`

## Prompt

%id(gem, clan=research.9p)
%m:agy/gemini-4-neon-xhigh %q(1.5x, w=0.25)
#gh:gh_sase-org__sase 
You are researcher gem in a 3-researcher swarm.
The other researchers, `research.9p.cdx`, `research.9p.grk`, are independently investigating the same request and will write their own self-named reports ending in `__cdx.md` and `__grk.md`. Your report will end in `__gem.md`.

Conduct your research independently and form your own conclusions. Do NOT attempt to
locate, open, read, or otherwise consult the other researcher's report from this swarm,
even if it becomes available before you finish. Do not obtain that peer's findings
indirectly through its chat transcript, summaries, or requests to the peer. You may
independently use the same external sources, shared input material, and unrelated prior
research. You may check filenames or file existence to avoid overwriting your own
output, but do not inspect the peer's report contents. If you encounter its filename,
leave the report alone. The lead researcher will read every report and synthesize their
findings after you have all finished.

I want to work the ^bob-task-bead-skill task in the ~/bob/sase.md file.

Can you do some research with the goal of helping me decide the best way to implement
this? Also, critique this plan in general. Is this a good idea? Would you take a
different approach? Make any adjustments to the requirements that you think are
justified but clearly call these out. End your analysis with a recommended solution. 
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

I completed independent research on `^bob-task-bead-skill` across `sase`, `sase-core`, `sase-bob`, `bob-cli`, `bob-plugins`, `sase-research-artifacts`, and `chezmoi`, wrote the report to [bob_task_bead_skill__gem.md](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_12/sase/repos/research/202612/bob_task_bead_skill__gem.md), registered it as a durable snapshot, and submitted the finalizer declaration for `sdd:research`.

### Report & Artifact Registration

- **Report path:** [bob_task_bead_skill__gem.md](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_12/sase/repos/research/202612/bob_task_bead_skill__gem.md)
- **Label:** `research:202612/bob_task_bead_skill__gem.md`
- **Artifact ID / Ref:** `explicit:f8a5ba4ea316eb63db834684` (`file:explicit:f8a5ba4ea316eb63db834684`)
- **Stored snapshot:** [bob_task_bead_skill__gem-d95d5cb23c1a.md](file:///home/bryan/.sase/artifacts/agents/gh_sase-org__sase/20261218124922/bob_task_bead_skill__gem-d95d5cb23c1a.md)

### Key Takeaways

- **Critique:** The underlying goal (giving SASE-launched agents full `sase-1yx` parity with `#agent` / `#agent_plan` / `#agent_research`) is strongly justified—today `#bob(...)` and `sase bob bind` produce degraded `origin: bind` notes that `bob-plugins` keeps view-only and excludes from Agents Dash, with no `bob` bead, no `sase bead return` enforcement, and no `Epic · k/n` tracking. However, making an **agent-invoked `/bob_task_bead` skill the primary mechanism** conflicts with six concrete seams:
  1. Pre-spawn trust/privacy boundaries (`decisions:goals-host-binds`, `decisions:host-owned-completion`, `task(bob)` `agent_creatable: false`, Invariant 8 exposure checks).
  2. Mid-turn identity mismatches (`harvest.py` assumes `agent_name == bead_id` for `direct`/`plan`; `_declaration_context.py` and commit/artifact handlers read only `os.environ["SASE_BEAD_ID"]`, unlike `plan_propose_handler.py` which already falls back to `agent_meta.json["bead_id"]`).
  3. Research-swarm races (parallel researchers reading the same prompt before `.final` runs).
  4. Dispatch-loop hazards (a `CLAIMED` row triggers duplicate launches on the next 60 s tick; unsanitized descriptions trip `TRIP_PRIVACY`; `direct` mode doesn't currently promote to `_map_plan` if an agent escalates to `/sase_plan`).
  5. The multi-machine writer wall (`agents.writer: athena`, athena-local `dispatch.sqlite`, and host-local `host_completion.lookup` under `decisions:agents-sync-publish-only`).
  6. Mechanism proliferation (creating a third binding path while leaving `#bob(...)` on Epic 1's `origin: bind`).
- **Recommended Solution (Option D):** Build **one unified host-side claim engine** (`sase bob claim` in `sase-bob`, backed by Ledger v7's `worker_agent` column entering directly at `LAUNCHED`, plus `direct → plan` child-epic promotion in `harvest.py`) and a small **`sase`** fallback so `/sase_final`, `stitch`, and `artifact` read `agent_meta.json["bead_id"]` when `SASE_BEAD_ID` is unset. Expose it through two surfaces:
  1. **Primary (deterministic, host-owned):** Upgrade `#bob(...)` from `origin: bind` to this full `bob`-bead + `origin: dispatch` path on the writer host (`athena`), with graceful `origin: bind` fallback on non-writer hosts (`apollo`, `kellys_mbp`) until a v2 gateway proxy lands.
  2. **Fallback (strictly bounded):** Ship `/bob_task_bead` from the **`sase-bob` plugin** (`src/bob_sase/skills/bob_task_bead.md` via `sase_macros`), restricted strictly to unbound root agents whose prompt **explicitly targets** a specific Obsidian task, invoking `sase bob claim`.
- **Zero changes needed in `bob-cli`, `bob-plugins`, or `sase-core` for v1:** `bob agents bind --state claimed --origin dispatch` already works on untagged tasks, `sase-core` already enforces `close_requires_return` and `close_on_delegated_child`, and `bob-plugins` lights up Agent Chips, Agent Card actions, and Agents Dash automatically on `origin: dispatch` notes.
