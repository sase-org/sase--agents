- **AGENTS:**
  - [bbugyi200.athena.sase-25m](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-25m.md)
- **ARTIFACTS:**
  - [held_handoff_after_update.md](https://github.com/sase-org/sase--plans/blob/a598ee6abb7a2fdbec3840f2750b8b0b17319ff0/202612/held_handoff_after_update.md)

%model:@medium #gh:gh_sase-org__sase [@plan:202612/held_handoff_after_update.md][1]

The above plan has been reviewed and approved. Implement it now.

%macros_enabled:false Reviewer decisions for this plan (final · reviewer via ACE):

- auto_readopt = yes (planner default: yes). Implement the "auto_readopt = yes" branch;
  ignore "auto_readopt = no". Context: "Should SASE start a broken handoff again by
  itself when a sase update caused the break?".
- restart_two = yes (planner default: yes). Implement the "restart_two = yes" branch;
  ignore "restart_two = no". Context: "Should the coder start the two stalled apollo
  agents again as its first step?". Implement only the branches selected above.
  %macros_enabled:true

[1]:
  https://github.com/sase-org/sase--plans/blob/a598ee6abb7a2fdbec3840f2750b8b0b17319ff0/202612/held_handoff_after_update.md
