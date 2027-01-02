#gh:gh_sase-org__sase
%id(7, clan=sase-2bf.1, bead=sase-2bf.1.7)
%model:@small
%auto
%queue(capacity=16)
%queue(capacity=16, role=worker)
%w(sase-2bf.1.4,sase-2bf.1.6, for_epic=false)
%w(bead=sase-2bf.1.4)
%w(bead=sase-2bf.1.6)
#bd/work_phase_bead:sase-2bf.1.7