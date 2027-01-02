#gh:gh_sase-org__sase
%id(land, clan=sase-2bf.1, bead=sase-2bf.1)
%model:@xlarge
%auto
%queue(capacity=16)
%queue(capacity=16, role=worker)
%w(sase-2bf.1.1,sase-2bf.1.4,sase-2bf.1.5,sase-2bf.1.6,sase-2bf.1.7, for_epic=false)
%w(bead=sase-2bf.1.1)
%w(bead=sase-2bf.1.2)
%w(bead=sase-2bf.1.3)
%w(bead=sase-2bf.1.4)
%w(bead=sase-2bf.1.5)
%w(bead=sase-2bf.1.6)
%w(bead=sase-2bf.1.7)
#bd/land_epic:sase-2bf.1