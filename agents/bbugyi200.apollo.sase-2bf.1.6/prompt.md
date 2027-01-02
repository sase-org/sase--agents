#gh:gh_sase-org__sase
%id(6, clan=sase-2bf.1, bead=sase-2bf.1.6)
%model:@medium
%auto
%queue(capacity=16)
%queue(capacity=16, role=worker)
%w(sase-2bf.1.1,sase-2bf.1.5, for_epic=false)
%w(bead=sase-2bf.1.1)
%w(bead=sase-2bf.1.2)
%w(bead=sase-2bf.1.5)
#bd/work_phase_bead:sase-2bf.1.6