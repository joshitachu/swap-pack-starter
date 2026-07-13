Scope And Interfaces:
- Name the interfaces in scope and, in one sentence each, what they do and their
  direction (source system -> target system, IN/OUT relative to the platform).

Interface Summary Table:
- One row per interface: name, direction, source, target, connection/delivery
  type (REST-in, HTTP-out, file-drop, queue, DB), trigger, and the implementing
  Talend job(s). Mark the delivery type [FACT] with a source reference — state
  plainly when it differs from any catalogue/scope description.

Per-Interface Detail:
- For each interface, a short subsection: entry point (REST endpoint + operations
  + verbs, or route, or schedule), how it dispatches to child jobs (tRunJob call
  tree as an indented list), the delivery mechanism with its target, and the
  happy-flow sequence as a compact step list or ASCII diagram.
- Every claim marked [FACT] with `(job_file, component)`; inferences [ASSUMPTION]
  with reasoning; gaps as [VALIDATION QUESTION].

Trigger And Invocation:
- Per interface: how and when it is triggered from evidence (REST call, parent
  job, schedule). Talend exports contain no scheduler metadata — if no schedule
  is evidenced, write UNKNOWN + a validation question for the integration team.

End-to-End Data Flow:
- Describe the flow from source trigger to target delivery, naming the components
  the data passes through. Note whether the business payload is parsed or passed
  through opaque.

Evidence Register:
- Table: Topic | Interface | Source (file, component) | Confidence.
