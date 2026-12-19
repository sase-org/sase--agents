%model:@medium
#gh:gh_sase-org__sase @plan:202612/apollo_rustc_priority.md

The above plan has been reviewed and approved. Implement it now.

%macros_enabled:false
Reviewer decisions for this plan (final · reviewer via ACE):
- in_flight_overlap = overlap_with_headroom (planner default: overlap_with_headroom). Implement the "in_flight_overlap = overlap_with_headroom" branch; ignore "in_flight_overlap = strict_serial". Context: "Should a user-initiated SASE update overlap one in-flight compile when MemAvailable >= 20 GiB?".
Implement only the branches selected above.
%macros_enabled:true
