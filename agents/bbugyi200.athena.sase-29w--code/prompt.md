%id(code, session=sase-29w)
%queue(capacity=0.75x)
%model:@medium
#gh:gh_sase-org__sase
@plan:202612/monitor_ended_sessions_done.md

The above plan has been reviewed and approved. Implement it now.

%macros_enabled:false
Reviewer decisions for this plan (final · reviewer via ACE):
- unsuccessful_ends = all (planner default: all). Implement the "unsuccessful_ends = all" branch; ignore "unsuccessful_ends = successful_only". Context: "Should x also dismiss, rather than kill, a session that ended on a failed, timed-out, lost or stopped monitor?".
Implement only the branches selected above.
%macros_enabled:true