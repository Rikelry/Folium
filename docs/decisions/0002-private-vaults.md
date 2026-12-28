# ADR 0002 — Private local vaults

- **Status:** Proposed — awaiting review
- **Date:** 2026-12-28
- **Deciders:** Folium project

## Context

Folium organizes documents into vaults. Project decisions establish that vaults are private and local, and that the application must operate with minimal Flatpak sandbox permissions. Markdown documents must remain real files, but the app must not require unrestricted `$HOME` access.

## Decision

- Each vault is a directory identified by a UUID inside the application's private data directory.
- The root directory is resolved by infrastructure using `glib::user_data_dir()` (respecting `XDG_DATA_HOME`), plus `folium/`:
  - native: normally `~/.local/share/folium/`;
  - Flatpak: inside the app's private directory (`~/.var/app/io.github.rikelry.Folium/data/folium/`).
- Each vault uses this structure:

```text
vaults/
└── <UUID>/
    ├── vault.json
    ├── documents/
    ├── attachments/
    └── recovery/
```

- `vault.json` stores vault metadata and a minimal document metadata map (document UUID to title/timestamps); it is not a document content store or full-text index.
- The vault display name is never used as a physical path; the UUID is the stable identity.
- Import and export use system XDG file portals. Folium does not request `--filesystem=home` or broad access to `~/Documents`.
- Access is restricted to the application's private directory; restrictive file/directory permissions are applied when supported.
- Paths received or derived from input are validated to prevent path traversal and escape from the vault root.
- `recovery/` holds temporary best-effort snapshots for pending changes and is not part of the user's document set.

## Flatpak security policy

- Private application storage only; no `--filesystem=home`, `--filesystem=host`, or broad XDG directory permissions.
- File access uses GTK4 file choosers backed by XDG desktop portals; portal paths are temporary and content is copied into the vault.
- No network permission in the final sandbox (`--share=network` must be removed from `finish-args` when the manifest is corrected).
- Sandbox isolation does **not** mean encryption at rest. Private storage and sandbox permissions isolate Folium from other apps, but documents remain plain Markdown readable by the OS user and anyone with access to the sandbox data directory. Encryption is outside the MVP and requires a future decision.

## Consequences

### Positive

- Minimal sandbox without unrestricted home read/write.
- Natural isolation between Folium data and other user files.
- Independent vaults are easy to migrate/export later.
- UUID avoids name conflicts and directory renames.
- Recovery snapshots can be confined to the same private volume.

### Negative / trade-offs

- Vaults are not directly browsable in file managers outside the sandbox; external access requires export or system mechanisms.
- Uninstalling the Flatpak or clearing application data may delete vaults; backup must be explicitly planned.
- Plain Markdown storage is not encrypted at rest.
- UUID-based filenames plus metadata-driven titles require reconciliation rules for externally added/removed files.
- A document title stored in `vault.json` needs atomic metadata updates independent from content autosave.

## Alternatives considered

1. **Vaults in a user-chosen folder (`~/Documents`):** more open, but requires broad Flatpak permissions and increases privacy risks.
2. **Hidden vault in `$HOME`:** still requires home access and complicates isolation.
3. **Encrypted vaults in the MVP:** increases key management, recovery, and usability complexity; deferred beyond the MVP.

## Related decisions

- ADR 0001: local-first.
- ADR 0003: Markdown storage.
- ADR 0004: layered architecture.
