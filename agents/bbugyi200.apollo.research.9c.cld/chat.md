# Chat History - ace-run (research.9c.cld)

- **TIMESTAMP:** 2026-12-14 19:31:09 EST
- **MODEL:** claude/opus
- **AGENT:** research.9c.cld
- **PROMPT:** `~/.sase/multi_prompts/202612/gh_sase_org__sase-multiprompt-261214_190647.md`

## Prompt

%id(cld, clan=research.9c)
%m:claude/opus@xhigh %q(1.5x, w=0.25)
#gh:gh_sase-org__sase 
You are researcher cld in a 5-researcher swarm.
The other researchers, `research.9c.cdx`, `research.9c.grk`, `research.9c.mus`, `research.9c.gem`, are independently investigating the same request and will write their own self-named reports ending in `__cdx.md` and `__grk.md` and `__mus.md` and `__gem.md`. Your report will end in `__cld.md`.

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
`__cld` suffix, i.e. `<stem>__cld.md` (double underscore before the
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

Opened the research repo and read the relevant memory notes. Now I'm looking at the existing bead-mirroring and scheduler code in sase before I go through bob-cli.

Next: checking how far the sase Goals work (binding, claims with evidence) has gotten, since it fits the "person-owned task + agent evidence" model better than task beads might.

I found an earlier research swarm (Oct 2026) on this same bob↔sase delegation idea. Reading its consolidated conclusions so I build on it rather than repeat it.

bob-cli has changed a lot since the October research (about 1,770 commits), including new task-anatomy, "wires", and Gmail link-mark rendering. I'm reading those as rendering precedents.

Next: the live vault, to check current `#sase` tag usage and what candidate tasks look like (read-only).

Bob has no task show/return/annotate verbs yet, so the gap the October report found is still open. I'll do a quick check for newer external prior art (since late Oct 2026), then write the report.

Research is nearly done. One last check: the vault already has `chat/`, `triage/`, `.sase`, and `sdd` folders, which may mean sase already writes into it.

I have what I need. Loading the diagram conventions before writing the report.

Figures are nearly there. Fixing one rendering glitch in the sequence diagram (the `#` in `#sase` gets eaten), then writing the report.

Both figures render cleanly. Writing the report now.

The report is written and registered (`file:explicit:41b52590cf32851f91ae15d8`). Finishing the turn through the final declaration.

I've written the report to `202612/bob_sase_delegation_bridge__cld.md` and registered it (`file:explicit:41b52590cf32851f91ae15d8`). The research repo commit runs after this turn.

**Verdict: yes, build it.** The value isn't launching faster, since you already launch dozens of prompts a day. It's one closed loop: Bob task → bead → named agent → evidence → your review in Bob's PENDING walk.

**The model is already in Bob.** Your Gmail integration ("the link is the wire") has every piece this needs:
- one inert note per external object, with its facts in frontmatter;
- a direct link-only child line under the task, which the task-anatomy registry now recognizes;
- one pinned writer host;
- display-only marks drawn from that note;
- a close card that warns before you close.

A `#sase` task becomes a **SASE Task**: an agent wire under it (`🤖 sase-2ab`), a run note holding status and evidence, and a live chip on the task line (`● sase-2ab · 4m`, then `↩ returned · 3 evidence`). A task bead's worker is named after the bead, so the chip tells you which agent picked it up.

**Changes to your requirements:**
- **`#sase` needs a Bob change first.** `bob capture` currently rejects `#sase` at the start or end of a task as an unknown task type, and rejects `#sase/do` outright. Reserve it the way `#off` is reserved, and add a `%a` capture directive that writes it.
- **Don't reuse the mirroring pass.** The issue mirror is a one-way, GitHub-bound inventory sync that never marks beads ready and never launches them. Reuse its bead-level pieces instead: the external-ref key and unique index, attributed notes, backoff, and doctor checks.
- **One bead per request, not per Bob task.** Returned work lands in Pending `[/]` and the same write removes `#sase`. Re-adding `#sase` (with feedback notes) starts a new run. Only you close the task.
- **Auto-launch becomes a generic sase policy.** A task type declares `launch: auto`, and the existing triage job runs the same launch the TaskTriage **Launch** button runs. It's guarded by:
  - a default-off flag, one pinned machine, an in-flight cap, a daily budget, and usage windows;
  - agents can never set it themselves;
  - after two failed launches it falls back to the normal TaskTriage gate.
- **Evidence becomes a sase-wide primitive.** A new `sase bead evidence add`, with an outcome, a one-line "how to check it", and optional links to specific Bob requirements. Bob-origin beads can't close without evidence.
- **One new repo: `sase-org/sase-bob`, not `bobs-org/bob-sase`.** The glue is a sase plugin, like sase-github and sase-telegram. The Bob side goes in existing repos: generic `bob agents …` verbs in bob-cli and the chips and close card in bob-plugins. Bob never calls sase.

**Where I depart from the October research swarm.** It rejected a bead per task and proposed a separate delegation ledger. Its worry was mass mirroring; explicit tagging isn't that, and a task bead already is the delegation record. It also proposed a `#sase/…` tag family. I'd instead derive the playbook from Bob's existing task types (PLAN, READ, WRITE, BUILD, FIX, and so on).

**Vault facts the design rests on:**
- No open task carries `#sase` today; all 100 old ones are archived.
- 59% of the 635 open tasks already have block IDs.
- A full open-task scan takes 0.41 s, so polling every minute is cheap.
- The sase and bob-cli bead stores are **public**, so task text from those notes would be published; the personal-area stores are private. I recommend public projects be opt-in.

The report includes two diagrams (lifecycle and who-writes-what), mockups of the chip states, run-note card and close card, a failure table, and four phases starting with a no-write dry run.

**Decisions for you:**
- Which host runs the bridge (athena or apollo).
- Whether to opt in to publishing task text for the sase and bob-cli projects.
- The default size and daily budget (I suggest small, 3 in flight, 12 a day).
- Whether `[/]` is the right place for returned work.
