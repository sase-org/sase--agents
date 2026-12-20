- **AGENTS:**
  - [bbugyi200.apollo.research.9w.image](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.apollo.research.9w.image/README.md)

%id(image, clan=research.9w) %m:codex/gpt-6.3-astra %wait:research.9w.final %q(1.5x,
w=0.25) #gh:gh_sase-org__sase #fork:research.9w.final #research/image

The lead researcher's registered report:

{% for a in wait.artifacts if a.kind == "markdown" and a.label and a.label.startswith("research:") %}

- wait_name={{ a.wait_name }} label={{ a.label }} source_path={{ a.source_path }}
  path={{ a.path }} ref={{ a.ref }} {% endfor %}

#research/diagrams
