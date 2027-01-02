- **PLAN:**
  [202701/tools_live_view.md](https://github.com/sase-org/sase--plans/blob/main/202701/tools_live_view.md)
- **AGENTS:**
  - [bbugyi200.apollo.sase-2bf.1.4](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.apollo.sase-2bf.1.4/README.md)

#gh:gh_sase-org__sase %id(4, clan=sase-2bf.1, bead=sase-2bf.1.4) %model:@medium %auto
%queue(capacity=16) %queue(capacity=16, role=worker) %w(bead=sase-2bf.1.2)
#bd/work_phase_bead:sase-2bf.1.4
