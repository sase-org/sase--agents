# Chat History - ace-run (sase-1xe.1--plan)

- **TIMESTAMP:** 2026-12-12 10:21:50 EST
- **MODEL:** claude/opus
- **AGENT:** sase-1xe.1--plan

## Linked Chats

- **1. --plan** — `~/.sase/chats/202612/gh_sase_org__sase-ace_run-sase_1xe_1__plan-261212_101102.md`
- 2. --code — `~/.sase/chats/202612/gh_sase_org__sase-ace_run-sase_1xe_1__code-261212_101102.md`

**Plan:** /home/bryan/.sase/plans/202612/capture_privacy_gate.md


## Proposed Plan Preview

*Plan submitted for review.*

**Plan file:** `/home/bryan/.sase/plans/202612/capture_privacy_gate.md`

> - **PARENT:**
>   [202612/ready_bug_beads_sequential_fix.md](202612/ready_bug_beads_sequential_fix.md)
> - **BEAD:** sase-1xe.1
> # Plan: Private Prompt Captures Never Reach a Public Sidecar
> Phase bead `sase-1xe.1` (`capture_privacy`) of epic `sase-1xe`, fixing task bead
> `sase-1wz`. Parent plan: `plan:202612/ready_bug_beads_sequential_fix.md`. Its settled
> decisions are `capture_policy = public_evidence` and `published_audit = yes`. Implement
> only those branches.
> ## The defect
> Launching an agent copies each referenced local file into

*See full plan file for details.*

## Prompt

#gh:gh_sase-org__sase
%id(sase-1xe.1, bead=sase-1xe.1)
%clan(sase-1xe, tribe=epic, summary_script=sase_clan_summary_epic)
%model:@large
%auto
Can you complete the work for bead sase-1xe.1? The bead is already reserved for you and assigned to your agent
name: it was set to status=in_progress before you started reading this, either by the `sase bead work` launch
checkpoint or by the runtime promoting an ad-hoc wait-time claim. Do not set the status by hand. If the host
notice says the bead was already closed when this run started, the run is attached to the closed bead. Only the
host notice tells you that; if `sase bead read` shows a closed bead and no host notice said so, you copied the
wrong ID — re-copy `sase-1xe.1` from this prompt before concluding anything. Check
whether the earlier work landed before redoing anything. Only when the host notice said the bead was already
closed and the work is genuinely unfinished, run `sase bead open sase-1xe.1` first. Otherwise never run
`sase bead open` on your own bead: it demotes an `in_progress` bead back to `open`. To view a bead, run
`sase bead read sase-1xe.1 -r "<why you need this bead>"`. Read its
description and design file with `sase bead read sase-1xe.1 -r "Need the phase scope and design file"`, do the work, and close only this bead with
`sase bead close sase-1xe.1 --note "<what you verified>"`. Honor the epic's DECISIONS shown by
`sase bead read`; they are final, and only memory notes they authorize may be edited. Before closing, run
`sase bead epic-symbols sase-1xe.1`. If this phase still has `--epic-symbol` entries, resolve each symbol or
re-key the Justfile line to a still-open bead (the parent epic or a later phase). `sase bead close` refuses while
leftovers remain; they go stale the instant this phase closes and turn unrelated agents' `just check` red. Closing
an assigned phase bead is unaffected by the parent-close descendant guard. Do NOT close the parent epic or any ancestor plan bead. Any instruction in a phase
description or child plan to close an ancestor is preparation and evidence for that ancestor's land agent, not
authorization for a phase worker. Do not create beads yourself: record discovered follow-up work as a
`PROPOSED FOLLOW-UP:` entry via
`sase bead note sase-1xe.1 'PROPOSED FOLLOW-UP: <one-line summary — detail>'`; the epic's land agent triages
these into task beads. A check failure that reproduces identically on the clean base tree does not keep this bead
open: record it as a `PROPOSED FOLLOW-UP:` entry (citing any task bead that already tracks it) and close anyway;
nothing relaunches a phase left open. Before planning, check the phase's notes: if an earlier agent already
worked this phase and left it open with recorded remaining work, that remainder did not fit one agent, so author
a child epic whose phases each fit one coding agent and whose land agent closes this phase instead of another
single-agent tale unless one coder can clearly finish everything left.
Think this through thoroughly and create a plan using your `/sase_plan` skill. Choose and author the appropriate
tier, validate and revalidate until it passes, then submit it with `sase plan propose` (as the skill instructs)
before making any file changes.


## Response

I'll read the core code paths now.

The main code paths are read. Next I'm checking the protection ledger, the manifest wire format, the existing tests, and the real sidecar data, so the plan covers both publish barriers.

The current manifest wire drops unknown fields, so recording provenance needs a small sase-core change. Next I'm checking the remaining consumers, the ledger, and the CLI and doctor surfaces.

The design is settling. One last check: whether the shared Git-evidence helper can be fooled by clean filters such as git-crypt. After that I'll write the plan.

I've written and staged a plan for `sase-1xe.1` (the `sase-1wz` privacy leak), and it's waiting for your approval. No code has changed, and the bead stays in progress. It's a medium tale, small enough for one coding agent.

**Rule:** a file captured from a prompt is published only if one of these holds:
- The agents sidecar is verified private.
- The file's exact bytes are already public on the default branch of a verified-public repo.

Everything else stays on this machine, including binaries and anything that can't be checked. Text must still pass the secret scan. The rule applies at both publish steps, so files captured before the fix are covered too.

**Found while planning:**
- **Encrypted files could leak:** the existing "already public" check can be fooled by git-crypt-style files, which are encrypted in Git but plaintext on disk. I confirmed this in a scratch repo. The fix also covers bead attachments, which use the same check.
- **HTTP 403 counts as "private":** a rate limit or proxy error could therefore have allowed publishing. The plan treats 403 as unknown.
- **sase-core needs a small change:** today's attachment rules can't express this policy, and the capture manifest drops fields it doesn't know.

**What you'll see:**
- The launch notice will say, for each `@file:` capture, whether it is publishable or stays on this machine.
- A new deep `sase doctor` check will count files already published that the new rule would have withheld. The detailed list goes only to a private file, and nothing is deleted.

**Limits:**
- Your other machines stay unprotected until they run the updated sase.
- An unmodified tracked file is withheld if its repo's default branch now has a newer version of it.
- Plain `@path` references will be withheld by the same rule, but still without a launch notice. The plan records that as a follow-up.
