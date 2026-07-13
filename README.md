# VW Reverse Engineering Pack

A Talend reverse-engineering pack for the intodoc / Nexus documentation harness.
It turns a scoped Talend export into evidence-traceable interface documentation
suitable for a rationalisation programme.

## Output

The primary deliverable is **the client reverse-engineering template (MAS2 Fase 2),
filled from evidence, one complete template per interface.** The rest are the
cross-cutting outputs.

| Doc | Purpose |
|---|---|
| `01_INTERFACE_TEMPLATE` | **The filled template**, per interface: integration name, business context, functional requirements, integration patterns, technical implementation, quality requirements, data mapping, interface spec, error handling & monitoring, testing, open items |
| `02_TECHNICAL_APPENDIX` | Per-job component breakdown, tRunJob call graph, full SQL inventory, full mapping inventory, OTAP variable tables |
| `03_BUSINESS_OBJECT_HYPOTHESIS` | Business-object hypothesis with explicit confidence |
| `04_RISKS_AND_TECH_DEBT` | Risk register, security findings, reliability, tech debt |
| `05_VALIDATION_QUESTIONS` | Open questions grouped by audience |
| `06_MANAGEMENT_SUMMARY` | Stakeholder summary, confidence, next actions |

## Design principles

- **Evidence discipline**: every claim is marked `[FACT]` (with a
  `(file, component)` source reference), `[ASSUMPTION]` (with reasoning and
  confidence), or `[VALIDATION QUESTION]` (with an audience). Enforced by the
  `required_terms` quality gate.
- **`unknown_policy: explicit`**: sections that cannot be filled from the source
  must say `UNKNOWN` and raise a validation question rather than fabricate.
- **No runtime invention**: throughput, error rates, real schedules, and
  monitoring thresholds are absent from a Talend export and are recorded as
  validation questions, not estimated.
- **No secret leakage**: credential variable names are kept, values never
  reproduced; a cleartext secret becomes a risk-register finding.

## How to run

1. Scan the scoped Talend project with intodoc
   (`intodoc scan <project> --platform talend`).
2. Register/select this pack in the Nexus dashboard (or point the harness at this
   pack directory) and generate documentation for the scanned project.
3. Review against source; unfilled items surface as `UNKNOWN` + validation
   questions.

## Scoping note

The harness analyses whatever is in the scanned project. To keep the deliverable
to a specific set of interfaces (e.g. the Werkorder interfaces), scan a scoped
export containing only those job call-trees and their referenced context groups
and connections, rather than the full multi-project export.

## Provenance

Modeled on the VolkerWessels reverse-engineering template (MAS2 Fase 2) and the
seven required outputs defined for the Werkorder POC. Structurally based on the
Talend-to-Azure swap pack.
