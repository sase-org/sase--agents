# Chat History - ace-run (research.7h.plan--plan)

- **TIMESTAMP:** 2026-12-21 11:53:33 EST
- **MODEL:** claude/opus
- **AGENT:** research.7h.plan--plan
- **PROMPT:** `~/.sase/multi_prompts/202612/gh_sase_org__sase-multiprompt-261221_104716.md`

**Plan:** /home/bryan/.sase/plans/202612/toobig_split_unwedge.md


## Proposed Plan Preview

*Plan submitted for review.*

**Plan file:** `/home/bryan/.sase/plans/202612/toobig_split_unwedge.md`

> <!-- sase:links:start -->
> ## Links
> | Relation | Artifact | Why |
> | --- | --- | --- |
> | derives-from | [research:202612/toobig_split_stall_and_queue_redesign/toobig_split_stall_and_queue_redesign__final.md][1] | Consolidated forensic diagnosis of the toobig_split outage and the recommended dual-repo fix (AXE typed-admission and coordinator hardening plus the bugyi-chops queue redesign) that this epic implements. |
> [1]: https://github.com/sase-org/sase--research/blob/HEAD/202612/toobig_split_stall_and_queue_redesign/toobig_split_stall_and_queue_redesign__final.md
> <!-- sase:links:end -->
> # Plan: Unwedge `toobig_split`
> ## Context
> Bob task `^fix-toobig-split` reports that the `toobig_split` routine "clearly doesn't

*See full plan file for details.*

## Prompt

%id(plan, clan=research.7h) %m:@xlarge
%wait:research.7h.final %q(1.5x)
#gh:gh_sase-org__sase 
You are the planning agent for a research swarm. The request below was the swarm's
research brief; the lead researcher, `research.7h.final`, has already answered it.
Plan the implementation its report recommends.

Original request (context; already researched):

I want to work the ^fix-toobig-split task in the ~/bob/sase.md file.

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

I'll start by loading the planning skill and reading the research report.

The canonical label didn't resolve from this workspace, so I'll use the record's `file:` snapshot ref as the contract says.

Report read. Now I'll verify the load-bearing claims against the code, starting with the typed admission dispatch and coordinator files.

The `_add_named_wait_to_prompt` / `_after_workspace_line_index` claims hold (line numbers drifted slightly). Now the admission engine, coordinator, and settlement code.

Confirmed the recovery timestamp bug (ISO `started_at` fed through the artifacts-format converter). Now locating the `sase axe` CLI registration to see if any batch commands exist.

Status: no `sase axe batch` command exists yet, which matches the report. Next I'm checking the `split_file` macro and the `bugyi-chops` repo layout.

Host completion commits any checkout an agent opens, so one epic can span `sase`, `bugyi-chops`, and `chezmoi`. Opening `bugyi-chops` and `chezmoi` to verify the queue-side claims.

Verification's complete. I'm reading two governing decision records before drafting the epic: the global-install rule matters for the cutover phase, and the Rust-core rule for the zombie follow-up.

I have what I need. Before writing the full plan, I'll validate a minimal draft to learn the epic schema's exact field names.

Decisions are capped at 5, and ids must use underscores. Reading the rest of the schema output, including `links`.

I have the schema: decisions are capped at 5, so the report's other open questions become fixed choices in the plan body. Writing the plan now.

Valid, with one false-positive warning: the memory non-goal line names `lint_and_test.md`, and the checker reads that as an edit. I'll rephrase it.

The detector reads "before editing … `lint_and_test.md` … Edit" as an edit of the memory note. I'll restructure that sentence.

Validation passes with 0 warnings. Proposing the plan.

The plan proposal is staged. Finishing through the final declaration.

I've proposed a 6-phase epic plan for the `^fix-toobig-split` task, and it's now waiting for your review. It follows the research report's **BUILD** recommendation. I checked the report against the code at `HEAD` (`df38707f9f`), and its main claims hold. Two places where the code disagrees with it are listed below.

The routine didn't fall behind because splitting is slow. It got stuck:
- **Five-day stall:** when one split failed, the next file's agent was still started, told to wait for the failed one. That wait only ends on success, so it waited forever and blocked every later scan.
- **Today's freeze:** the background coordinator started before a code update changed the agent index's schema. It now gets the same error on every poll and treats it as "not ready yet", so the batch's 54 remaining files can't move.

**Phases (the first five can run in parallel, except that `batch-cli` waits for `coordinator-swap`):**
1. **`wait-fail-fast`** (sase, medium): if the file before it failed, a file's agent is skipped with a `dependency_failed` reason instead of being started. Later files skip too, and the batch closes. Also fixes `%wait:` being inserted mid-sentence after an inline `#gh:` tag. Folds in `sase-20m`.
2. **`coordinator-swap`** (sase, medium): the coordinator pauses and restarts itself on the new code after a code update or a schema mismatch, with a limit on retries. It records what it's doing in a log and only cleans up processes it started itself.
3. **`batch-cli`** (sase, medium): new `sase axe batch list` and `sase axe batch cancel` commands, plus a fix for the scrambled timestamps written when an interrupted batch resumes.
4. **`split-macro`** (sase, small): tells split agents to keep a helper's name `_`-prefixed when only its own module (plus tests) uses it, so splits stop breaking the Symvision lint.
5. **`toobig-queue`** (bugyi-chops + chezmoi, medium): no more chaining files together. Each scan proposes the single worst file: hard violations, then warnings, then smaller files, `src/` before `tests/` within each group. Two other changes:
   - A file that has been tried twice in 24 hours without changing is skipped until it changes.
   - The scan runs every 10 minutes instead of 60.

   It also fixes the four broken tests (`sase-1gn`).
6. **`athena-cutover`** (no commit): deploys everything through one approval you'll be asked for, then cancels the stuck `toobig-bh` batch. The deploy has to come before the cancel: the stuck batch is what currently stops a new scan from starting another full chain of all 56 files.

**Where I departed from the report:**
- **Old coordinators aren't killed and restarted automatically.** The report suggested this, but the stop command it relies on (SIGTERM) makes a coordinator cancel all its pending work rather than resume it. By default, batch list flags such a coordinator and batch cancel handles it. The report's automatic approach is kept as a decision option, done with a hard kill (SIGKILL) and restart instead.
- **Process cleanup is limited to processes the coordinator started itself.** The report's catch-all version could make a failed check look like a success.
- **The Rust fix that stops these finished processes piling up** is left as a follow-up rather than part of this epic.

**Decisions for your review (plans allow at most five):**
- `failed_wait_policy`: skip dependents of a failed file (default) or stop adding the wait at all.
- `max_proposals`: 1 file per scan (default) or 3.
- `split_floor`: keep splitting files over 700 lines (default) or only over 850.
- `retry_cooldown`: on by default.
- `legacy_coordinator`: handled by you through the batch commands (default) or killed and restarted automatically.

The report's other open questions are written into the plan as fixed choices, using the report's defaults.

The plan links to the report's `research:` label. When I tried to read the report through that label it wasn't found, so I read the saved file copy instead. The proposal still went through with the link attached.
