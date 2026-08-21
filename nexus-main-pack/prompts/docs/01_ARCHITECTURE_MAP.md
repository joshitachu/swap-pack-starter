SPECIFIC REQUIREMENTS:
- Describe the system topology and execution/orchestration shape.
- Identify group boundaries, entry points, parent-child/caller-callee relationships, dependency graph, shared infrastructure, and cross-system interactions.
- Include per-group or per-domain architecture summary with exact unit examples.
- Explain scanner-limited architecture gaps explicitly.

TALEND CONNECTION SEMANTIC TABLE:
Include a `## Connection Semantic Table` section with this exact table structure:
| Connection Name | Type | Purpose | Consuming Jobs | Risk Notes |
|----------------|------|---------|---------------|------------|
List every unique connection (tMSSqlInput source, tFileInput path, tJMS destination, etc.) found in the scanner evidence.
If connection names are unavailable, write UNKNOWN for that field.
