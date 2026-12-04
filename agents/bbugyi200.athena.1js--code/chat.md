# Chat History - ace-run (1js--code)

- **TIMESTAMP:** 2026-12-04 06:28:42 EST
- **MODEL:** muse/muse-spark-1.3-contributor
- **AGENT:** 1js--code

## Prompt

%model:@medium
#gh:gh_sase-org__sase @plan:202612/sudo_agent_mutable_executable_guard.md

The above plan has been reviewed and approved. Implement it now.

%macros_enabled:false
Reviewer decisions for this plan (final · reviewer via ACE):
- custom_programs = two_request (planner default: two_request). Implement the "custom_programs = two_request" branch; ignore "custom_programs = system_only". Context: "Should /sase_sudo teach a two-request install-then-run pattern for agent-authored programs?".
Implement only the branches selected above.
%macros_enabled:true


## Response

Implemented the approved `sudo_agent_mutable_executable_guard` plan (`two_request` branch).

What changed:
- [snapshot.py](/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/src/sase/sudo/snapshot.py): ownership- and directory-aware guard. Rejects argv[0] that is writable, owned by the requesting user, or replaceable through a writable/owned parent dir (sticky-bit exempt when the child isn't owned). Kernel-style symlink resolution, 40-hop cap → snapshot error, hashes the resolved file. Same `agent_writable_executable` code plus remedy text.
- [gate.py](/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/src/sase/sudo/gate.py) + [presentation.py](/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/src/sase/notification_gates/presentation.py): public `MAX_GATE_TITLE_LENGTH` and `fit_gate_title`; sudo titles elide the path's left side (`Sudo request: …/tail (+N)`), keeping basename and count.
- [transaction.py](/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/src/sase/gate_turn/transaction.py): both gate-publication failure sites now record `gate creation failed: <code: message>` (one line, ≤240 chars), still re-raising.
- [sase_sudo.md](/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/src/sase/macros/skills/sase_sudo.md) + [sudo.md](/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/docs/reference/automation/sudo.md): new argv[0] rules, rejection-is-policy, direct-commands preference, and the `two_request` install-root-owned-then-run pattern; docs updated in contract, rejection list, and hash-binding section plus title-elision note.
- Tests: new [test_sudo_snapshot_guard.py](/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/tests/test_sudo_snapshot_guard.py) (fake-fs seams + real-fs incident regression), gate-request/title cases, `fit_gate_title` unit, gate-failure-reason unit + publish integration, skill-text assertions; fake SSH snapshot mirrors owned/parent checks.

Verification observed: `sase tool run check` (run `2081416c2126650c8ef7e80d2071dfe5`) reached `STATE succeeded`, `EXIT 0`; targeted suites pass (157 tests across snapshot/gate/presentation/publisher/skill/detach files, plus 21 sudo acceptance/core tests); `ruff`, `mypy`, and `symvision` clean. Final declaration submitted (commit, main repo).
