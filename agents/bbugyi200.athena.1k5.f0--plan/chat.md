# Chat History - ace-run (1k5.f0--plan)

- **TIMESTAMP:** 2026-12-05 13:09:28 EST
- **MODEL:** claude/opus
- **AGENT:** 1k5.f0--plan

**Plan:** /home/bryan/.sase/plans/202612/unobserved_sidecar_cutover.md


## Proposed Plan Preview

*Plan submitted for review.*

**Plan file:** `/home/bryan/.sase/plans/202612/unobserved_sidecar_cutover.md`

> # Uncloned Sidecars Must Not Fake A Partial Artifact-Link Cutover
> ## Why
> On apollo, the `#research_swarm(plan=true)` planner `research.7y.plan` (project bob-cli)
> did its job up to proposal: it read the lead's report, verified it against three repos,
> and wrote and validated an 11-phase epic. Then `sase plan propose` refused it twice:
> ```text
> Error: artifact-link cutover is incomplete; resume with
> `sase artifact link import-indexes --apply fleet-capable-65bfe92269a7`.
> Affected roles: plans, research. artifact-link cutover markers are partial
> ```

*See full plan file for details.*

## Prompt

#gh:gh_sase-org__sase 
%macros_enabled:false
# Previous Continuation

This fork uses versioned continuation replay. Blocks are stable, parent-first projections of exact continuation nodes; any historical source without recoverable node provenance is represented as an opaque legacy boundary.

- **Projection version:** `1`
- **Ordered nodes:** `3`
- **Shared ancestry reused:** `1` attributed node(s)

## Continuation Block `block:v1:fa27e1ba0365af0daca3df6aa155b1dc`

- **Node:** `agent-delta:20261205081257:c2ec78e842689a5c`
- **Kind:** `agent_delta`
- **Parents:** (none)
- **Content:** `local:continuation/records/agent_delta/agent-delta:20261205081257:c2ec78e842689a5c.json`
- **Checkpoint:** `local:continuation/checkpoints/gate_handoff-1838549f69ca02ae.json`

### User

**Protected user instruction.** Carry this request unless an explicit attributed update supersedes it.

#gh:gh_sase-org__sase I want to add `research.<id>.plan` agent and `plan=true` to `#research_swarm`. See
the ^plans-in-research-swarms task in the ~/bob/sase.md file for context.

Can you help me implement this? Review the research_swarm_plan_companion__final.md file
in the research sidecar repo for context and inspiration before planning. I agree with
all of the requirements recommended in that research file (except for any sase memory
file changes, which should only be implemented if I approve them or explicitly asked for
them in this prompt), but keep in mind that you are responsible for planning and
splitting up this work appropriately.

Think this through thoroughly and create a plan using your `/sase_plan` skill. Choose and author the appropriate
tier, validate and revalidate until it passes, then submit it with `sase plan propose` (as the skill instructs)
before making any file changes.
 %m:@xlarge

### Checkpoint

- **Kind:** `gate_handoff`

### Assistant

<!--sase:budget-span:open:kind=checkpoint;id=1;checkpoint_ref=local%3Acontinuation%2Fcheckpoints%2Fgate_handoff-1838549f69ca02ae.json;covered=agent-delta%3A20261205081257%3Ac2ec78e842689a5c-->
Now the research file in the sidecar repo.

Still gathering context: I've read the task and example clips, and I'm now locating the research file in the research sidecar.

Found the research report; reading it in full now before exploring the plugin code.

Report read. Now opening the `sase-research-artifacts` plugin to verify the load-bearing claims against the code.

Verifying the plugin's test harness and the sase-side claims (queue-weight inheritance, link inlet, `#plan` built-in) before writing the plan.

Checking `%q` directive semantics to decide the planner's queue line precisely.

Checking whether any sase-repo docs describe the swarm topology (would need updating), then writing the plan.

Exploration done — every load-bearing claim in the report checks out. Writing the plan now: a single `medium` tale in the `sase-research-artifacts` plugin.

