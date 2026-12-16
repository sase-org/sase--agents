# Chat History - ace-run (research.6y.plan--plan)

- **TIMESTAMP:** 2026-12-16 10:06:57 EST
- **MODEL:** claude/opus
- **AGENT:** research.6y.plan--plan
- **PROMPT:** `~/.sase/multi_prompts/202612/gh_sase_org__sase-multiprompt-261216_092011.md`

**Plan:** /home/bryan/.sase/plans/202612/master_gate_green_codex_cliff_round.md


## Proposed Plan Preview

*Plan submitted for review.*

**Plan file:** `/home/bryan/.sase/plans/202612/master_gate_green_codex_cliff_round.md`

> <!-- sase:links:start -->
> ## Links
> | Relation | Artifact | Why |
> | --- | --- | --- |
> | derives-from | [research:202612/master_gate_green_codex_cliff_round/master_gate_green_codex_cliff_round__final.md][1] | Lead research report that ranked the task beads, verified their code sites, and set the phase order and the lander's verification contract this epic follows. |
> [1]: https://github.com/sase-org/sase--research/blob/HEAD/202612/master_gate_green_codex_cliff_round/master_gate_green_codex_cliff_round__final.md
> <!-- sase:links:end -->
> # Plan: High-impact task bead round — Master Gate green, Codex cliff, silent-loss fixes
> ## Context
> Master Gate has been red on every push for about three weeks (199 of the last 200 runs

*See full plan file for details.*

## Prompt

%id(plan, clan=research.6y) %m:@xlarge
%wait:research.6y.final %q(1.5x)
#gh:gh_sase-org__sase 
You are the planning agent for a research swarm. The request below was the swarm's
research brief; the lead researcher, `research.6y.final`, has already answered it.
Plan the implementation its report recommends.

Original request (context; already researched):

Can you do some research with the goal of identifying and fixing the highest impact sase
task beads for this project?

The swarm's research report should include a ranked list of task beads that should be
worked (in that order). The planner agent in this swarm should create an epic with
phases that are worked sequentially (i.e. one after the other). The epic lander agent
should be responsible for verifying the fixes and closing the task beads. Use your best
judgement regarding how many task beads we should address and close in this round.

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

Checking each selected bead is still ready before I write the phases.

All 15 selected beads are still `ready` and unowned. Now spot-checking the code sites the report cites.

Report claims check out against HEAD. Now checking active epics for overlap before writing the plan.

Validation passed with 0 warnings. Revalidating without `--explain`, then proposing.

Staged. Finishing through `/sase_final`.

I've proposed the epic plan and it is staged for your review. It covers 15 task beads in 9 phases that run one after another, plus `sase-1vx` if its fix turns out to share a root cause with `sase-1v2`. The epic lander verifies every fix and closes the beads; phase workers never close them.

I followed the report's ranking and order. All 15 beads were still `ready` and unassigned when I checked, and the report's code locations and the Codex retirement date (`2026-12-23T20:00Z` in `~/.codex/models_cache.json`) match the current code. Nothing was run or tested; this turn only produced the plan.

| # | Phase | Size | Beads |
|---|---|---|---|
| 1 | Deterministic Master Gate failures | small | `sase-1xs`, `sase-1xt`, `sase-1yg`, `sase-1w6` |
| 2 | Order-dependent test leak | medium | `sase-1vj` |
| 3 | Codex model catalog before the 12-23 retirement | medium | `sase-1yr`, `sase-1l0` |
| 4 | Triage owner lookup and temp-file guard | medium | `sase-1zd`, `sase-1yt` |
| 5 | TUI garbage-collection flake | large | `sase-1v2` (+ `sase-1vx` if same cause) |
| 6 | xdist worker killed by SIGTERM | small | `sase-1vm` |
| 7 | Lost human decisions on gates | medium | `sase-1z6`, `sase-1xd` |
| 8 | Concurrent writers losing files | large | `sase-1yj` |
| 9 | `MONITOR TURN` visual test (bisect first, never re-bless a regression) | large | `sase-1yf` |

After landing, the lander also re-checks six beads that look already fixed (`sase-1wc`, `sase-v6`, `sase-1qj`, `sase-1uv`, `sase-175`, `sase-1w5`) and closes the ones that hold up. It leaves `sase-14r` open, as the report advises.

**Where the code differs from the report:**
- **Sudo gates (phase 7):** `src/sase/sudo/models.py:281` relies on the same 24-hour constant that `sase-1z6` removes, to give sudo requests their documented one-day window. The plan keeps that window, and every gate producer that relies on 24 hours must now pass it explicitly.
- **Lint guard (phase 8):** the shared writer the four copies move onto is itself named `write_text_atomic`. The guard tool forbids retiring a name a legitimate helper uses, so only names no real helper uses get retired.
- **Shared atomic writer (phase 8):** it builds temp names from process ID plus a nanosecond timestamp, which isn't guaranteed unique across threads. Phase 8 switches it to `mkstemp` first.
- **Socket path (phase 1):** the `sase-1w6` socket moved from where the report says, but it is still under pytest's long temp directory, so the fix is unchanged.

**Decisions for you at review time** (default first):
1. **Gate timeout:** a gate that omits its timeout waits until answered, or keep 24 hours and document it.
2. **TUI flake fix:** fix the leak at its source, or allow a garbage-check exclusion as the first fix.
3. **Writer scope:** fix the four named writers and file the other ~41 as a follow-up, or migrate them all now.
4. **CI dependencies:** fix the tests for both xdist versions, or also switch CI to install from `uv.lock` now.
5. **`sase-1w5`:** close it with a note about its remaining date bomb, or leave it open.

Two calls I made myself:
- **Codex catalog:** the plan removes `gpt-5.6-sol` and `gpt-5.6-terra` from the catalog with no feature flag, because explicit `codex/<name>` overrides still reach Codex until the retirement date.
- **Scope:** I kept all nine phases rather than trimming. If you want a smaller round, the report says drop phase 9 first, then phase 8; ask for that through plan feedback.

The report's next-round list is recorded in the plan but not added to this epic. It leads with the privacy pair `sase-1xj` and `sase-1xr`.
