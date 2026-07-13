HARD RULE: the output of this document IS the client reverse-engineering
template (MAS2 Fase 2), filled from evidence. Reproduce the template structure
below exactly, in this order, with these headings. Do not invent a different
structure and do not drop chapters — if a chapter cannot be filled from
evidence, keep the heading and write `UNKNOWN` + a validation question under it.

Produce one complete filled template for each subject in the scanned project.
The subject depends on how the project was scoped:
- Per-interface scoping: the subject is each externally-triggered entry point (a
  REST service job, a route, or a scheduled entry) together with its tRunJob
  call tree.
- Per-job scoping (the project contains a single Talend job): the subject is that
  one job — document it directly, even if it is a child/worker job that is not an
  entry point on its own. Note its role (e.g. "invoked via tRunJob by <parent>")
  where evidenced, but do not treat "not an entry point" as a reason to leave the
  template thin.
Start with a short section "Scope And Interfaces In This Document" listing the
subject(s) you are documenting, then repeat the full template below for each one
under a level-2 heading naming it.

Evidence marking (mandatory on every material claim):
- **[FACT]** — observed in source; add `(job_file, component)` reference.
- **[ASSUMPTION]** — inference; state reasoning and confidence (HIGH/MEDIUM/LOW).
- **[VALIDATION QUESTION — <audience>]** — not derivable from code; audience is
  business / application management / integration / architecture.
Quote SQL, tMap expressions, and custom Java verbatim in code blocks. Never
print secret values — name the credential and its state (redacted / enc: /
cleartext); a cleartext secret is a finding.

=== TEMPLATE (reproduce per interface) ===

### Integration Name
- The interface name, direction (source -> target, IN/OUT), and the implementing
  Talend job(s).

### Contact Information
- Stakeholders and roles. These are not in code -> list as validation questions.

### Business Context And Criticality
- **Scope of the Integration**: what it does; state the real delivery mechanism
  (REST-in, HTTP-out, file-drop, queue) as a FACT — flag when it differs from
  the interface catalogue.
- **End Users**: who consumes the data (validation question if unknown).
- **Involved Systems**: source, target, dependencies (table).
- **Data Type (GDPR Sensitivity / BIA Classification)**: from business
  (validation question); note if the payload is opaque in the code.

### Functional Requirements
- **Functional Description**: what it does and how, step by step.
- **User Objectives / Business Goals**: the "why" (validation question if not in code).
- **Process Description (BPMN or similar)**: describe the process; provide an
  ASCII/mermaid flow. State that no formal BPMN exists in the export.
- **Standard Scenario (Happy Flow)**: end-to-end success path.
- **Sequence Diagram (Happy Flow)**: an ASCII/mermaid sequence of the components.
- **Trigger Mechanism**: how/when triggered (REST, schedule). No schedule in a
  Talend export -> validation question for frequency/volume.

### Integration Patterns
- Synchronous or Asynchronous; Fire-and-Forget or Request-Response; Message
  Persistence; Idempotency Requirements. One evidenced statement each.

### Technical Implementation (IST)
- **Authentication**: inbound and outbound separately (mechanism + credential
  variable/table). Security weaknesses become risks.
- **Use of Custom Code**: tJava/tJavaRow/routines — what and why, quoted.
- **Environment-Specific Configuration (DEV/TST/ACC/PROD)**: per-env differences;
  flag inconsistencies (e.g. a PROD value pointing at a test host).

### Quality Requirements
- **Throughput / Job Duration / Concurrency / Error Rate**: not in a code export
  -> validation questions (do not estimate).
- **Security & Authorization**: transport, secrets, access control; findings.
- **Error Handling Mechanisms**: retries, logging, alerting, failed-message
  handling; state plainly when absent.

### Data Mapping
- **Field-to-Field Mapping**: table of source->target with transformation, where
  field-level mapping exists. If the payload is passed through opaque, state that
  and raise a validation question (a sample message is needed). Do not invent fields.
- **Validation Rules**; **Business Rules** (verbatim expressions, separating the
  coded rule from any assumed intent); **Conditional Routing**; **Enrichments**.

### Interface Specification
- **API Integrations**: inbound endpoints and outbound calls (URL/method/headers/
  auth/response codes).
- **File-Share Integrations**: exact locations (context vars + resolved paths),
  delimiters/encoding, file size (validation question), example files (note if none).
- **Database Integrations**: type, connection (redacted), tables, operations, and
  SQL scripts verbatim.

### Error Handling And Monitoring
- **Error Scenarios (Error Flow)**; **Sequence Diagram (Error Flow)** (ASCII/
  mermaid, or note none); **Retry Mechanisms**; **Known Error Messages** (in-code
  messages as FACT; historical patterns as validation question); **Logging &
  Monitoring Setup** (log pipeline as FACT; whether monitored as validation question).

### Testing
- **Postman Collection / Example Messages**: not in the export -> validation
  question (need sample payloads). **HTTP Methods / Headers / Response Codes**:
  fill from the API specification above.

### Open Items For This Interface
- A numbered table of every validation question raised above, with audience.

=== END TEMPLATE ===

Use only supplied analysis, evidence bundles, facts, and scorecard data. Do not
copy example content; examples are for structure and tone only.
