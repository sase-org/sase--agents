- **AGENTS:**
  - [bbugyi200.athena.1js](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.1js.md)
- **ARTIFACTS:**
  - [sudo_agent_mutable_executable_guard.md](https://github.com/sase-org/sase--plans/blob/021978f5b506272ca511c22cb3c72dc05948a434/202612/sudo_agent_mutable_executable_guard.md)

%model:@medium #gh:gh_sase-org__sase
[@plan:202612/sudo_agent_mutable_executable_guard.md][1]

The above plan has been reviewed and approved. Implement it now.

%macros_enabled:false Reviewer decisions for this plan (final · reviewer via ACE):

- custom_programs = two_request (planner default: two_request). Implement the
  "custom_programs = two_request" branch; ignore "custom_programs = system_only".
  Context: "Should /sase_sudo teach a two-request install-then-run pattern for
  agent-authored programs?". Implement only the branches selected above.
  %macros_enabled:true

[1]:
  https://github.com/sase-org/sase--plans/blob/021978f5b506272ca511c22cb3c72dc05948a434/202612/sudo_agent_mutable_executable_guard.md
