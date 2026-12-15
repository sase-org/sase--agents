# Chat History - ace-run (sase-1yu.6)

- **TIMESTAMP:** 2026-12-15 16:31:02 EST
- **MODEL:** claude/opus
- **AGENT:** sase-1yu.6

## Prompt

%auto
#gh:gh_sase-org__sase
%id(6, clan=sase-1yu, bead=sase-1yu.6)
%model:@medium
%w(sase-1yu.3, for_epic=false)
%w(bead=sase-1yu.3)
Can you complete the work for bead sase-1yu.6? The bead is already reserved for you and assigned to your agent
name: it was set to status=in_progress before you started reading this, either by the `sase bead work` launch
checkpoint or by the runtime promoting an ad-hoc wait-time claim. Do not set the status by hand. If the host
notice says the bead was already closed when this run started, the run is attached to the closed bead. Only the
host notice tells you that; if `sase bead read` shows a closed bead and no host notice said so, you copied the
wrong ID — re-copy `sase-1yu.6` from this prompt before concluding anything. Check
whether the earlier work landed before redoing anything. Only when the host notice said the bead was already
closed and the work is genuinely unfinished, run `sase bead open sase-1yu.6` first. Otherwise never run
`sase bead open` on your own bead: it demotes an `in_progress` bead back to `open`. To view a bead, run
`sase bead read sase-1yu.6 -r "<why you need this bead>"`. Read its
description and design file with `sase bead read sase-1yu.6 -r "Need the phase scope and design file"`, do the work, and close only this bead with
`sase bead close sase-1yu.6 --note "<what you verified>"`. Honor the epic's DECISIONS shown by
`sase bead read`; they are final, and only memory notes they authorize may be edited. Before closing, run
`sase bead epic-symbols sase-1yu.6`. If this phase still has `--epic-symbol` entries, resolve each symbol or
re-key the Justfile line to a still-open bead (the parent epic or a later phase). `sase bead close` refuses while
leftovers remain; they go stale the instant this phase closes and turn unrelated agents' `just check` red. Closing
an assigned phase bead is unaffected by the parent-close descendant guard. Do NOT close the parent epic or any ancestor plan bead. Any instruction in a phase
description or child plan to close an ancestor is preparation and evidence for that ancestor's land agent, not
authorization for a phase worker. Do not create beads yourself: record discovered follow-up work as a
`PROPOSED FOLLOW-UP:` entry via
`sase bead note sase-1yu.6 'PROPOSED FOLLOW-UP: <one-line summary — detail>'`; the epic's land agent triages
these into task beads. A check failure that reproduces identically on the clean base tree does not keep this bead
open: record it as a `PROPOSED FOLLOW-UP:` entry (citing any task bead that already tracks it) and close anyway;
nothing relaunches a phase left open. Before planning, check the phase's notes: if an earlier agent already
worked this phase and left it open with recorded remaining work, that remainder did not fit one agent, so author
a child epic whose phases each fit one coding agent and whose land agent closes this phase instead of another
single-agent tale unless one coder can clearly finish everything left.

## Response

I'm reading the epic plan and the code the earlier phases added. Next I'll add the `sase final context` advisory and update the skills and docs.

The guidance phase has to use `parse_no_commit_reason` to validate the live reason, which also clears this phase's epic-symbol entries. I'm reading the skill sources and docs next.

I'm reading the sase-core projection so the live advisory uses the same precedence rules as settlement.

Core already treats a staged handoff as `pending` and a dead chain as `unexplained`. Next I'm checking how dirty repositories, including the beads sidecar, show up as obligations in the live context.

I'm tracing how `sase final context` prints its payload so the new advisory shows up in both text and JSON output.

Now the read-only ledger helper in the settlement module:

Next, wiring it into `_declaration_context.py`:

Now the pretty (non-JSON) rendering of `sase final context`:

Next, the skill sources. First `/sase_var`:

Now the one-line `/sase_final` addition:

Now the reference docs:

Attribute anchors only work on headings here, so I'll make that a heading:

Now the `bd/land_epic` audit sentence (`land_epic_audit = yes`):

Now tests. I'm looking for existing `publish_final_context` tests to base an end-to-end case on:

I'll base the end-to-end case on the existing `clean_state` helpers. Writing the advisory test file:

All 20 pass. My module now uses `parse_no_commit_reason` and `NoCommitReasonCheck` in production code, so I'm removing this phase's two `--epic-symbol` entries from the Justfile:

The skill diff preview only shows unrelated wrapping noise. Deploying waits until this lands, as the generated-skills note requires. Now reviewing the formatted diff:

Two symvision tweaks: make the reason-command constant private, and use `COMMIT_EXPECTATION_ADVISORY_FIELD` in production instead of a string literal.

Running `just fix` again, then the full `sase tool run check` gate inline:

Now closing the bead:

Phase sase-1yu.6 is finished, and the declaration is in with `bead_action: close`. The host closes the bead after it commits. Closing it myself with `sase bead close` was refused because origin/master still lists this phase's two `--epic-symbol` rows. My Justfile change removes them, so the host close should go through once it lands. I left a verification note on the bead.

**What changed**
- **Advisory:** `sase final context` now adds a top-level `commit_expectation` block next to `unscanned_writes` (new `src/sase/finalizers/commit_expectation_advisory.py`). It doesn't change the context digest or `submission_required`. It shows up only when all of these hold:
  - the `expected_commit_policy` flag is on
  - the agent was stamped as expected to commit, not opted out
  - the tree has no dirty repository that would be committed (beads and plans sidecars don't count)
  - no handoff is staged
  - no commit or upheld deferral exists in the assignment's turns so far
- **What the block says:** with no reason, or an invalid one, it reports `satisfied: false`, says what's wrong, and gives the steps in order: fix and verify with `just check`, gate or ask questions if blocked, and only then run `sase var set NO_COMMIT_REASON='<kind>: <detail>'`. With a valid reason it reports `satisfied: true`, plus any warning such as "already_done but the bead is still open". The plain-text output of `sase final context` shows it too.
- **Earlier turns:** I added a small read-only helper to the settlement module so a commit from an earlier turn in the same assignment counts, even when no metadata link points to that turn.
- **Guidance:**
  - `NO_COMMIT_REASON` is documented next to `STOP`, with the kinds and good and bad examples, in the `/sase_var` skill source and `docs/reference/agents/output-variables.md`.
  - The advisory is described in `docs/reference/config/finalizers.md`.
  - `/sase_final` gains one line: follow the block's `action` when it is unsatisfied.
  - `bd/land_epic` now tells landers to audit `NO COMMIT` child notes (your `land_epic_audit = yes` decision).

**Verification**
- The new `tests/test_commit_expectation_advisory.py` has 20 tests, covering both flag states and each case where the block should or shouldn't appear. They pass, and so does the updated `tests/test_bead_macro_tags.py`.
- `sase tool run check` passed every lint stage. Its full test run had 66,244 passed and 1 failed: `test_run_host_registers_for_its_lifetime_and_removes_on_exit`, the known flake tracked by sase-1vm. It passed 3 of 3 times on its own.

**Follow-ups noted on the bead for the land agent**
- The block stays silent for any staged handoff. So a clean agent that starts a monitor with no follow-up and no prepared completion gets no warning, yet later settles as unexplained.
- The installed `/sase_var` and `/sase_final` skills stay stale until `sase skill init --force` runs from a clean tree after this lands. I didn't deploy them, because deploying unlanded skill sources isn't allowed.
- A corroboration entry for the sase-1vm flake.
