# AGENTS.md - Swap Pack Authoring

You are editing an IntoData Swap Pack. Keep changes focused on documentation
generation behavior.

## Goals

- Help the admin tune generated documentation for a specific audience.
- Keep the pack valid for upload to the IntoData dashboard.
- Preserve factual grounding: prompts must tell models to use supplied scanner
  evidence and to avoid inventing systems, fields, credentials, routes, or
  runtime behavior.

## Pack Contract

- `plugin.yaml` is the runtime manifest. It must remain valid YAML.
- Each `docs[].name` in `plugin.yaml` may have a matching prompt file at
  `prompts/docs/<DOC_NAME>.md`.
- `prompts/phase2.md` changes what facts are extracted into analysis.
- `prompts/phase3.md` changes how final documents are written.
- `examples/*.md` are style examples only. They must not contain customer
  secrets or copied client source.

## Safety Rules

- Do not add credentials, tokens, private keys, passwords, or raw customer
  secrets to this pack.
- Do not add executable hooks that the server would need to run.
- Keep generated Markdown ASCII-only unless the target customer explicitly
  requires another character set.
- Prefer small, explicit prompt changes over broad rewrites.

## Suggested AI Workflow

1. Ask the admin who the documentation is for and what decision it should help.
2. Inspect `plugin.yaml`, `prompts/`, and `examples/`.
3. Change the smallest set of files that controls the requested behavior.
4. Check that `plugin.yaml` still has `name`, `version`, `steps`, and valid
   `docs` entries.
5. Summarize exactly which generated documents should change.
