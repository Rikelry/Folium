# ADR 0003 — Storage as real Markdown files

- **Status:** Proposed — awaiting review
- **Date:** 2026-12-28
- **Deciders:** Folium project

## Context

Folium is a Markdown document editor. Established decisions require real Markdown files, private local vaults, and a hybrid editor with editing and rendered preview. It is necessary to guarantee interoperability, avoid a proprietary format, and keep original content separate from visual representation.

## Decision

- Each document is stored as an independent Markdown file at `vaults/<vault-uuid>/documents/<document-uuid>.md`.
- The file content is UTF-8 Markdown; the original text is always the source of truth.
- `vault.json` stores vault metadata with `schema_version` and a minimal `documents` metadata map keyed by document UUID.
- **Document identity:** the UUID in the filename is the physical and stable identity. Renaming a document title never renames the Markdown file.
- **Title storage:** the display title is stored in `vault.json` metadata, not as mandatory Markdown front matter. Document files remain independent plain Markdown without Folium-proprietary headers.
- **Title update strategy:** creating, renaming, or deleting a document updates only the corresponding metadata entry in `vault.json` using an atomic write; the `.md` content is not rewritten for title changes. Missing metadata uses a read-only fallback title; orphan metadata is reported/ignored and never automatically deleted. Content autosave updates only the `.md` file and does not rewrite `vault.json`.
- **No full-text index or database in the MVP:** listing may read directory entries and required file metadata.
- **Attachments:** `attachments/` is reserved; its model and implementation are deferred.
- **Atomic writes:** temporary file in the same directory, sync when applicable, then rename to destination; failures must not truncate an existing document. This applies to `vault.json`, Markdown files, and recovery snapshots.
- **Autosave and recovery:** document changes are saved after a typing debounce using atomic writes, with save-state indicators, error handling, and best-effort snapshots under `recovery/<document-uuid>.md`. Recovery snapshots are cleaned after successful save and presented with explicit restore/discard choices on startup. The mechanism is documented in `docs/ARCHITECTURE.md` and is not implemented in this stage.
- Import/export manipulate Markdown directly through system portals. Portal paths are not persisted; content is copied into the vault.
- Visual rendering (eventually with `pulldown-cmark`) produces an immutable derived representation and never writes back into the original Markdown.

## Consequences

### Positive

- Files are readable and editable by any Markdown tool.
- No database lock-in; recovery and backup are simpler.
- Easy future versioning with Git or other tools if desired.
- Clear separation between source and preview prevents data loss from rendering.
- Titles can be edited without touching document content or forcing front matter.

### Negative / trade-offs

- Without an index, listings may require reading directory entries and some metadata; large vaults need attention later.
- `vault.json` metadata updates are a shared write point for title operations and must remain atomic; large metadata maps may need redesign later.
- External file edits can conflict with open application state; detection/resolution is deferred.
- Documents added externally without metadata need fallback/reconciliation behavior.
- Third-party Markdown files may use different dialects/extensions; compatibility policy must be decided before implementing the renderer.
- Autosave recovery is best-effort and may lose the final debounce interval on abrupt termination.

## Alternatives considered

1. **SQLite as source of truth:** harms interoperability, contradicts “real Markdown files,” and adds migration/sync complexity.
2. **Mandatory YAML front matter:** useful for metadata, but adds app-specific format and parser dependency; deferred.
3. **Per-document JSON sidecar:** avoids polluting `.md`, but adds more files and possible desynchronization; deferred.
4. **Title derived only from first heading:** keeps metadata out of vault file, but makes a Google Docs-like title field awkward and couples title edits to document content.

## Related decisions

- ADR 0001: local-first.
- ADR 0002: private vaults.
- ADR 0004: layered architecture.
