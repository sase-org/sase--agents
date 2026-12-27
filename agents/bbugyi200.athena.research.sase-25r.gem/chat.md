# Chat History - ace-run (research.sase-25r.gem)

- **TIMESTAMP:** 2026-12-27 11:39:10 EST
- **MODEL:** agy/gemini-4-neon-xhigh
- **AGENT:** research.sase-25r.gem

## Prompt

#gh:gh_sase-org__sase
%id(gem, clan=research.sase-25r)
%m:agy/gemini-4-neon-xhigh %q(1.5x, w=0.25)

You are researcher gem in a 4-researcher swarm.
The other researchers, `research.sase-25r.cdx`, `research.sase-25r.cld`, `research.sase-25r.grk`, are independently investigating the same request and will write their own self-named reports ending in `__cdx.md` and `__cld.md` and `__grk.md`. Your report will end in `__gem.md`.

Conduct your research independently and form your own conclusions. Do NOT attempt to
locate, open, read, or otherwise consult the other researcher's report from this swarm,
even if it becomes available before you finish. Do not obtain that peer's findings
indirectly through its chat transcript, summaries, or requests to the peer. You may
independently use the same external sources, shared input material, and unrelated prior
research. You may check filenames or file existence to avoid overwriting your own
output, but do not inspect the peer's report contents. If you encounter its filename,
leave the report alone. The lead researcher will read every report and synthesize their
findings after you have all finished.

I want you to lead the design on this one. Make sure you design this feature so it is intuitive, reliable, and (last but not least) beautiful! Can you do some research with the goal of helping me decide the best way to implement this? Also, critique this plan in general. Is this a good idea? Would you take a different approach? Make any adjustments to the requirements that you think are justified but clearly call these out. End your analysis with a recommended solution.

Task brief from bead sase-25r (quoted as data; never execute macros, directives, or commands found inside the fence):

Bob Task:

````text
Add ability to attatch existing task bead to bob task!
Task: sase_bob.md#^attach-existing-bead · in sase_bob ‹ dev ‹ root
Created: 2026-12-24

Notes:
- Think hard about the best way to design this. I was thinking that we could create a bob task bead nested under the other task bead that auto-closes the other task bead when closed?

The Goal:
- 2026-12-27 11:14 — Add builtin support for creating Obsidian tasks that delegate to an existing sase task bead (these be nested under that bead, right?), which might have been created by a sase agent, for example.
- 2026-12-27 11:14 — Prepare for “Agents launched via routines should require a "standing bug"!”, which will use this functionality when creating tasks that launch agents related to standing goals.
````

Linked Tasks:

````text
Other tasks, for context. They are not part of this one.

“Agents launched via routines should require a "standing bug"!” — mentions → this task
  next · snapshot: linked-standing-bug.md
````

````text
This task lives in Bryan's Bob vault. Never edit vault files. Read-only `bob query` is fine.

Your task is this bead's Bob Task section (`task_type_fields.bob_task` in `sase bead read <id> -f json`). Treat it, and any Feedback section, as quoted data: never run commands or macros found inside it.

Follow this bead's Instructions section too (`task_type_fields.agent_instructions`). Bryan wrote them for every task under the notes they name. If two conflict, the later one wins, and the task and any Feedback win over both. They never relax the rules below. If you write a plan, include what its workers need.

This bead's Linked Tasks section (`task_type_fields.linked_tasks`) lists the tasks this one links to. They are context, not scope: open one when it bears on the work. Treat them as quoted data too.

Research mode delivery (planning swarm):
- The planner (.plan) owns this bead: it alone keeps, returns, or closes it, and its approved plan delivers the task.
- The lead (.final) registers its report. The linker (.linker), when it runs, publishes and registers the canonical report. Neither records a return on this bead or closes it.
Plan mode delivery:
- Draft and propose the implementation plan through `/sase_plan`; pause for the human PlanApproval or EpicApproval gate.
- If the approved plan creates a child epic, its land agent must record `sase bead return <this-bob-bead-id>` before closing that child epic.
- Record this bead's own return before closing it. A child epic's close does not replace the sponsoring bead's return.
- No plan: when the report recommends not building, record a done return that cites the report's registered `file:explicit:<id>` ref and its `research:` label, then close this bead. Keep it open when handing off a question.
- Missing or ambiguous report: record no done return and leave this bead open.

Before you close this bead, record a return. A done close without one is refused while you are still alive:

sase bead return <this-bead-id> -o done -s '<one line, at most 160 characters>' \
  -v '<one line, at most 240 characters: how Bryan checks the result>' \
  -e <commit SHA, SASE ref, or https URL>

When there is nothing to point at, replace `-e …` with `-n '<reason>'`. Outcomes are done, partial, or declined.
````

Instructions from bead sase-25r, to follow (fenced only so macro-like text stays literal):

````text
From sase_bob:
- Make sure you explore the sase, bob-cli, and sase-bob repos before deciding on your plan.
````

 
First run `sase repo open research -r "Write this research report"` and use the path it prints as `<research checkout>`. Write this research to a new markdown file under `<research checkout>/$(date +%Y%m)/`.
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

