# Chat History - ace-run (research.6w.gem)

- **TIMESTAMP:** 2026-12-15 12:37:11 EST
- **MODEL:** agy/gemini-4-neon-xhigh
- **AGENT:** research.6w.gem
- **PROMPT:** `~/.sase/multi_prompts/202612/gh_sase_org__sase-multiprompt-261215_121823.md`

## Prompt

%id(gem, clan=research.6w)
%m:agy/gemini-4-neon-xhigh %q(1.5x, w=0.25)
#gh:gh_sase-org__sase 
You are researcher gem in a 5-researcher swarm.
The other researchers, `research.6w.cdx`, `research.6w.cld`, `research.6w.grk`, `research.6w.mus`, are independently investigating the same request and will write their own self-named reports ending in `__cdx.md` and `__cld.md` and `__grk.md` and `__mus.md`. Your report will end in `__gem.md`.

Conduct your research independently and form your own conclusions. Do NOT attempt to
locate, open, read, or otherwise consult the other researcher's report from this swarm,
even if it becomes available before you finish. Do not obtain that peer's findings
indirectly through its chat transcript, summaries, or requests to the peer. You may
independently use the same external sources, shared input material, and unrelated prior
research. You may check filenames or file existence to avoid overwriting your own
output, but do not inspect the peer's report contents. If you encounter its filename,
leave the report alone. The lead researcher will read every report and synthesize their
findings after you have all finished.

I want to work the ^coders-must-commit-or-var task in the ~/bob/sase.md file.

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

Research for `^coders-must-commit-or-var` is complete. The full report is written to [coders_must_commit_or_var__gem.md](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_19/sase/repos/research/202612/coders_must_commit_or_var__gem.md), registered as durable artifact `file:explicit:8e4343874d85c4417dbf6d3f` (`research:202612/coders_must_commit_or_var__gem.md`), and submitted through `sase final submit`.

### Verdict & Critique

The core idea is strongly worth implementing: today `builtin@commit` only triggers on dirty checkouts, so a coder exiting with a clean tree finishes silently as `DONE` / `✅ Complete`. In epics, a zero-commit phase can even run `sase bead close`, append a `"method": "sdd_commit"` entry to `commit_results.json`, and unblock downstream waves while `failed_close_recovery` skips clean-tree runs.

Six adjustments to the original requirements are justified by SASE's architecture:

1. **Surface *explained* zero-commits prominently:** Requiring `NO_COMMIT_REASON` catches *unexplained* zero-commits, but an agent that sets `NO_COMMIT_REASON` still renders as plain `DONE` / `✅ Complete` with the variable buried in ACE's right detail pane and below the fold in Telegram. Promote it to an amber ACE Agents-list row chip (`⊛⊘ no-commit`), a Telegram `✅⚠️` / `⚠️ No commit:` callout, and an automatic `NO COMMIT:` note on the assigned bead for `bd/land_epic` to verify.
2. **Enforce over the coder session span and exempt staged handoffs:** Under `decisions:handoffs-end-through-host-completion`, staged handoffs (`gate`, `questions`, `monitor`, `pipe`, `plan`) run finalizers fail-closed. Exempt turns with `context.handoff`, propagate `%final` across inheriting follow-up turns (`turn_routing_prefix`, `create_followup_artifacts`, pipe successors), and credit qualifying non-SDD commits from earlier turns in the same commit-expected session span (stopping before non-`expect_commit` turns such as planner→coder boundaries).
3. **Live pre-exit check in `sase final context` — no edit-forbidden recovery turn:** Expose a top-level `commit_expectation` object in `sase final context -f json` (mirroring `unscanned_writes` in `/sase_final` Step 2) so the live agent sees an unsatisfied expectation while it can still edit or stage a handoff. If it exits anyway without committing or setting `NO_COMMIT_REASON`, fail closed immediately (`expected_commit_missing`) instead of invoking an edit-forbidden `declaration_recovery` turn that would coerce excuse fabrication.
4. **Replace "fix or gate" with an anti-gaming 3-rung ladder:** Distinguish `/sase_gate` (command-backed approval) from `/sase_questions` (design/scope ambiguity), and explicitly forbid cosmetic commits made merely to satisfy the check as well as placeholder reasons (`"none"`, `"n/a"`).
5. **Use `expect_commit: false` (default `true`) on both epic phases and tales:** Avoids naming collision with `sase init --no-commit` and eliminates an asymmetry with operational tales; persist it in `sase-core` (`PlanPhaseWire`, `IssueWire`, `PhaseAssignmentWire`) alongside `size` and `model`.
6. **Close edge-case leaks:** Exclude `method == "sdd_commit"` (and `beads` sidecar commits) from qualifying commits, exempt upheld `builtin@commit` deferrals (`status == "deferred"`) and truthy `%repeat` `STOP`, and extend `failed_close_recovery` to reopen run-owned bead closes on `expected_commit_missing`.

### Recommended Solution

Add a non-default built-in finalizer provider **`builtin@expect_commit`** (instance `expect_commit`, `after: [commit]`, `max_attempts: 1`, `refusal: fail`), enabled via `%final:expect_commit` on tale coders, epic phases (unless `expect_commit: false`), standalone task workers, `#coder`, `#fix_hook`, `#make_mentor_changes`, and (optionally) `#commit`/`#propose`/`#pr`, leaving `bd/land_epic`, planners, research, review, and Q&A agents unaffected.

Full codebase touchpoints, comparison against manifest-based submission (`Option B`), adjudication flow, instruction placement, and four open decisions (rollover macro opt-in, `%repeat` `STOP` exemption, pure `sase var` vs. manifest hybrid, and automatic bead notes) are in [coders_must_commit_or_var__gem.md](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_19/sase/repos/research/202612/coders_must_commit_or_var__gem.md).
