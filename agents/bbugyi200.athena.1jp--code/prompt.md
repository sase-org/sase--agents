%model:@medium
#gh:gh_sase-org__sase @plan:202612/sdd_sidecar_rebase_race.md

The above plan has been reviewed and approved. Implement it now.

%macros_enabled:false
Reviewer decisions for this plan (final · reviewer via ACE):
- republish_stranded = yes (planner default: yes). Implement the "republish_stranded = yes" branch; ignore "republish_stranded = no". Context: "Also republish the four stranded bob-cli plan commits from the rescue quarantine?".
- lock_scope = all_repos (planner default: all_repos). Implement the "lock_scope = all_repos" branch; ignore "lock_scope = sdd_only". Context: "Which checkouts should stitch commit/push lock with the SDD store write lock?".
Implement only the branches selected above.
%macros_enabled:true
