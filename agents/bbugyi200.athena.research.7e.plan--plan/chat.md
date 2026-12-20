# Chat History - ace-run (research.7e.plan--plan)

- **TIMESTAMP:** 2026-12-20 15:40:27 EST
- **MODEL:** claude/opus
- **AGENT:** research.7e.plan--plan
- **PROMPT:** `~/.sase/multi_prompts/202612/gh_sase_org__sase-multiprompt-261220_145132.md`

**Plan:** /home/bryan/.sase/plans/202612/git_mirror_cache.md


## Proposed Plan Preview

*Plan submitted for review.*

**Plan file:** `/home/bryan/.sase/plans/202612/git_mirror_cache.md`

> # Hardlinked Git mirror cache for on-demand repo opens
> ## Outcome
> This epic is the successor to `plan:202612/sase_on_demand_git_sharing.md`
> (`tailnet-3a.4.1`). It implements the recommended solution in
> `research:202612/cached_repo_open/cached_repo_open__final.md`: **build, but not as
> written.** The free-space floor lands first as the safety fix. A **disposable per-host
> bare mirror cache** replaces the approved alternates-into-protected-stores mechanism,
> and workspace clones hardlink their packs from it. Each clone is a standalone
> repository, so the cache can be evicted at any time without breaking a clone. That
> removes the need for pins, reservations, borrower repair, dissociation, and seven-day

*See full plan file for details.*

## Prompt

%id(plan, clan=research.7e) %m:@xlarge
%wait:research.7e.final %q(1.5x)
#gh:gh_sase-org__sase 
You are the planning agent for a research swarm. The request below was the swarm's
research brief; the lead researcher, `research.7e.final`, has already answered it.
Plan the implementation its report recommends.

Original request (context; already researched):

I want to work the ^cached-repo-open task in the ~/bob/sase.md file.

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

I'm verifying the report against the live bead states and the code before I write the successor plan.

I'm checking the code paths the report relies on (clone helpers, config keys, the core pin) before writing the plan.

I'm opening the linked sase-core checkout to confirm which Rust policy modules exist and whether they have bindings.

I'm checking whether the landed sase-core policy bindings have shipped in a release, since deleting a shipped binding is a breaking change.

I'm reading the bead lifecycle rules to see whether a phase agent may close the superseded `tailnet-3a.4.1` phases.

I'm checking existing cache-dir conventions in sase and the tailnet machine notes, which bear on where the mirror cache should live and how Apollo rollout works.

I'm checking how `sase disk reap` handles disk pressure, so the eviction phase fits the existing reap path.

I'm reading the feature-flag rules, since the plan adds an off switch for the new cache with the old clone path kept as fallback.

I've verified the report against the code and live beads, and I'm now writing the epic plan.

Validation passes. Now I'm updating the body so it no longer references the decision IDs I removed, and adding a section for the settled open questions.

Staged. Finishing through `/sase_final`.

I've submitted an eight-phase epic plan for review (Staged). It implements the report's recommendation: keep the free-space floor, but replace the alternates design with a disposable per-host bare mirror cache, and serve workspace clones as standalone clones that hardlink its packs.

**Act now:** two agents of the live recovery epic `tailnet-3a.5` are queued behind `tailnet-3a.5.1`, which is waiting on CI. Once `.5.1` lands:
- `tailnet-3a.5.2` starts building the old admission spec, including the host-wide lock the report rejects.
- `tailnet-3a.5.3` then tries to restart the sharing workers of the dead `tailnet-3a.4.1` epic.

If you hold or close those two agents now, the plan's path is cleanest. If they run anyway, the plan still works: its first phase closes them only if they haven't started, and the floor phase reworks whatever `.5.2` lands.

**Phases:**
1. **supersede** (bead changes only, no commit): close `tailnet-3a.4.1` phases .3–.11 as superseded, close the two stale recovery phases if unstarted, and add notes to `tailnet-2`, `tailnet-3c` and `tailnet-3e`.
2. **core** (sase-core): build mirror keys without user or machine, replace the pin-based retirement with a pure eviction decision, and delete the unused `lender.rs`.
3. **floor**: the free-space floor setting, the refusal behaviour, the fix for an empty directory inside a parent repo counting as a valid reopen, and turning off auto-GC on new linked and project clones.
4. **mirror**: the bare mirror cache with per-repo locks, the GitHub source hook, and hardlinked `gh:` clones that fall back to today's clone on any failure.
5. **research** and **evict**, in parallel after **mirror**: research sidecars served from the mirror instead of the 51-second dissociating clone; then `sase disk` accounting, eviction, and turning the cache on by default.
6. **apollo**: set Apollo's floor as soon as the floor phase lands, without waiting for the cache.
7. **measure**: the matched cache-off vs cache-on comparison on Apollo. If the cache doesn't win, Apollo's overlay turns it off.

**Where the code disagrees with the report** (the plan follows the code):
- The landed key function in `identity.rs` still includes `{user}/{machine}`, so it needs a sase-core change rather than reuse.
- The `--dissociate` clone serves every remote SDD clone, not just research, so the mirror change is limited to the research role.
- The auto-GC fix goes behind an opt-in so numbered workspaces aren't affected.
- The sase-core policy commits aren't in any release and nothing in sase calls their bindings, so removing them isn't yet a breaking change.

**Your decisions at approval** (the planning schema allows five; defaults shown):
- **Apollo floor:** 20 GiB.
- **Recovery phases:** close `.5.2` and `.5.3` together if neither has started.
- **Idle expiry:** 7 days on top of the size cap (the report contradicts itself here).
- **Off switch:** a new `workspace.git_mirror_cache` setting.
- **Cache location:** `~/.cache/sase/git-mirrors/v1`.

The report's other open questions are fixed at its recommended answers in the plan body.

**Changes from the report:**
- The report's five phases became eight.
- The cache ships off in the mirror phase and is switched on only in the evict phase, so mirrors never grow with no way to evict or see them.
- The report's lineage link had to go: the `research:` label didn't resolve from this project, and the proposal rejected the file-snapshot fallback for a "derives-from" link. The label is named in the plan body instead.

No files in the repo were changed, so nothing needed committing.
