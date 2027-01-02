#gh:gh_sase-org__sase
%id(5, clan=sase-2bf.1, bead=sase-2bf.1.5)
%model:@medium
%auto
%queue(capacity=16)
%queue(capacity=16, role=worker)
%w(sase-2bf.1.1, for_epic=false)
%w(bead=sase-2bf.1.1)
#bd/work_phase_bead:sase-2bf.1.5