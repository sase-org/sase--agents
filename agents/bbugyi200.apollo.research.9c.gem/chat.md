# Chat History - ace-run (research.9c.gem)

- **TIMESTAMP:** 2026-12-14 19:28:16 EST
- **MODEL:** agy/gemini-4-neon-xhigh
- **AGENT:** research.9c.gem
- **PROMPT:** `~/.sase/multi_prompts/202612/gh_sase_org__sase-multiprompt-261214_190647.md`

## Prompt

%id(gem, clan=research.9c)
%m:agy/gemini-4-neon-xhigh %q(1.5x, w=0.25)
#gh:gh_sase-org__sase 
You are researcher gem in a 5-researcher swarm.
The other researchers, `research.9c.cdx`, `research.9c.cld`, `research.9c.grk`, `research.9c.mus`, are independently investigating the same request and will write their own self-named reports ending in `__cdx.md` and `__cld.md` and `__grk.md` and `__mus.md`. Your report will end in `__gem.md`.

Conduct your research independently and form your own conclusions. Do NOT attempt to
locate, open, read, or otherwise consult the other researcher's report from this swarm,
even if it becomes available before you finish. Do not obtain that peer's findings
indirectly through its chat transcript, summaries, or requests to the peer. You may
independently use the same external sources, shared input material, and unrelated prior
research. You may check filenames or file existence to avoid overwriting your own
output, but do not inspect the peer's report contents. If you encounter its filename,
leave the report alone. The lead researcher will read every report and synthesize their
findings after you have all finished.

I have been seriously considering creatinga one or more new repos (bobs-org/bob-sase?)
to integrate my bob-cli project's Obsidian tasks with sase, so it easier / automatic for
me to launch agents for simpler tasks.

- The idea would be that certain types of tasks (tasks with a `#sase` tag?) result in a
  new task bead being created (using existing bug mirroring infrastructure?) which, in
  turn, triggers a sase agent to auto-launch (I think we'll need to figure out how to
  make this work generically too--i.e. how to update/create a task bead that triggers an
  auto-launch of a sase agent).
- It should be immediately clear from looking at the bob task which sase agent picked up
  the work when this happens.
- We should then require that agents store some kind of evidence to that bead which
  triggers a link / rendering of that evidence to be added to the corresponding Obsidian
  task.
- Think hard about what should and should not be implemented, but be ambitious about
  scope where you deem additional functionality would be genuinely useful (I use both
  bob and sase heavily).
- I want you to lead the design on this one. Make sure you design this feature so it is intuitive, reliable, and (last but not least) beautiful! 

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

Completed independent research on integrating Bob Obsidian tasks with SASE, registered the durable artifact snapshot, and submitted the SASE finalizer commit declaration for the research repository.

- **Report**: [bob_sase_obsidian_task_integration__gem.md](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_18/sase/repos/research/202612/bob_sase_obsidian_task_integration__gem.md)
- **Registered artifact**: `file:explicit:420d4cf58d9e391bf01f0935` (`research:202612/bob_sase_obsidian_task_integration__gem.md`)
- **Stored snapshot**: [bob_sase_obsidian_task_integration__gem-8dc74c71ca8c.md](file:///home/bryan/.sase/artifacts/agents/gh_sase-org__sase/20261214190653/bob_sase_obsidian_task_integration__gem-8dc74c71ca8c.md)

### Summary of Findings & Recommended Design

**Verdict:** Build the integration. Your Bob areas (`body`, `cash`, `dev`, `job`, `love`, plus `sase`/`bob` under `dev`) map 1:1 to your enabled SASE projects, and `bob gmail` already defines the exact asynchronous delegation pattern this workflow should follow. Six adjustments to the initial sketch make it reliable, conflict-free, and cohesive:

1. **Replace bare `#sase` with dedicated delegation tags and a settle guard**: `#sase` already appears in your vault as a historical project topic tag, and 15-second `bob vault-sync` makes raw-tag polling unsafe mid-edit. Use **`#sase_work`** (auto-launch) and **`#sase_triage`** (triage gate) with a 60s settle window plus an unblocked-only check (`[ ]`/`[*]`/`[/]`), paired with an instant **Delegate to SASE** Obsidian modal for zero-delay dispatch.
2. **Do not extend `external_mirror/issues.py`**: It is VCS-coupled, one-way, `open`-only, and has a latent scheme-normalization bug (`_issue_planning.py:203` + `bug_links.py:13`) that would rewrite `external_ref="bob:..."` into `bug:<project>#...`. Guard `external_mirror` by scheme first, then build a dedicated bi-directional Bob↔SASE sync engine on top of `sase-core`'s unique `external_ref` index (`bob:<block_id>`), hidden-clone machine write lane, and `sase_task_types`.
3. **Add generic, human-authorized bead auto-launch in `sase-core` + `sase`**: Introduce an additive `launch_mode: triage | auto` field on task beads and `TaskTypeSpecWire` launch policy (`default_launch_mode`, `allow_auto_launch`, `auto_launch_max_size`, `auto_launch_autonomy`, `work_macro`), strictly **human-only** (refused inside agent runs like `sase goal new`), unified under `bead_task_triage`'s lock with concurrency/rate/batch circuit breakers and a single-attempt limit.
4. **Enforce typed `close_evidence` and project into conflict-free inert Run Notes**: Validate qualifying completion proofs (`commit`, `pr`, `artifact`, `attachment`, `bob_note`, `answer`) in `sase bead close` and host completion. Render live agent ownership (`<host>.<bead_id>`), summary, hosted links, and imported images (`bob attachments import --via sase`) in a single-writer inert note `sase/<bead_id>.md`, referenced from the task by one `wire` child bullet that preserves Bob's dot guarantee (`decisions:task-block-anatomy`) and avoids `_conflicts/` collisions.
5. **Agents never check off `[x]` in Obsidian**: Hold active runs as `[?] #awaiting_sase` with a dead-man's nudge `[scheduled::]`, then lift the hold and stamp `[unblocked:: today]` upon verified evidence, pending SASE gate, or failure so the task resurfaces as a `TICKLER` in `]s` for single-key human settlement (`Ctrl+Enter`), protected by a **SASE Close Guard Card** while live.
6. **Create exactly one new repository (`bobs-org/bob-sase`)**: Keep generic primitives in `sase-core` + `sase`, minimal SASE-agnostic anatomy/hold hooks in `bob-cli`, display marks and modals (`sase-link-marks`, close guard, gate answering, delegation modal) in existing `bobs-org/bob-plugins`, and all Bob↔SASE glue (`task(bob)`, `#bob/work_task`, `sase bob`, finalizer, pinned single-writer `sase_job_bob_sync`) in **`bobs-org/bob-sase`**.
