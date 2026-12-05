- **AGENTS:**
  - [bbugyi200.apollo.research.7w.image](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.apollo.research.7w.image/README.md)

%id(image, clan=research.7w) %m:gpt-6-astra %wait:research.7w.final %q(1.5x, w=0.25)
#gh:gh_sase-org__sase #fork:research.7w.final #research/image

The lead researcher's registered report:

{% for a in wait.artifacts if a.kind == "markdown" and a.label and a.label.startswith("research:") %}

- wait_name={{ a.wait_name }} label={{ a.label }} source_path={{ a.source_path }}
  path={{ a.path }} ref={{ a.ref }} {% endfor %}

#research/diagrams
