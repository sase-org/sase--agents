%id(plan, clan=research.6x) %m:@xlarge
%wait:research.6x.final %q(1.5x)
#gh:gh_sase-org__sase 
You are the planning agent for a research swarm. The request below was the swarm's
research brief; the lead researcher, `research.6x.final`, has already answered it.
Plan the implementation its report recommends.

Original request (context; already researched):

Can you do some research with the goal of identifying and fixing the highest impact sase
task beads for this project (bob-cli)?

The swarm's research report should include a ranked list of task beads that should be
worked (in that order). The planner agent in this swarm should create an epic with
phases that are worked sequentially (i.e. one after the other). The epic lander agent
should be responsible for verifying the fixes and closing the task beads. Use your best
judgement regarding how many task beads we should address and close in this round.

#research/plan