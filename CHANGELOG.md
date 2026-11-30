
# Changelog
 
All notable changes to the AI4SWEng ontologies are listed here. Repository releases follow the Git
tags; module versions are given in each file's `owl:versionIRI`.
 
## [v1.0.0] – 2026-11-30
 
First public release, corresponding to deliverable D9.1.
 
### Added
- `backbone/ai4sweng-backbone.ttl` 1.1.0: the schematic ontology as a separate, normative module, with
  a core tier (15 classes, 9 relations) and an optional tier (12 categories), and annotation
  properties for traceability (`bb:tracesToDirect`, `bb:tracesToInferred`, `bb:tracesToSpec`).
- `requirements/ai4sweng-requirements.ttl` 1.1.0: the 87 indexed use-case requirements and 16
  use-case specifications, linked to the thematic concepts, specifications, and implementing KIOs.
- `alignment/ai4sweng-alignment-proposed.ttl` 0.2.0: proposed backbone anchors for thematic concepts
  without one, for review by the use-case owners.
- `worked-example/ai4sweng-worked-example.ttl` 1.1.1 and `trace_query.rq`: the trace of NFR-UC4-01 to
  its ontology concept, implementing KIOs, and test case TC-UC4-NFR01-A01.
- `catalog-v001.xml`: local resolution of the version IRIs.
- CC BY 4.0 licence declared in every file.
### Changed
- Use-case ontologies UC1, UC2, UC4, and UC5 to 2.0.1 and UC3 to 5.0.1: each imports the backbone
  instead of redeclaring it; backbone property names and domains harmonised; version IRIs added.
  Thematic IRIs are unchanged.
- UC2: the regulatory standards now model GDPR, KVKK, and the EU AI Act instead of HIPAA;
  `BillingRequirement` renamed to `BillingRegulation`.
- UC1, UC3, UC5: goals added as described in D9.1.
### Breaking
- Schematic terms no longer exist in the use-case namespaces (for example `uc3:Requirement`); use the
  backbone namespace (`bb:Requirement`) instead.