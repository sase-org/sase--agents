- **AGENTS:**
  - [bbugyi200.apollo.research.9b.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.apollo.research.9b.plan.md)
- **ARTIFACTS:**
  - [tool_runs_expanded_header_parity.md](https://github.com/sase-org/sase--plans/blob/ce012900a73e916c0057a34c893ee7cc0665fa5c/202612/tool_runs_expanded_header_parity.md)

%model:@medium #gh:gh_sase-org__sase
[@plan:202612/tool_runs_expanded_header_parity.md][1]

The above plan has been reviewed and approved. Implement it now.

%macros_enabled:false Reviewer decisions for this plan (final · reviewer via ACE):

- settled_typ = omit (planner default: omit). Implement the "settled_typ = omit" branch;
  ignore "settled_typ = show". Context: "Should settled expanded entries also show
  `typ`, beyond what the collapsed chip shows?".
- dedupe_stageless_age = defer (planner default: defer). Implement the
  "dedupe_stageless_age = defer" branch; ignore "dedupe_stageless_age = fix". Context:
  "Should this patch drop the repeated age on stage-less live chips
  (`⚒ check · 2m · 2m13s`)?".
- admin_runs_detail = separate (planner default: separate). Implement the
  "admin_runs_detail = separate" branch; ignore "admin_runs_detail = include". Context:
  "Should this patch also fix Admin Center Runs detail showing `? untriaged` for live
  runs?".
- typ_on_non_running = none (planner default: none). Implement the "typ_on_non_running =
  none" branch; ignore "typ_on_non_running = show". Context: "Should waiting, silent,
  starting, and stopping entries show `typ`?".
- structural_header_nudge = out_of_scope (planner default: out_of_scope). Implement the
  "structural_header_nudge = out_of_scope" branch; ignore "structural_header_nudge =
  nudge". Context: "Should the expanded header also refresh on structural glance
  changes, not just the 30 s lane?". Implement only the branches selected above.
  %macros_enabled:true

[1]:
  https://github.com/sase-org/sase--plans/blob/ce012900a73e916c0057a34c893ee7cc0665fa5c/202612/tool_runs_expanded_header_parity.md
