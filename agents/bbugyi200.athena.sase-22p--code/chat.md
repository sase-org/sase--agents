# Chat History - ace-run (sase-22p--code)

- **TIMESTAMP:** 2026-12-21 23:22:37 EST
- **MODEL:** claude/opus
- **AGENT:** sase-22p--code

## Prompt

%model:@small
#gh:gh_sase-org__sase
@plan:202612/opened_project_memory_hint.md

The above plan has been reviewed and approved. Implement it now.


## Response

I'll read the approved plan first.

I'll keep commands short and run independent parts at the same time. Next I'll load the code, tests, docs and required memory notes together.

Now the handler change. I import `sase.memory` lazily because it costs about 115 ms, so opens of repos without an `AGENTS.md` don't pay for it.

The live forms match the plan. Next, the tests, plus the actual note read that the hint suggests.

All 65 tests pass, and both command forms print the tailnet note. Next is `just fix`, then I'll look at the final diff.

`run` is an alias in this shell, so I'll run this as a bash script.

The full check passed (rc=0), including symvision, the docs build and the scoped tests. Now I'll see whether the stale-sibling symvision problem is already on file.

`sase repo open` now tells agents to read the opened repo's `AGENTS.md` before anything else, and gives a working command for that project's reference notes. The full `sase tool run check` passed. The commit is submitted and lands when this turn ends, and `sase-22p` has its return recorded and is closed.

**What agents see on stderr** (stdout is still only the path):

| Opened repo | Hint |
| --- | --- |
| `tailnet` (registered, has memory) | Read `AGENTS.md`, then `sase memory read -p tailnet <note> -r "<why>"` |
| `chezmoi` (has memory, not registered) | Read `AGENTS.md`, then a command that reads notes from the opened checkout |
| `sase-core` (no `sase/memory/`) | Read `AGENTS.md` only |
| `sase`, your own checkout | Nothing, from the root or a subdirectory |

I ran each of these live. Both command forms printed tailnet's `fleet_alerting.md`. The `-p` form appears only when the registered project has the same git origin, so `gh:someone-else/tailnet` can't point agents at your notes.

The `sase_repo` and `sase_memory_read` skill templates, the CLI help and the workspaces reference page now say the same thing.

**Your step after landing:** the deployed skills keep the old wording until you run `sase skill init --force` from a clean, landed tree.

**To check it yourself:** once your installed `sase` includes this commit, run `sase repo open tailnet -r "Check memory hint"` from a sase workspace.

The first check run failed on something unrelated: symvision was reading an outdated cached copy of `sase-bob`. Opening `sase-bob` in the workspace fixed it. That bug is already tracked as `sase-20b`, so I added this case there.