Validation passes. One last check on whether `test-wheel` is a guarded recipe, so the verification instruction is accurate.

`test-wheel` isn't guarded, so the bypass in the plan is unnecessary — fixing that line.

Revalidated. Proposing the plan.

The proposal is staged. Finishing through `/sase_final`.

I wrote the plan and submitted it for your review. It's a single-agent plan (tale, size `medium`), and it passed validation. Nothing gets implemented until you approve it at the plan gate. I haven't changed any repository files.

**Scope:** all the work is in the `sase-research-artifacts` plugin. Nothing changes in sase or sase-core, because this is macro composition rather than shared backend logic. It's one coherent change across overlapping files, so splitting it into an epic would only add coordination overhead.

**What the plan builds (the report's A1–A11):**
- **New inputs:** `plan` (default `false`) and `plan_model` (default `@xlarge`, not tied to `lead_model`) on `#research_swarm`.
- **New agent, `research.<id>.plan`:** it waits only on `.final`, never forks, and never turns on the linker, image or audio agents. No other agent waits on it.
- **Its own queue line, `_plan_queue`:** it keeps the swarm's capacity and priority but drops the `w=0.25` weight. I confirmed in sase that weight is passed on to gate turns and re-runs, while capacity isn't, so a planner at 0.25 would hand that weight to its follow-up plan gate and coding session.
- **Lead registration fix:** the lead now registers its report when the linker or the planner runs. The "do not create `<name>.md`" rule stays linker-only. The plan explicitly avoids the trap where widening the existing block would tell a lead both to create and not to create the file.
- **New `#research/plan` macro:** it holds the report's planner rules: find exactly one report, an honest "don't build" exit, open questions become plan decisions, memory changes default to no, a `derives-from` link back to the report, and it ends with `#plan`.
- **Tests:** `plan=false` must produce exactly the same prompts as today, and a full fan-out must produce 10 agents in a fixed order.
- **Docs and config:** README, `docs/macros.md`, `docs/configuration.md`, and the `research` tribe and `researchers` bucket descriptions.

**Where I departed from the report:**
- **`#research/plan` includes its own list of the awaited agents' registered reports.** So `%w:research.<id>.final #research/plan` also works on its own, as a one-line version of your manual follow-up. You can type it before the report's name exists, as you did in your example.
- **`CHANGELOG.md` isn't hand-edited,** because release-please generates it.

**Two decisions for you at approval, both defaulting to yes:**
- `lead_verdict_nudge`: with `plan=true`, the lead gets one sentence asking it to state a clear build / don't-build / not-yet verdict and give every open question a recommended default. This was the report's optional A11.
- `plugin_agents_md`: add `#research/plan`, and the already-missing `#research/audio`, to the plugin's `AGENTS.md` macro list. That file is hand-written; it isn't a SASE memory note. No SASE memory files are touched.

**Left out on purpose:** `plan_prompt`, `plan_auto`, a sase floor bump (that needs a plugin release first), the existing research-lineage bug bead `sase-15r`, and a test run on a real swarm after release, which is listed as a manual check for you.

The plan itself carries a `derives-from` link to the research report, the same lineage the new planner will add to its own plans.
<!--sase:budget-span:close:1-->

## Continuation Block `block:v1:a1b6c2a72ce51c032d5536cd241957a0`

- **Node:** `legacy-boundary:20261205082237:07a05eeb284a3905`
- **Kind:** `legacy_boundary`
- **Parents:** `agent-delta:20261205081257:c2ec78e842689a5c`
- **Content:** `compat:legacy-boundary:07a05eeb284a3905`

### Opaque Legacy Boundary

This source lacks recoverable continuation node provenance, so replay does not guess transcript turns from Markdown headings.

- **Source:** agent session `1k5` member `1k5--gate`
- **Reason:** source lacks a recoverable continuation node
- **Transcript:** `~/.sase/chats/202612/gh_sase_org__sase-ace_run-1k5__gate-20261205082237.md`

### Protected Legacy Content

**Protected.** This opaque snapshot is included within budget and is not reconstructed into guessed local turns.

````text
# Chat History - ace-run (1k5--gate)

- **TIMESTAMP:** 2026-12-05 08:25:11 EST
- **MODEL:** claude/opus
- **AGENT:** 1k5--gate

## Prompt

sase gate answer --id 4bee447c-7bf3-4f28-bb62-860b49623c38 --kind plan

## Response

# Tale ready for review: research_swarm_plan_companion.md

Gate state: answered
Reason: gate answered
Selected options: approve, commit

Branches:

- [x] Launch coder agent + Commit plan file to the plans sidecar (approve+commit)
- [ ] Reject (reject)
- [ ] Send Feedback (feedback)

Option results:

[
  {
    "id": "approve",
    "result": {
      "action": "approve",
      "commit_plan": true,
      "decided_by": "reviewer",
      "decided_via": "tui",
      "decisions": {
        "lead_verdict_nudge": true,
        "plugin_agents_md": true
      },
      "plan_archive_owner": "host",
      "plan_archive_protocol": "host_v2",
      "plan_archive_ref": "plan:202612/research_swarm_plan_companion.md",
      "plan_archive_state": "archived",
      "run_coder": true,
      "saved_plan_path": "/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/sase/repos/plans/202612/research_swarm_plan_companion.md"
    }
  },
  {
    "id": "commit",
    "result": {
      "action": "approve",
      "commit_plan": true,
      "decisions": {
        "lead_verdict_nudge": true,
        "plugin_agents_md": true
      },
      "run_coder": false
    }
  }
]

Output tail:

```text
$ commands/approve
{"action": "approve", "commit_plan": false, "decisions": {"lead_verdict_nudge": true, "plugin_agents_md": true}, "run_coder": true}
$ commands/commit
{"action": "approve", "commit_plan": true, "decisions": {"lead_verdict_nudge": true, "plugin_agents_md": true}, "run_coder": false}
```


````

## Continuation Block `block:v1:d40f24d36ec0db39a8eb62661921eeb3`

- **Node:** `agent-delta:20261205082538:3dd5e45474d8f092`
- **Kind:** `agent_delta`
- **Parents:** (none)
- **Content:** `local:continuation/records/agent_delta/agent-delta:20261205082538:3dd5e45474d8f092.json`

### User

**Protected user instruction.** Carry this request unless an explicit attributed update supersedes it.

%model:@medium
#gh:gh_sase-org__sase @plan:202612/research_swarm_plan_companion.md

The above plan has been reviewed and approved. Implement it now.

% macros_enabled:false
Reviewer decisions for this plan (final · reviewer via ACE):
- lead_verdict_nudge = yes (planner default: yes). Implement the "lead_verdict_nudge = yes" branch; ignore "lead_verdict_nudge = no". Context: "With plan=true, should the lead be asked to state its verdict plainly and default every open question?".
- plugin_agents_md = yes (planner default: yes). Implement the "plugin_agents_md = yes" branch; ignore "plugin_agents_md = no". Context: "Should the plugin's AGENTS.md macro list name `#research/plan` (and the missing `#research/audio`)?".
Implement only the branches selected above.
% macros_enabled:true

### Assistant

I’ll inspect the approved plan through the SASE artifact workflow, then trace and implement only the two selected branches. I’ll also check the project’s macro conventions and required validation guidance before editing.

The research companion confirms these are two optional additions to a larger approved implementation: the lead’s explicit verdict/default nudge and the plugin `AGENTS.md` macro-list update. I’m checking the approved plan artifact and opening the plugin checkout before editing so the changes follow its local rules.

The approved plan requires a pre-change expansion snapshot for the unchanged `plan=false` cases. This checkout has no virtualenv yet, so I’m setting up the plugin’s declared test environment first; then I’ll save that baseline and make the code, tests, and docs changes.

The environment setup is still building the linked Rust core extension; the Python dependencies installed successfully. I’m letting that build finish because the plugin’s macro expansion and verification use the same SASE bindings.

The extension build is active and compiling `sase_core` in release mode. That first local build is the slow part; once it completes, the expansion snapshot and repository edits can proceed quickly.

The release build is still making progress (`rustc` is actively compiling), so I’m using that time to map the existing expansion tests and packaging assertions. The source tree remains unchanged until I’ve captured the baseline.

The Rust compile remains CPU-bound and has not failed. I’m keeping the promised baseline step intact; it is important here because the main behavior requirement is that adding the new opt-in leaves every existing default expansion byte-for-byte the same.

The first release build has moved on to the Python binding link step. No tracked files have changed yet; once setup exits I’ll save the old expansions, then proceed directly with the implementation.

The binding build is still compiling several SASE Rust crates in release mode; CPU activity confirms it’s progressing. This is a first-time build cost for this checkout, rather than a failure in the plugin changes.

The release build is taking longer than the package installation itself because it must compile the local Rust extension. It’s still running; I’ll use the resulting environment for the baseline and required checks rather than switch to a different, potentially mismatched SASE install.

The setup completed. I’m capturing the four approved baseline variants now—defaults, explicit linker, image plus audio, and all researchers off—before touching any plugin files.

The baseline is saved, and the opt-in inputs, planner queue, lead registration/nudge, planner segment, and reusable `#research/plan` macro are in place. I’m checking that all four default-path expansions still match the saved baseline before adding the broader tests and documentation.

The default-path comparison passes for all four variants. The tests now cover the planner’s lead-only wait, default queue weight, registration paths, verdict nudge, and standalone report lookup. I’m finishing the docs and packaging coverage, then I’ll run the plugin checks from its guarded recipe.

The first focused run exposed two test assumptions: SASE stores an implicit queue weight as `None` (which means the default 1.0), and deferred artifact loops need one macro expansion before launch rendering. I adjusted those checks; the updated behavior remains “no explicit weight” as specified.

The guarded plugin check passed. The separate wheel contract is still running its fresh virtualenv install and entry point smoke test; I’m waiting for that packaging check to finish.

The wheel smoke test is compiling the linked SASE extension in its fresh Python 3.12 environment, which is the expected slow step for this packaging test. The earlier plugin lint and unit checks are green; this is the remaining required verification.

The fresh Python 3.12 wheel install is still in the Rust build stage and progressing. I’m letting the required wheel test complete; it checks that the new macro is included in both built distributions and discoverable after installation.

The wheel contract passed all four packaging tests. I’m doing a final diff review now, including wording checks for the planner’s default queue weight and the exact two reviewer-selected branches, before declaring the linked plugin changes.

The final `just fmt` pass triggered a small rebuild of the local Python/Rust binding after the wheel test’s Python 3.12 build. I’m waiting for that recipe to finish before starting the final guarded check.

Both final recipes are waiting on that binding rebuild; the build is active. I started the formatting and guarded-check commands together, so they’re sharing the same rebuild. I’m letting them settle and will verify both exit statuses before finalizing.

The rebuild is still active, now past the three minute mark, with no errors reported. Once it exits, the already-tested wheel artifact remains valid; these final runs are checking formatting and the non-wheel suite after the last documentation and assertion edits.

Final formatting passed and the guarded check succeeded after the last edits. I’m cleaning up the temporary baseline and reading the host’s finalizer context now; this linked repository will be included in the turn’s commit declaration as required by the SASE workflow.

Implemented the approved plan in the plugin. The planner is opt-in, reads the lead’s registered report, waits only on `.final`, and proposes through `#research/plan`. With `plan=true`, the lead states its verdict and recommends defaults for open questions. The plugin’s [AGENTS.md](/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/sase/repos/linked/sase-research-artifacts/AGENTS.md) now lists both `#research/plan` and `#research/audio`.

The default expansions remained byte-identical across four baseline variants. Verification passed: 130 focused tests, `sase tool run check`, and all 4 wheel contract tests. The final declaration was accepted; the host will commit the plugin changes after this turn.

---

%macros_enabled:true
# New Query

 I don't think this worked right. Compare the `research.7y.plan` sase
agent with the `research.7y.final.w0` sase agent on my apollo machine, for example. Is
this something we can/should fix? If so, use your /sase_plan skill to plan the appropriate changes. %m:@xlarge

## Response

I'm going to SSH into apollo to pull the `research.7y.plan` and `research.7y.final.w0` transcripts so I can compare them.

Confirmed: the planner's plan carries the `links: derives-from` entry and w0's doesn't. Now I'm finding where `sase plan propose` raises the cutover error to see why a links entry trips it.

I'm tracing which part of the `sase plan propose` code path validates or writes the plan's `links:` entry, so I can see why that entry makes the whole proposal fail.

Only those four call sites in `checks_artifact_links.py` are affected. Next I'm opening the research plugin to read the exact step-8 lineage wording in `#research/plan`.

I've located the existing cutover and import tests. Last check is for a propose-with-`links:` test, then I'll write the plan.

I have what I need. Writing the plan: a single-agent tale, size `medium`, covering the sase cutover fix plus the small `#research/plan` fallback in the plugin.

Validation passes. Before proposing, I'm spot-checking a few names the plan relies on: the doctor function, the `publication_store` test usage, and the plugin README sentence.

All references check out. Proposing the plan.

Yes, this should be fixed, and it isn't a problem in the planner's own logic. `research.7y.plan` did everything right until the last step, and `sase plan propose` refused it because of a false alarm in sase. I've submitted a plan for the fix. It's waiting for your review, and I haven't changed any files.

**What happened**
- Both agents started at the same time from the same report. Each wrote an epic plan that passed validation, and the planner's version also checked the report against three repos.
- The planner's propose failed twice with "artifact-link cutover is incomplete … resume with `sase artifact link import-indexes --apply …`". It then asked you whether to apply that fleet-wide cutover. w0's propose went through.
- **The one difference:** the planner's plan has the `derives-from` link back to the report that `#research/plan` adds, and w0's plan has no links. A plan with links runs sase's cutover check before it can be proposed.
- **That check is wrong.** The planner's bob-cli workspace never cloned the research sidecar, because the planner reads the report with `sase artifact read`. sase treats an uncloned sidecar as "no marker" and reports the cutover as half-applied.
  - The cutover is actually complete: a bob-cli workspace that has research cloned reads `imported`, and so do apollo's background clones.
  - w0 only got through because it had run `sase repo open research` and its plan had no links.
- **It isn't specific to apollo.** This sase workspace on athena, which has no research clone, gives the same false result. `sase doctor` reports it as an error and suggests the same `--apply` command.

**What the plan fixes** (a single-agent plan, size `medium`, mostly in sase plus a small change to the research plugin; no sase-core change)
1. **The check itself:** a sidecar that isn't cloned in the workspace no longer counts toward the cutover state. A sidecar that's present but has no marker still fails as it does today.
2. **Protecting existing links:** a sidecar that isn't cloned never counts as proof that a link was deleted, and sase never creates its folder. Without this, fixing the check could let link maintenance in a workspace drop the research sidecar's links.
3. **Two misleading messages:** `import-indexes` preview will say "already imported" instead of always suggesting `--apply`. `sase doctor -j` will stop printing `next_steps` one character at a time in four checks.
4. **The planner:** `#research/plan` step 8 will drop its optional `derives-from` link whenever proposing fails because of it, and propose again. It will also never run or offer artifact-link migration commands.

**What to do on apollo now**
`research.7y.plan` is still waiting on your answer to its question. Choose **"Stop; do not propose yet"**, since w0 already produced that plan and created the epic.
- **"Apply the cutover"** has nothing to do, because the cutover is already complete.
- **"Just re-propose"** would fail the same way, because the next agent inherits the same workspace without the research clone.
