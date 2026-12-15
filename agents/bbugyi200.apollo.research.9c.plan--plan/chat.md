# Chat History - ace-run (research.9c.plan--plan)

- **TIMESTAMP:** 2026-12-14 20:09:32 EST
- **MODEL:** claude/opus
- **AGENT:** research.9c.plan--plan
- **PROMPT:** `~/.sase/multi_prompts/202612/gh_sase_org__sase-multiprompt-261214_190647.md`

**Plan:** /home/bryan/.sase/plans/202612/bob_sase_delegation_loop.md


## Proposed Plan Preview

*Plan submitted for review.*

**Plan file:** `/home/bryan/.sase/plans/202612/bob_sase_delegation_loop.md`

> <!-- sase:links:start -->
> ## Links
> | Relation | Artifact | Why |
> | --- | --- | --- |
> | derives-from | research:202612/bob_sase_delegation_design/bob_sase_delegation_design__final.md | Lead consolidation whose recommended design, requirement adjustments, phasing, and open questions this epic implements as its Phases 0 and 1. |
> <!-- sase:links:end -->
> # Plan: Bob to SASE delegation, the manual loop
> This epic implements the first independently landable slice of
> `research:202612/bob_sase_delegation_design/bob_sase_delegation_design__final.md`: the
> report's **Phase 0 (dry run plus the `external_ref` scheme guard)** and **Phase 1 (the

*See full plan file for details.*

## Prompt

%id(plan, clan=research.9c) %m:@xlarge
%wait:research.9c.final %q(1.5x)
#gh:gh_sase-org__sase 
You are the planning agent for a research swarm. The request below was the swarm's
research brief; the lead researcher, `research.9c.final`, has already answered it.
Plan the implementation its report recommends.

Original request (context; already researched):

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

Use this companion in either mode:

1. **Explicit report:** when the request includes one `@research:` reference, use exactly
   that report.
2. **Waited lead:** when launched with `%wait:` on a research lead, choose from the
   registered report records below. This supports both the swarm's `research.<id>.plan`
   segment and a standalone `%w:research.<id>.final #research/plan %m:@xlarge` follow-up.

Registered research report records from waited agents:

{% if wait is defined %}{% for a in wait.artifacts if a.kind == "markdown" and a.label and a.label.startswith("research:") %}
- wait_name={{ a.wait_name }} label={{ a.label }} source_path={{ a.source_path }} path={{ a.path }} ref={{ a.ref }}
{% endfor %}{% endif %}

Follow this contract:

1. **Find exactly one report.** An explicit `@research:` reference takes precedence and
   must identify the only report you use. Otherwise, select a record from the awaited
   lead `research.<id>.final` whose label is `research:<YYYYMM>/<name>/<name>__final.md`;
   this is the lead's source even if a linker publishes `<name>.md` while you work. If
   there is no `__final.md`, select a lead record labeled
   `research:<YYYYMM>/<name>/<name>.md` for a swarm without a linker. Ignore researcher
   drafts and every other producer. If the selected naming mode has zero or multiple
   matching reports, stop and report the missing or ambiguous input. Never guess from
   neighboring reports, use the newest file, or reconstruct the report from memory.
   Read the exact report with `sase artifact read`. Use its canonical `research:` label;
   if that label does not resolve from this project, use the record's `file:` `ref`
   snapshot instead. Derive `<YYYYMM>/<name>/` from the label, never today's date. Do
   not use another agent's absolute `source_path` as an edit target, and do not read
   researcher drafts or chat transcripts.
2. **The research is finished.** The original request was researched already. Do not
   repeat the research or write another report, and write nothing into the research
   sidecar.
3. **Go / no-go.** If the report recommends "don't build", "not yet", or says the work
   is blocked outside this repository, propose no plan. End with a short explanation
   citing the report. Use `/sase_questions` only if one answer would unblock a plan.
   This no-plan exit overrides the `#plan` instruction below.
4. **Requirements.** Adopt the report's recommended solution and explicitly called-out
   requirement adjustments as the baseline; do not relitigate them. Verify load-bearing
   claims against the target repository. Where the code contradicts the report, follow
   the code and say so in the plan. Never claim the user reviewed a report generated
   after launch.
5. **Open questions become plan decisions.** Add the report's open questions to the
   plan's `decisions:` frontmatter, with its recommendation or a defended default as
   each default, most important first. Ask now only if the answer changes the tier,
   phase graph, or architecture.
6. **Memory carve-out.** Memory or agent-instruction changes proposed by the report are
   out of scope unless the original request explicitly asked for them. For each such
   change, author a memory decision through `/sase_memory_write` that defaults to not
   making the change.
7. **Own the split.** Choose the plan tier, phases, and sizes. Treat the report's
   phasing as input. If it sequences several epics, plan the first independently
   landable one and list the rest as follow-ups.
8. **Lineage.** Add a plan `links:` entry
   `{ref: <research label>, relation: derives-from, description: <why this report informs the plan>}`.
   The link is optional lineage. If `sase plan propose` fails because of the `links:`
   entry or the artifact-link store for any reason, such as an unresolvable label or a
   cutover or other link-store error, delete the `links:` entry, name the report's
   `research:` label in the plan body instead, revalidate, and propose again. The
   audited read already records a `read` link. Never run, or offer the user,
   artifact-link repair or migration commands such as
   `sase artifact link import-indexes`.
9. **Propose the plan.** Follow `/sase_plan`: validate it and run `sase plan propose`.
   On **Staged**, finish through `/sase_final`. Never wait on, poll, or reread the
   proposal, and never spawn a coder.

Think this through thoroughly and create a plan using your `/sase_plan` skill. Choose and author the appropriate
tier, validate and revalidate until it passes, then submit it with `sase plan propose` (as the skill instructs)
before making any file changes.


