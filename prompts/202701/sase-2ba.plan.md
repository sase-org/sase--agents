- **AGENTS:**
  - [bbugyi200.apollo.sase-2ba.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.apollo.sase-2ba.plan.md)
- **ARTIFACTS:**
  - [view_agent_bead.md](https://github.com/sase-org/sase--plans/blob/63f6b18d0df94fce40df8d3cb15cea3044afc3a2/202701/view_agent_bead.md)

%model:@medium #gh:gh_sase-org__sase [@plan:202701/view_agent_bead.md][1]

The above plan has been reviewed and approved. Implement it now.

%macros_enabled:false Reviewer decisions for this plan (final · reviewer via ACE):

- key = comma_v (planner default: comma_v). Implement the "key = comma_v" branch; ignore
  "key = bare_b". Context: "Which key should open the bead?".
- note_from_card = yes (planner default: no). Implement the "note_from_card = yes"
  branch; ignore "note_from_card = no". Context: "Should n inside the card add a note to
  the bead it shows?".
- colon_task = yes (planner default: yes). Implement the "colon_task = yes" branch;
  ignore "colon_task = no". Context: "Should the coder file a task to suggest the
  selected row's bead in the : panel?".
- note_order = oldest_first (planner default: oldest_first). Implement the "note_order =
  oldest_first" branch; ignore "note_order = newest_first". Context: "In which order
  should the card list notes?".
- long_logs = newest_20 (planner default: newest_20). Implement the "long_logs =
  newest_20" branch; ignore "long_logs = all_notes". Context: "How many notes should the
  card show on a bead with a long log?". Implement only the branches selected above.
  %macros_enabled:true

[1]:
  https://github.com/sase-org/sase--plans/blob/63f6b18d0df94fce40df8d3cb15cea3044afc3a2/202701/view_agent_bead.md
