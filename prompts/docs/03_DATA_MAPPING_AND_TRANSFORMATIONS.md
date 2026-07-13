Mapping Overview:
- State, per interface, whether the business payload is transformed field-by-field
  or passed through as an opaque body. This is a [FACT] with a source reference and
  determines how much of the rest of this document applies.

Field-to-Field Mapping:
- Where field-level mapping exists (tMap/tXMLMap on business data), a table:
  source field -> target field, type, and transformation expression (verbatim).
- Where the payload is opaque (no field parsing), state that plainly and record a
  [VALIDATION QUESTION]: a sample message per type is needed to document fields.
  Do NOT invent field names.

Transformations And Expressions:
- Quote every tMap expression, variable-table expression, and custom Java
  transformation verbatim in fenced blocks, attributed to its component.
- Distinguish business transformations from technical/log transformations
  (e.g. tMap building log rows is not business mapping — label it).

Validation Rules:
- Every input validation actually present (mandatory checks, format checks,
  auth guards, file-exists gates), verbatim, with source. If none on the business
  payload, say so.

Business Rules:
- Conditional expressions that encode business meaning (status routing, success
  detection such as a response-content match, soft-delete filters, defaulting),
  quoted verbatim. Separate [FACT] (the rule as coded) from any [ASSUMPTION]
  about its business intent.

Conditional Routing And Enrichment:
- Content/outcome-based routing (operation dispatch, success/failure branches)
  and any enrichment/lookups. State when there is none.

Evidence Register:
- Table: Topic | Interface | Source (file, component) | Confidence.
