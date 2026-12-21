- **AGENTS:**
  - [bbugyi200.athena.sase-21s.8](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-21s.8.md)

%queue(weight=1) #fork:sase-21s.8--plan %model:grok-4.6@xhigh

%macros_enabled:false

# Monitored command finished

**Command:**

```text
ssh apollo /home/bryan/.local/share/sase-21s8-measure/wrapper.sh
```

**Directory:**

```text
/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10
```

|              |                                                                                                                                                                                                               |
| ------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Outcome**  | COMPLETED — exit 0                                                                                                                                                                                            |
| **Started**  | 2026-12-21T19:07:11.693388+00:00                                                                                                                                                                              |
| **Finished** | 2026-12-21T19:10:10.591515Z                                                                                                                                                                                   |
| **Elapsed**  | 1m 20s of a 3h 0m 0s budget                                                                                                                                                                                   |
| **Output**   | 24 KiB · evidence refs: `file:monitor-diagnostic-manifest:57sxfzsbxrq4`, `file:monitor-retained-log:57sxfzsbxrq4` · raw output omitted: `facts_only` · full log: `sase monitor show 57sxfzsbxrq4 --all-lines` |

**Why this was monitored:** Matched cache-off vs cache-on research fan-out on Apollo for
sase-21s.8

## Continuation checkpoint

- **Ref:** `local:continuation/checkpoints/monitor_start-47cd47e86be8aee8.json`

**Checkpoint (JSON):**

```text
{
  "kind": "monitor_start",
  "payload": {
    "command": "ssh apollo /home/bryan/.local/share/sase-21s8-measure/wrapper.sh",
    "cwd": "/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10",
    "member_agent_name": "sase-21s.8--mon",
    "monitor_id": "57sxfzsbxrq4",
    "next_output": "auto",
    "parent_node_ids": [
      "agent-delta:20261221091756:daf6209c8abb0139"
    ],
    "project_name": "gh_sase-org__sase",
    "request_fingerprint": "sha256:addcb4da4dc85c25048f62df907066ab24ac32a7735cf99e77e8772e70e4a7a9",
    "starter_agent": "sase-21s.8--plan",
    "starter_artifacts_dir": "/home/bryan/.sase/projects/gh_sase-org__sase/artifacts/ace-run/202612/21/20261221091756"
  },
  "recorded_at_epoch": 1797880130.277582,
  "schema_version": 1
}
```

## Your next action

Complete sase-21s.8 after the Apollo matched fan-out. You inherit this session; the bead
is already in_progress and assigned. Do not sase bead open it. Do not close the parent
epic sase-21s or any ancestor. Do not create beads; record discovered work as
`sase bead note sase-21s.8 'PROPOSED FOLLOW-UP: ...'`. Honor the epic DECISIONS from
`sase bead read sase-21s.8` (apollo_floor=gib20, mirror_limits=cap_ttl,
off_switch=new_key, cache_root=xdg_cache, corpus-before-mechanism). Open repos with
`sase repo open` and read AGENTS.md before editing: chezmoi, tailnet,
sase-research-artifacts.

1. Read `/home/bryan/.local/share/sase-21s8-measure/results.json` and `wrapper.log` on
   Apollo (`ssh apollo cat ...`). Also read snapshot-*.txt. Parse the verdict.

2. If results.json is missing, or has error/traceback and no usable arms/verdict, this
   measurement did not finish. Diagnose from the log. If a one-agent harness fix can
   finish it, fix measure.py/wrapper.sh on Apollo, rerun the wrapper (use /sase_monitor
   if long), then continue from the new results. If it still cannot finish in one agent,
   author a child epic whose phases each fit one coder and whose land agent closes
   sase-21s.8; leave a remaining-work note. Do not close sase-21s.8 without a recorded
   verdict.

3. If budget.ok is false, shrink the corpus (keep two concurrent numbered workers,
   cache-off then cache-on, one repeated gh: repo, one one-off, and research) until
   estimated standalone peak plus 1 GiB fits above the 20 GiB floor, rerun, then
   continue. Isolated homes only; never write live global config.

4. Record UTC times, versions, settings, revisions, git 2.43.0 / CVE-2024-32020 status
   (proceed; same-user mirrors), inode-deduped worktree/git/mirror bytes (mirror charged
   to cache-on), warm research seconds, fsck, historical blob, origins, alternates, pack
   hardlinks, and the verdict in
   `sase/repos/external/projects/tailnet/apollo/git-clone-sharing-YYYY-MM-DD.md` using
   the UTC date from results.started_utc. Index that page in the tailnet README
   documentation table immediately after the Apollo disk cleanup 2026-12-20 row. Match
   existing dated-page tone.

5. Overlay keep/rollback in linked chezmoi `home/dot_config/sase/sase_apollo.yml`:
   - Pass (`verdict.passed` true): keep
     `workspace.git_mirror_cache_max_bytes: 10737418240`. Do not set
     `git_mirror_cache: false`. Cache stays default true.
   - Fail: set `workspace.git_mirror_cache: false`, keep the 20 GiB floor, keep the 10
     GiB cap line or leave it (false vetoes the cache), and record why
     (`decisions:corpus-before-mechanism`). The cap line may already be committed from
     the previous turn. After the overlay decision, check Apollo chezmoi source for
     unrelated local changes, then `ssh apollo` with PATH
     `~/.cargo/bin:~/go/bin:~/.local/bin` and run
     `/home/bryan/go/bin/chezmoi update -a --force`. Verify with `sase config layers`
     and `sase config show -k workspace` on Apollo. Other hosts stay at floor 0.

6. Append the result to `tailnet-2` and `tailnet-3c` via
   `sase bead note -P tailnet tailnet-2 '...'` and the same for tailnet-3c. Name
   sase-21s.8 and the research label. Do not close those beads.

7. Propose snapshot or research sparse-checkout only if
   `verdict.worktree_dominates_residual` is true, as a PROPOSED FOLLOW-UP on sase-21s.8.

8. Remove only owned disposable fixtures: the isolated `home-off`/`home-on` trees and
   helper scripts under `/home/bryan/.local/share/sase-21s8-measure`. Do not delete live
   `~/.config/sase`, live `~/.cache/sase/git-mirrors`, or other hosts' files. You may
   keep results.json until the tailnet page is written, then remove the BASE dir.

9. In the tailnet repo run README checks, focused Prettier on changed markdown, and
   `git diff --check`. Watch exact-SHA CI after the host commit
   (`decisions:ci-two-speed-split`). Use /sase_monitor for the CI wait. Run
   `sase tool run check` in tailnet (guarded recipe).

10. Before close: `sase bead epic-symbols sase-21s.8`. If leftovers remain, resolve or
    re-key them. Then
    `sase bead close sase-21s.8 --note "<what you verified: SHAs, overlay keep or rollback, peak bytes, warm times, fsck, blob, origins>"`.

11. End through /sase_final with commit decisions for every repo you edited (tailnet,
    chezmoi if overlay changed). bead_action close on the primary only when sase-21s.8
    is fully done; keep otherwise. Never close sase-21s.

Governing pass criteria: lower cache-on peak than standalone; warm research opens
single-digit seconds; git fsck --full and historical blob after deleting the test cache;
distinct refs/indexes, correct origins, no alternates, shared pack inode on cache-on; no
new inventory issues. %macros_enabled:true
