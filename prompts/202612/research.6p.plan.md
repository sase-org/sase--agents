- **AGENTS:**
  - [bbugyi200.athena.research.6p.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.6p.plan.md)
- **ARTIFACTS:**
  - [retire_is_relative_to_copies.md](https://github.com/sase-org/sase--plans/blob/074b0aeffe81f8bf6725fd19038abeaa7055fb4b/202612/retire_is_relative_to_copies.md)

%model:@medium #gh:gh_sase-org__sase [@plan:202612/retire_is_relative_to_copies.md][1]

The above plan has been reviewed and approved. Implement it now.

%macros_enabled:false Reviewer decisions for this plan (final · reviewer via ACE):

- followups = families (planner default: families). Implement the "followups = families"
  branch; ignore "followups = families_and_clone_check", "followups = none". Context:
  "Should the coder file task beads for the other duplicated helper families?".
- renamed_copies = include (planner default: include). Implement the "renamed_copies =
  include" branch; ignore "renamed_copies = exact_name_only". Context: "Should this also
  retire the copies that go by other names?".
- disk_scan = prefix (planner default: prefix). Implement the "disk_scan = prefix"
  branch; ignore "disk_scan = keep". Context: "Should the disk-footprint scan switch to
  a prebuilt prefix test?".
- gate_memory_pointer = no. Do not edit lint_and_test.md. Context: "Should the
  `lint_and_test` memory note also describe the new gate and path helpers?". No other
  memory note may be edited. Implement only the branches selected above.
  %macros_enabled:true

[1]:
  https://github.com/sase-org/sase--plans/blob/074b0aeffe81f8bf6725fd19038abeaa7055fb4b/202612/retire_is_relative_to_copies.md
