- **PLAN:**
  [202612/queue_role_kwarg.md](https://github.com/sase-org/sase--plans/blob/main/202612/queue_role_kwarg.md)
- **AGENTS:**
  - [bbugyi200.athena.sase-2a0.1.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-2a0.1.land/README.md)

%auto #gh:gh_sase-org__sase %id(land, clan=sase-2a0.1, bead=sase-2a0.1) %model:@large
%queue(capacity=0.75x) %w(sase-2a0.1.1,sase-2a0.1.2,sase-2a0.1.3,sase-2a0.1.4,
for_epic=false) %w(bead=sase-2a0.1.1) %w(bead=sase-2a0.1.2) %w(bead=sase-2a0.1.3)
%w(bead=sase-2a0.1.4) #bd/land_epic:sase-2a0.1
