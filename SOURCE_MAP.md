# Legacy generation source map

This pack mirrors the current Nexus custom-harness generation contract. Files under `prompts/` are runtime pack inputs. Files under `reference/` document platform-owned inputs that the harness materializes independently.

| Runtime stage | Pack file | Nexus source | Timing |
|---|---|---|---|
| Phase 1 default extraction | `prompts/templates/phase1_extraction.md` | `mcp-server/data/prompt_templates/phase1_extraction.md` | Once per relevant bounded evidence task, up to three extraction attempts |
| Phase 1 agentic selection | `prompts/templates/phase1_chunk_selection.md` | `mcp-server/data/prompt_templates/phase1_chunk_selection.md` | Only when `MCP_AGENT_PHASE1_AGENTIC=true` |
| Phase 1 agentic extraction | `prompts/templates/phase1_manifest_extraction.md` | `mcp-server/data/prompt_templates/phase1_manifest_extraction.md` | Once per selected unit batch |
| Phase 2 active claim extraction | `prompts/templates/phase2_claims.md` | `mcp-server/data/prompt_templates/phase2_claims.md` | Once per bounded unit/evidence task; validation repair receives a tail context file |
| Phase 2 immutable platform policy | `reference/immutable-platform-analysis/<platform>.md` (read-only copy) | `mcp-server/data/prompt_templates/phase2_platform_sections/<platform>.md` plus the scanner-provided platform `ANALYSIS_GUIDE.md` | Supplied by Nexus on every Phase 2 analysis call and promoted to the system-prompt channel; plugins cannot suppress or replace it |
| Phase 2 plugin platform extension | `prompts/extensions/platforms/<platform>.md` | Pack-authored addition | Appended after Nexus policy; ignored wherever it conflicts with the immutable baseline |
| Phase 2 compatibility analysis | `prompts/templates/phase2_analysis.md` | `mcp-server/data/prompt_templates/phase2_analysis.md` | Compatibility and explicitly bounded paths, not the ordinary claims path |
| Phase 2 section repair | `prompts/templates/phase2_section_repair.md` | `mcp-server/data/prompt_templates/phase2_section_repair.md` | Compatibility repair path only; ordinary claims generation performs JSON validation and salvage instead |
| Phase 2.6 scorecard | `prompts/templates/scorecard.md` | `mcp-server/data/prompt_templates/scorecard.md` | Only when scorecard policy is enabled |
| Phase 3 standard document | `prompts/templates/phase3_doc.md` | `mcp-server/data/prompt_templates/phase3_doc.md` | Once per declared document, with context slicing when required |
| Phase 3 unit dossier | `prompts/templates/phase3_unit_doc.md` | `mcp-server/data/prompt_templates/phase3_unit_doc.md` | Only when per-unit document generation is enabled |
| Phase 3.7 topology | `prompts/templates/phase37_business_topology.md` | `mcp-server/data/prompt_templates/phase37_business_topology.md` | After document generation; topology evidence is pushed as context |
| Living-document patches | `reference/non-pack-templates/phase2_patch.md`, `phase3_patch.md`, `phase3_synthesis_patch.md` | matching Nexus templates | Used by the patch executor, not initial generation; the executor does not receive pack context, so these are exact reference copies rather than runtime overrides |

## Prompt override rules

- `prompts/templates/<name>.md` replaces the complete built-in template of the same name.
- `prompts/phase2.md`, `prompts/scorecard.md`, and `prompts/phase3.md` replace their built-in phase preambles.
- `prompts/docs/<DOC_NAME>.md` replaces the built-in document-specific instruction block.
- `prompts/extensions/platforms/<platform>.md` adds lower-authority platform guidance. It never replaces the Nexus baseline.
- `prompts/phase2_platform_sections/` and `prompts/phase2_platform_sections.md` are forbidden legacy replacement paths; manifest validation rejects them.
- An optional `prompts/investigation.md` is prepended to Phase 1 extraction. It is intentionally absent here because the no-pack legacy baseline has no additional investigation preamble.
- Files under `reference/non-pack-templates/` are documentation only; editing them does not alter a run until the patch executor gains a pack-aware override seam.

## Transport

For ordinary calls, context files are appended to the rendered user prompt using `--- CONTEXT FILE: <name> ---` separators. Generated files with `_prompt_pack` in their filename are instead moved into the provider's system-prompt channel for cacheability and policy authority. Nexus's platform analysis guide uses this system channel.

## Important compatibility note

This repository is the authored source for the Nexus foundation behavior. The server still distinguishes the built-in no-pack contract from a user-selected pack for governance and validation. Promoting this pack to the automatic foundation layer must preserve those server-owned default-contract semantics; prompt equality alone does not replace that binding.
