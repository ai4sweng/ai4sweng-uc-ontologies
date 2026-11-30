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
 
- **Schematic ontology (backbone):** a domain-invariant, normative schema that every use-case
  ontology imports and may specialise but never redefine. Its **core tier** (15 classes, 9 relations)
  is mandatory for every use case; its **optional tier** (12 requirement, specification, and
  constraint categories) is selected per use case.
- **Thematic ontologies:** one per use case. Each imports the backbone and specialises it with the
  concepts of its own domain.
```
.
├── backbone/
│   └── ai4sweng-backbone.ttl
├── use-cases/
│   ├── ai4sweng-uc1.ttl
│   ├── ai4sweng-uc2.ttl
│   ├── ai4sweng-uc3.ttl
│   ├── ai4sweng-uc4.ttl
│   └── ai4sweng-uc5.ttl
├── requirements/
│   └── ai4sweng-requirements.ttl
├── alignment/
│   └── ai4sweng-alignment-proposed.ttl
├── worked-example/
│   ├── ai4sweng-worked-example.ttl
│   └── trace_query.rq
├── catalog-v001.xml
├── CHANGELOG.md
├── LICENSE
└── README.md
```
 
Each folder also holds a copy of `catalog-v001.xml` with paths relative to it, so that Protégé
resolves the imports whichever file is opened.
 
| File | Content | Version |
|---|---|---|
| `backbone/ai4sweng-backbone.ttl` | Schematic ontology (backbone) | 1.1.0 |
| `use-cases/ai4sweng-uc1.ttl` | UC1: Optimising Software Development Lifecycle Using Large Language Models (horizontal, lead IDE) | 2.0.1 |
| `use-cases/ai4sweng-uc2.ttl` | UC2: Automating Medical Report Generation Using Large Language Models (vertical, lead BIT) | 2.0.1 |
| `use-cases/ai4sweng-uc3.ttl` | UC3: Large Language Models for Advanced Software Generation for FPGAs in C++ and HLS (horizontal, lead ITCL) | 5.0.1 |
| `use-cases/ai4sweng-uc4.ttl` | UC4: Next-Generation Battery Management in EVs with AI-Driven TinyML Solutions (vertical, lead UREAD) | 2.0.1 |
| `use-cases/ai4sweng-uc5.ttl` | UC5: AI-Powered GIS Integration for Smart Energy Management (vertical, lead HES-SO) | 2.0.1 |
| `requirements/ai4sweng-requirements.ttl` | The 87 indexed use-case requirements and 16 use-case specifications, with their links to the thematic concepts, specifications, and KIOs | 1.1.0 |
| `alignment/ai4sweng-alignment-proposed.ttl` | **Proposed** backbone anchors for thematic concepts that have none yet; not normative, under review by the use-case owners | 0.2.0 |
| `worked-example/ai4sweng-worked-example.ttl` | Worked example: NFR-UC4-01 traced to its ontology concept, implementing KIOs, and test case TC-UC4-NFR01-A01 | 1.1.1 |
| `worked-example/trace_query.rq` | SPARQL query that retrieves the worked-example trace | |
| `catalog-v001.xml` | Maps the version IRIs to the local files, for Protégé and ROBOT | |
 
Horizontal use cases apply across software engineering in general; vertical use cases target a
specific application domain.
 
Traces from concepts to requirements are graded `bb:tracesToDirect` (the concept appears in the
requirement), `bb:tracesToInferred` (it follows from the requirement's intent or dependencies; to be
confirmed by the use-case owners), and `bb:tracesToSpec` (the concept appears only in a use-case
specification).
 
## Namespaces and versioning
 
Terms use the namespace `http://ai4sweng.eu/ontology/<module>#`, for example
`http://ai4sweng.eu/ontology/backbone#`. These IRIs are identifiers and are not served on the web,
so keep `catalog-v001.xml` next to the files to resolve the imports locally.
 
Each ontology declares an `owl:versionIRI` (for example `http://ai4sweng.eu/ontology/backbone/1.1.0`),
an `owl:priorVersion`, and its licence. Repository releases are tagged with Git; release `v1.0.0`
contains the versions listed above and corresponds to deliverable D9.1. Changes are listed in
`CHANGELOG.md`. Module versions follow
semantic versioning:
 
- **Major:** changes that break existing use-case ontologies.
- **Minor:** new classes, properties, or links.
- **Patch:** corrections to labels, comments, annotations, or imports.
## Usage
 
Open any file in [Protégé](https://protege.stanford.edu/), or load it programmatically, for example
with Python and rdflib:
 
```python
from rdflib import Graph
 
g = Graph()
for f in ["backbone/ai4sweng-backbone.ttl", "use-cases/ai4sweng-uc4.ttl",
          "requirements/ai4sweng-requirements.ttl",
          "worked-example/ai4sweng-worked-example.ttl"]:
    g.parse(f, format="turtle")
print(len(g), "triples")
 
with open("worked-example/trace_query.rq") as q:
    for row in g.query(q.read()):
        print(row)
```
 
Each use-case file imports the backbone through `owl:imports`. In Protégé, open a file from its folder in
a local clone of the repository, so that the catalog in that folder resolves the imports offline. The
example above also retrieves the worked-example trace with `trace_query.rq`.
 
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
 