## Response

I'll start by reading the selected research report through the audited artifact read.

The canonical label doesn't resolve from this project, so I'll use the record's `file:` ref snapshot as the contract allows.

The report's verdict is **build it**, phased. Now let me load the planning skill.

Size guidance and decisions roster read. Now I'll verify the report's load-bearing claims against the sase code.

Confirmed: `bob:` refs are misread as GitHub-mirror identities. Now the task-type, triage tick, plugin, and bead-create surfaces.

Let me read the relevant glossary terms and how sase-github wires its task type and scheduler job.

sase-github registers a task type but no scheduler job (the issue mirror lives in sase itself). Let me check how plugins declare scheduler jobs and commands (sase-telegram, sase-listen).

Routines/jobs support `enabled`, so a machine-layer override can pin a job to apollo. Now bead creation and the `external_ref` uniqueness guarantee.

Core already enforces a unique `external_ref` index, and the normalizer lives in Python (`src/sase/bug_links.py`), not core. Let me check how a new plugin repo gets created and linked.

Catalog is GitHub-org discovered, so no sase catalog change is needed. Let me read the bead lifecycle rules (the conductor will create `ready` beads) and confirm the TaskTriage gate behavior.

Nothing in `obsidian.md` becomes false. Let me check whether the planned `[/]` return-raise would make bob-cli's `task-lanes-are-sticky` record false (that would flip its memory decision default).

One design point needs checking before I write the contract: the bead `external_ref` must survive a task moving between notes, so I need to know whether Bob tasks carry a vault-unique ID.

I have what I need. Before writing the full plan, I'll get the epic schema from the validator using a minimal skeleton.

The schema caps decisions at five, so I'll need to fold report questions in carefully. Let me see the rest (links and memory-decision rules).

Two YAML issues: an unquoted ` #sase` starts a YAML comment, truncating several strings, and the `conductor_host` callout must name a key. Fixing both.

Line 72's unquoted title also hits the `#` comment rule; block scalars are safe. I'll fix it and dump the parsed frontmatter to confirm nothing else is truncated.

Validation passes. One wording fix before proposing: "before enabling epic 1 of the follow-ups" is ambiguous.

The plan is staged. Finishing through `/sase_final`.

I wrote the implementation plan as a 10-phase epic and submitted it for your review; it passed validation and nothing starts until you approve it. It covers the first slice the research report recommends: a dry run plus a manual loop, from `#sase` tag to bead to one-click Launch to returned evidence on the task. Automatic launching is left for a later epic.

**How it works once built:**
1. You tag a Bob task `#sase` (in Obsidian, with `%a` in capture, or with a Delegate hotkey).
2. Within about one conductor tick plus vault sync, the conductor running on apollo creates one `bob` task bead. It also adds a link line under the task, e.g. `🤖 sase-2ab`, pointing to a new per-run note.
3. The normal TaskTriage gate offers Launch. The agent's name is the bead ID, so the name on the Bob task matches the Agents tab.
4. Once host completion succeeds after the agent closes its bead, the conductor writes the evidence into the run note. It also removes `#sase` and moves the task to Pending `[/]`.
5. Only you settle it with `[x]` or `[-]`. Re-adding `#sase` starts a new generation as a new bead.

**Phases:**
- **sase:** a small bug fix (below).
- **bob-cli (4 phases):** recognize the new agent link line; let capture accept `#sase` and add `%a`; a read-only `bob agents scan`; and guarded `bob agents` write commands. Agents and SASE never write the vault directly; only bob does, on one pinned machine.
- **bob-plugins:** the status chip on the task line, the glyphs, and the Delegate hotkey.
- **new plugin repo `sase-bob` (3 phases):** scaffold, intake, and publishing.
- **rollout:** ends with one approval gate showing a dry run over your real vault before anything is switched on.

**Where the code disagreed with the report (the plan follows the code):**
- **The `bob:` ID bug is real, but the fix belongs in Python.** I reproduced it: `bob:` IDs are misread as GitHub-mirrored issues. The code lives in `src/sase/bug_links.py`, not sase-core, so it gets fixed there.
- **Task IDs use the block ID, not the note path.** The report's ID format included the note path, which would mint a duplicate bead when you move a task (Ctrl+Shift+M). The plan uses `bob:^<block-id>/g<N>`, and also matches tasks by their link line, which moves with them.
- **Smaller corrections:**
  - Next is `[*]` and Pending is `[/]`.
  - Bob only recognizes Gmail link lines today, so the agent link line has to be registered before anything writes one.
  - Capture currently rejects `#sase` as an unknown task type.
  - sase-github doesn't show how a plugin ships a scheduler job; sase-telegram's config is the closer example.

**Decisions you'll answer at approval (defaults in parentheses):**
- **`return_lane`:** on return, move the task to Pending `[/]` (default), or use a Gmail-style `#awaiting_sase` hold instead.
- **`repo_home`:** `sase-org/sase-bob` (default) or `bobs-org/bob-sase`.
- **`public_store`:** whether sase and bob-cli tasks can go into their public bead stores (default: opt both in at rollout).
- **`conductor_host`:** apollo (default) or athena.
- **`bob_decision_records`:** off by default. The four bob-cli decision records the report wants weren't part of your request, and none of them corrects anything false.

The schema allows only five decisions, so the report's other open questions use its recommended defaults: `#sase` plus `%a` as the trigger, run notes at `agents/<year>/<bead-id>.md`, `small` size, one bead per generation, and no +1s needed. The plan body lists these.

**Follow-up epics, not planned yet:**
- automatic launching behind a default-off flag, with caps and budgets;
- a required-evidence close rule plus the "asks you" chip;
- the optional extras from the report's last phase.
