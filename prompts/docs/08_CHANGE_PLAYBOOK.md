SPECIFIC REQUIREMENTS:
- Include a prioritized matrix: change category/target | inspect first | affected units | required tests/checks | rollback risk | confidence.
- Group repeated low-level targets that share inspection, testing, and rollback guidance. Keep the matrix to at most 25 decision-useful rows and cite `change_impact_matrix.md` as the exhaustive evidence of record.
- Cover changes to mappings/transformations, schemas/entities, config/env, connections/external systems, shared dependencies, business rules, and operational schedules/triggers.
- Include safe-edit guidance and scanner-limited warnings when impact cannot be proven.