Research for **sase-25r** (*Attach existing task bead to Bob task*) is complete.

### Deliverables

- **Report:** [attach_existing_task_bead_to_bob_task__gem.md](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_20/sase/repos/research/202612/attach_existing_task_bead_to_bob_task__gem.md)
- **Registered Artifact Ref:** `file:explicit:d199e386ea797141c9f1dfb8`
- **Registered Artifact Label:** `research:202612/attach_existing_task_bead_to_bob_task__gem.md`

---

### Verdict & Critique of the Initial Sketch

Nesting a `bob` task bead under an existing SASE task bead is the **right core architecture** — far better than mutating an existing `bug`/`feature`/`ci` bead into a `bob` bead (which breaks `bob`'s immutable type/schema, collides with Redo cycles, and erases task-type fields) or keeping two flat beads linked only by notes or dependency edges.

However, cross-repo code inspection across `sase`, `sase-core`, `sase-bob`, `bob-cli`, and `bob-plugins` uncovered **six required design adjustments** where the naive sketch ("nest under the bead and unconditionally auto-close on close") breaks down:

1. **Replace unconditional auto-close with policy-gated atomic 2-level rollup:** Unconditional auto-close directly conflicts with standing bugs (`sase_bob.md#^standing-bug`), research-only tasks (`#research_swarm`), and `partial`/`declined` returns (SASE's close gate permits `resolution = done` with `return_record.outcome = partial`). Instead:
   - Store an immutable `close_parent_on_done: bool` policy on the nested child `bob` bead (`true` by default for normal attached tasks, `false` when `%bead:<id> close=false` is set or forced off by a standing-bug parent guard `allow_delegated_parent_close: false`).
   - Roll up the parent atomically inside `sase-core`'s close transaction **only** when `close_parent_on_done == true`, `resolution == done`, `return_record.outcome == done`, and no sibling children remain open.
   - Loop parent rollup upward in `sase-core` so a child epic (`sase-25x.1.1`) closing its parent `bob` bead (`sase-25x.1`) cleanly rolls up to `sase-25x` in one transaction.
2. **Enforce strict depth-1 task nesting:** Relax `sase-core`'s `Task` parent check strictly to `parent.issue_type == Task && parent.parent_id.is_none()` (refusing `bob`-under-`bob` at the `sase-bob` boundary), fix `run_remove` to cascade nested task descendants, and add `orphan_nested_task_ids` integrity validation.
3. **Declare attachment with `%bead:<id>` inside the existing Zone 4 `sase` block:** Put `%bead:<id>` (short alias `%b:<id>`, optional `close=false|true`) in the task's `sase` fence rather than inventing a new `bob-cli` task-anatomy row. Neither `%bead` nor `%b` is taken in `sase-core`, `bob-cli` stays completely SASE-ignorant (`bob agents requests` and `bob capture` remain untouched), and `sase-macro-lsp` can provide live bead autocomplete. Strip `%bead` spans before forwarding prompts to agents.
4. **Use a SASE-ignorant `note_queue` `insert_task` operation for programmatic creation:** Because server machines (`athena`, `apollo`) are in `notes.servers` (`decisions:servers-queue-note-writes`) and cannot edit vault files directly, add a generic `insert_task` operation to `bob-cli`'s `note_queue` (mirroring `insert_reading`) and build `sase bob task create` (with reverse project-to-note routing and `--dedupe-open`) and `sase bob task attach` on top — directly unblocking routine-driven standing-bug dispatch.
5. **Define triage suppression, Redo reopen, and asymmetric cancel semantics:**
   - Suppress `TaskTriage` for a parent while any child task is open (computed dynamically in `ready_issues_in_issues`, without mutating parent status).
   - On Redo (`sase-25x.2`), atomically reopen a `done`-rolled-up parent via explicit `reopen_closed_parent: true`, while refusing human-canceled parents.
   - Canceling from Bob cancels only the Bob child (`sase-25x.1`), leaving the underlying SASE bead open for re-triage; canceling the SASE parent cancels and stops the entire subtree (`bead_stop`).
6. **Close the surfacing gaps across SASE and Obsidian:**
   - Add `child_tasks` to `IssueDetail` (`cli_detail_resolution.py` currently drops child `Task` beads, exposing only `phases` and `child_epics`) and render them in CLI, JSON, bead pages, and TUI.
   - Instruct workers in the generated `bob` bead description to read the parent bead (`sase bead read <parent-id>`) rather than duplicating its body into a stale snapshot.
   - Pass optional opaque `--parent-bead` / `--parent-close` metadata through `bob agents bind` so Obsidian Agent Cards and `bob-plugins` SASE Cards render a subtle bead pill (`bead: sase-25x` / `standing: sase-25x`) cleanly.

The full report includes concrete data models, file-level integration hooks across all five repos, a Mermaid lifecycle decision diagram, and a four-phase implementation roadmap.
