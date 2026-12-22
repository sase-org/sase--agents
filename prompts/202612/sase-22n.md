- **AGENTS:**
  - [bbugyi200.athena.sase-22n](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-22n.md)
- **ARTIFACTS:**
  - [cli_update_waits_for_launches.md](https://github.com/sase-org/sase--plans/blob/2b3c087cb1cd2b9b1b0e4a19da5faa61bac7b3d1/202612/cli_update_waits_for_launches.md)

%model:@medium #gh:gh_sase-org__sase [@plan:202612/cli_update_waits_for_launches.md][1]

The above plan has been reviewed and approved. Implement it now.

%macros_enabled:false Reviewer decisions for this plan (final · reviewer via ACE):

- cli_wait = ten_minutes (planner default: ten_minutes). Implement the "cli_wait =
  ten_minutes" branch; ignore "cli_wait = fail_fast". Context: "Should `sase update`
  wait for a running launch instead of giving up at once?". Implement only the branches
  selected above. %macros_enabled:true

[1]:
  https://github.com/sase-org/sase--plans/blob/2b3c087cb1cd2b9b1b0e4a19da5faa61bac7b3d1/202612/cli_update_waits_for_launches.md
