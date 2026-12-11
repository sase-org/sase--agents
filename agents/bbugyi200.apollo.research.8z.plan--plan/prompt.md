%id(plan, clan=research.8z) %m:@xlarge
%wait:research.8z.final %q(1.5x)
#gh:gh_sase-org__sase 
You are the planning agent for a research swarm. The request below was the swarm's
research brief; the lead researcher, `research.8z.final`, has already answered it.
Plan the implementation its report recommends.

Original request (context; already researched):

Can you do some research with the goal of finding and accrediting the original
author/speaker of the "tree-shaker not a jelly-maker" quote? See the ^find-quote-old
task in the ~/bob/sase_blog_v1_draft.md file for context.

The planner agent in this swarm should add a single bullet to the appropriate
sase_blog_zettel record that points to the origin of that quote. This bullet should also
link to the research ref task that is created by the linker agent in this swarm (the
planner may need to wait for that research ref task to be created--in other words, it
may need to wait for the linker agent to complete).

#research/plan