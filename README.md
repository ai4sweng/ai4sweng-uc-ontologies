# AI4SWEng Ontologies

Machine-readable domain ontologies of the AI4SWEng project, published in Turtle (`.ttl`) as part of
the Ontology-Based Requirements Engineering activity reported in deliverable **D9.1 – AI-Act,
Sustainability, and Security-by-Design Requirements Re-Elicitation**.

The ontologies formalise the concepts, actors, artefacts, and relations of the five AI4SWEng
use-case domains, so that the requirements of each use case can be anchored to the domain concepts
they constrain. Within the project they are also reused as knowledge graphs that ground the
AI4SWEng language models.

## Structure

The ontologies follow a two-layer design:

- **Schematic ontology (backbone):** a domain-invariant schema of the concepts shared by every
  use case, such as stakeholders, artefacts, processes, data, and AI components.
- **Thematic ontologies:** one per use case. Each imports the backbone and specialises its classes
  with the concepts of its own domain.

```
.
├── backbone/
│   └── ai4sweng-backbone.ttl
├── usecases/
│   ├── uc1-sdlc-optimisation.ttl
│   ├── uc2-medical-report-generation.ttl
│   ├── uc3-fpga-hls.ttl
│   ├── uc4-ev-battery-management.ttl
│   └── uc5-smart-energy-management.ttl
├── CHANGELOG.md
└── LICENSE
```

| File | Domain | Type | Lead |
|---|---|---|---|
| `ai4sweng-backbone.ttl` | Common schematic ontology | – | – |
| `uc1-sdlc-optimisation.ttl` | UC1: Optimising Software Development Lifecycle Using Large Language Models | Horizontal | IDE |
| `uc2-medical-report-generation.ttl` | UC2: Automating Medical Report Generation Using Large Language Models | Vertical | BIT |
| `uc3-fpga-hls.ttl` | UC3: Large Language Models for Advanced Software Generation for FPGAs in C++ and HLS | Horizontal | ITCL |
| `uc4-ev-battery-management.ttl` | UC4: Next-Generation Battery Management in EVs with AI-Driven TinyML Solutions | Vertical | UREAD |
| `uc5-smart-energy-management.ttl` | UC5: AI-Powered GIS Integration for Smart Energy Management | Vertical | HES-SO |

Horizontal use cases apply across software engineering in general; vertical use cases target a
specific application domain.

## Versioning

Each ontology declares an `owl:versionIRI` and an `owl:versionInfo`. Releases are tagged in this
repository using semantic versioning:

- **Major:** changes to the backbone that break existing use-case ontologies.
- **Minor:** new classes or properties.
- **Patch:** corrections to labels, comments, or annotations.

Release `v1.0.0` corresponds to the version reported in D9.1. Changes are listed in `CHANGELOG.md`.

## Usage

Open any file in [Protégé](https://protege.stanford.edu/), or load it programmatically, for example
with Python and rdflib:

```python
from rdflib import Graph

g = Graph()
g.parse("backbone/ai4sweng-backbone.ttl", format="turtle")
g.parse("usecases/uc2-medical-report-generation.ttl", format="turtle")
print(len(g), "triples")
```

Each use-case file imports the backbone through `owl:imports`. Tools that resolve imports
automatically need network access to the backbone IRI, or a local mapping to
`backbone/ai4sweng-backbone.ttl`.

## Related deliverables

- **D2.6:** Functional and Non-Functional Requirements and Use Case Requirements (requirements baseline)
- **D9.1:** AI-Act, Sustainability, and Security-by-Design Requirements Re-Elicitation (ontology
  design and traceability to requirements)
- **D9.3:** Final Requirements, Use Case Specification, and Software Architectural Specification Report

## How to cite

> AI4SWEng Consortium (2026). *AI4SWEng Ontologies*, version 1.0.0. Deliverable D9.1 – AI-Act,
> Sustainability, and Security-by-Design Requirements Re-Elicitation.

## License

Released under the [Creative Commons Attribution 4.0 International License (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/).

## Acknowledgement

AI4SWEng has received funding from the European Union under Grant Agreement No. 101189908. Views
and opinions expressed are those of the authors only and do not necessarily reflect those of the
European Union or the granting authority. Neither the European Union nor the granting authority
can be held responsible for them.
