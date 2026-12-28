# ADR 0001 — Local-first

- **Status:** Proposed — awaiting review
- **Date:** 2026-12-28
- **Deciders:** Folium project

## Context

Folium aims to provide a document organization experience inspired by Google Docs, adapted to GNOME, while working with Markdown. The project prioritizes local operation, privacy, and a minimal Flatpak sandbox. Synchronization, accounts, and external services are not part of the MVP.

## Decision

Folium is **local-first**:

- All vaults and documents live in the application's private local storage.
- The application works fully offline in the MVP.
- There are no accounts, authentication, telemetry, synchronization, or external service calls in the MVP.
- Access to files outside the private directory happens exclusively through import/export mediated by system file portals.
- The Flatpak manifest must not request broad filesystem or network permissions for MVP features. The final sandbox must not include `--share=network` in `finish-args`; any future permission must be justified by a separate decision.
- The current template manifest still contains network allowances and other audit issues; they are pending a separate authorized correction and were not modified in this documentation stage.

## Consequences

### Positive

- Privacy by default and a smaller attack surface.
- Works without connectivity and without third-party servers.
- Simple data model: real local files.
- Enables incremental development and deterministic tests.

### Negative / trade-offs

- No automatic synchronization across devices; backup and transfer depend on export or the operating system.
- The user is responsible for backing up private application data.
- Collaborative or multi-user features are outside the initial scope.
- Removing the application or clearing Flatpak data may remove private vaults; this behavior and the backup policy must be documented for users.

## Alternatives considered

1. **Store documents directly in `~/Documents`:** easier external access, but requires broad filesystem permission in Flatpak and increases the privacy/security surface.
2. **Use a proprietary database:** contradicts the real Markdown file requirement and interoperability.
3. **Synchronization from the MVP:** greatly increases scope and introduces external services, contradicting established decisions.

## Related decisions

- ADR 0002: private vaults.
- ADR 0003: Markdown storage.
- ADR 0004: layered architecture.
