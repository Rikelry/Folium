# Folium Architecture

**Status:** Proposed for review — Day 02

**Date:** 2026-12-28

**Scope:** architectural definition; no application code, dependency, or feature was implemented in this stage.

## 1. Purpose and principles

Folium is a GNOME application for Linux desktop and Linux mobile devices, written in Rust with GTK4 and Libadwaita. Its goal is to provide an organization and usability experience inspired by Google Docs, adapted to GNOME design guidelines, while working exclusively with Markdown documents.

Architectural principles:

1. **Local-first and private by default:** vaults and documents live in the application's private data directory; no external service or synchronization is part of the MVP.
2. **Real files:** each document is an independent Markdown file readable by other tools.
3. **Minimal sandbox:** the application must not request broad access to `$HOME`; import and export use system portals.
4. **Clear boundaries:** domain and business rules do not know about GTK, Libadwaita, GLib, filesystem, network, or persistence format.
5. **Incremental simplicity:** do not create abstractions, crates, or empty layers before a concrete need exists.
6. **GNOME Builder template compatibility:** preserve Meson, Cargo, GResources, GSettings, integration files, and the original template structure.
7. **Single source of truth:** the edited Markdown text is the source of truth; the rendered view is a derived representation and never overwrites the original content.
8. **English as the repository language:** source code, identifiers, comments, documentation, metadata, UI source strings, and commit messages are written in English. Localized user-facing text lives exclusively in gettext catalogs.

## 2. Critical evaluation of the initial proposal

The initial four-layer proposal — UI, Application Services, Core, and Infrastructure — matches the project goals and is appropriate for Folium. The following adjustments refine it:

### 2.1 Strengths

- Separates domain rules from GTK details and persistence.
- Allows testing the core without starting a graphical application.
- Makes it possible to adopt GtkSourceView 5 and a Markdown renderer without contaminating the Core.
- Supports file portals without granting broad Flatpak filesystem permissions.

### 2.2 Points of attention

- **Risk of overengineering:** creating four layers with many modules before the first use case can produce ceremonial code. Layers must start small and grow only as real needs appear.
- **`core/` without GTK does not automatically mean without GLib:** to keep the Core genuinely pure and testable, it should not depend on GTK, Libadwaita, GLib, `serde`, `std::fs`, or network. GLib stays in infrastructure or UI/bootstrap.
- **Location of `ui/`:** the original template already has `src/application.rs` and `src/window.rs` at the root. Moving them to `src/ui/` would create unnecessary churn and diverge from the GNOME Builder template. Keep template files at the root as bootstrap/facade files and place new components, controllers, and dialogs in `src/ui/`.
- **`.ui` files and GResource:** `window.ui`, `shortcuts-dialog.ui`, and `folium.gresource.xml` should remain in `src/` at this stage to avoid changing the resource prefix or build flow. New UI resources can be added to the same GResource when implemented.
- **Single crate:** there is no need for a Cargo workspace. Folium can remain a single binary crate with internal modules. Layer boundaries are enforced by convention, review, and tests; extracting a library crate for the Core is only justified if real reuse or independent publication becomes necessary.
- **Persistence in the Core:** the Core must not receive arbitrary `PathBuf` values or know the physical directory layout. Infrastructure implements ports defined by the Core.
- **Services and UI:** the UI must not call infrastructure repositories directly. The composition root (`main.rs`/`application.rs`) assembles infrastructure and services; the UI receives configured services.

### 2.3 Compatibility with the current template

| Proposal | Current template | Recommended decision |
|---|---|---|
| `src/core/`, `src/services/`, `src/infrastructure/`, `src/ui/` | Template currently has only `main.rs`, `application.rs`, `window.rs`, and `config.rs` at the root of `src/` | Add new module directories when implemented, keeping original files at the root |
| Move `window.rs` into `src/ui/` | `window.rs` is part of the template and referenced by `main.rs` | Keep `window.rs` at the root as the UI entry point, delegating to components in `ui/` |
| Move `.ui` files | `folium.gresource.xml` references `window.ui` and `shortcuts-dialog.ui` in `src/` | Do not move them now; preserve the existing GResource |
| Use GLib to discover the private directory | Core must not depend on GLib | Resolve the directory in `infrastructure/paths.rs` with `glib::user_data_dir()` |
| Markdown rendering in the Core | Core must be free of presentation and external dependencies | Keep the source text in Core; rendering belongs to a service contract plus an adapter |
| New workspace `Cargo.toml` | Project rule: do not create a workspace without need | Keep a single binary crate with internal modules |

## 3. Final recommended architecture

Allowed dependency flow:

```text
main.rs / application.rs  (composition root + GNOME shell)
        │
        ├──> ui/ ───────────────┐
        │                       │
        └──> services/ ─────────┼──> core/
                                │
infrastructure/ ────────────────┘
        (implements Core/service ports)
```

Dependency rules:

- `core` depends on no other project layer.
- `services` depends only on `core` and the Rust standard library.
- `infrastructure` depends on `core`/`services` contracts and may use filesystem, GLib, JSON libraries, and the Markdown engine.
- `ui` depends on `services` and GTK4/Libadwaita/GLib.
- `main.rs` and `application.rs` are the composition root: they create concrete infrastructure, inject it into services, and hand services to the UI.
- No dependency arrow may point backwards: `core` does not import `services`, `infrastructure`, or `ui`; `services` does not import `ui` or concrete `infrastructure` details.

### 3.1 Proposed directory tree

The tree below is the target organization for upcoming stages. It was not created in this task.

```text
src/
├── main.rs
├── application.rs
├── window.rs
├── config.rs
├── config.rs.in
├── folium.gresource.xml
├── window.ui
├── shortcuts-dialog.ui
├── core/
│   ├── mod.rs
│   ├── error.rs
│   ├── ids.rs
│   ├── model/
│   │   ├── mod.rs
│   │   ├── vault.rs
│   │   └── document.rs
│   └── ports/
│       ├── mod.rs
│       ├── vault_repository.rs
│       └── document_repository.rs
├── services/
│   ├── mod.rs
│   ├── error.rs
│   ├── vault_service.rs
│   ├── document_service.rs
│   ├── import_export_service.rs
│   ├── autosave.rs
│   └── rendering.rs
├── infrastructure/
│   ├── mod.rs
│   ├── error.rs
│   ├── paths.rs
│   ├── fs_vault_repository.rs
│   ├── fs_document_repository.rs
│   ├── metadata_json.rs
│   └── markdown_pulldown.rs
└── ui/
    ├── mod.rs
    ├── controller.rs
    ├── editor/
    ├── preview/
    ├── dialogs/
    └── async_dispatch.rs
```

Notes:

- Create `core/model/`, `core/ports/`, and other modules only when real types exist; do not create empty modules just to match the tree.
- `src/ui/editor/` and `src/ui/preview/` will be the GTK adapters for editing and preview. They are planned directories only.
- `services/rendering.rs` defines a neutral rendering contract (for example, `RenderedDocument`/blocks and inlines independent of GTK). `infrastructure/markdown_pulldown.rs` implements it with `pulldown-cmark` in the future.
- Existing `.rs` and `.ui` template files are not moved or renamed.

## 4. Layer and module responsibilities

### 4.1 Bootstrap and GNOME shell

**`src/main.rs`**
- Initializes gettext and GResource as today.
- Creates the composition root: resolves paths, instantiates infrastructure repositories, builds services, and passes dependencies to the application.
- Contains no business rules and performs no direct vault file manipulation.

**`src/application.rs`**
- Remains an `adw::Application` subclass.
- Registers application actions and global shortcuts.
- Must not accumulate domain logic; UI actions delegate to services/controllers.
- Actions currently missing (`app.preferences`, `app.shortcuts`) will be addressed in the UI stage, not in this architecture definition.

**`src/window.rs`**
- Remains the main window entry point and uses `CompositeTemplate`.
- Delegates behavior to controllers/components in `ui/`.
- Does not access the filesystem directly.

**`src/config.rs` / `src/config.rs.in`**
- Constants generated by Meson (`VERSION`, `GETTEXT_PACKAGE`, `LOCALEDIR`, `PKGDATADIR`).
- `config.rs` being generated into the source tree is a known audit debt; it is not changed in this stage.

### 4.2 `core/` — domain

Responsibilities:

- Domain models (`Vault`, `Document`, value objects).
- Validated identifiers (`VaultId`, `DocumentId`).
- Invariants: valid vault name, well-formed IDs, valid textual content.
- Typed domain errors.
- Repository port traits describing required operations without exposing filesystem, JSON, or a database.
- No dependency on GTK, Adwaita, GLib, `std::fs`, `serde`, network, threads, or UI.

Illustrative port shape (names only; not implemented):

```text
VaultRepository
  list() -> Result<Vec<VaultSummary>, StorageError>
  load(id) -> Result<Vault, StorageError>
  create(vault) -> Result<(), StorageError>
  save(vault) -> Result<(), StorageError>

DocumentRepository
  list(vault_id) -> Result<Vec<DocumentSummary>, StorageError>
  load(vault_id, doc_id) -> Result<Document, StorageError>
  save(document) -> Result<(), StorageError>
  delete(vault_id, doc_id) -> Result<(), StorageError>
```

Ports belong in the Core or at the service boundary only when they represent application capability; the concrete placement of each trait is decided in the first implementation, avoiding unused interfaces.

### 4.3 `services/` — use cases

Responsibilities:

- Coordinate high-level operations: list/create/open vaults, create/list/load/save documents, import/export Markdown.
- Validate UI input before calling the Core/infrastructure.
- Orchestrate file transactions (for example, create directories and write metadata and content in a safe order).
- Translate domain and infrastructure errors into service errors suitable for the UI.
- Provide synchronous operations independent of GTK; the UI decides how to run them off the main thread when needed.
- Do not import GTK, Adwaita, GLib, `std::fs`, or concrete infrastructure types.
- Do not know about widgets, windows, or layout details.

Planned services:

- **`VaultService`:** list, create, open, update vault metadata, and delete vaults (deletion policy must be defined before implementation).
- **`DocumentService`:** list, create, load, save, rename, and delete documents in a vault.
- **`ImportExportService`:** import Markdown content into a vault and export a document as Markdown; receives or returns streams/bytes/files controlled by the UI, without opening GTK dialogs.
- **`autosave`:** debouncing/state coordination and recovery policy for pending document changes.
- **`rendering`:** converts `MarkdownSource` into a neutral visual representation (`RenderedDocument`), without mutating the original text and without GTK types.

### 4.4 `infrastructure/` — persistence and adapters

Responsibilities:

- Resolve the application's private data directory through GLib/XDG.
- Implement Core ports using `std::fs` and JSON.
- Guarantee atomic writes, UTF-8 encoding, path validation, and confinement inside the vault directory.
- Implement the Markdown rendering adapter with `pulldown-cmark`.
- Convert I/O and format errors into infrastructure errors with safe context.
- Contain no business rules and call no UI APIs.

Planned files:

- **`paths.rs`:** resolves the application data root (`glib::user_data_dir()`), injectable in tests; never builds paths directly from `$HOME`.
- **`fs_vault_repository.rs`:** discovery, reading, and atomic writing of `vault.json` and vault directories.
- **`fs_document_repository.rs`:** reading/writing Markdown files in `documents/` and recovery snapshots in `recovery/`.
- **`metadata_json.rs`:** versioned metadata serialization/deserialization (JSON dependency to be decided before implementation; no dependency was added now).
- **`markdown_pulldown.rs`:** implements the rendering contract.

### 4.5 `ui/` — presentation

Responsibilities:

- GTK4/Libadwaita widgets and screens: vault list, document navigation, editor, preview, and dialogs.
- Screen state/controller (current selection, view mode, loading/error states, save state).
- Editing adapter for GtkSourceView 5 (when the dependency is approved).
- Presentation of the rendered document in native GTK widgets; the UI never modifies the original Markdown when rendering.
- Conversion of service errors into user-facing messages (`AdwToast`, `AdwBanner`, `AdwAlertDialog`), using gettext.
- Dispatching potentially blocking operations off the main thread and applying results on the main thread.
- Never accesses the filesystem, JSON, or vault directories directly.
- Never exposes GTK types to services/Core.

## 5. Initial domain models

The models below are conceptual. Concrete types, field visibility, and serialization are defined during implementation.

### 5.1 Identifiers and values

```text
VaultId         validated newtype for a vault UUID
DocumentId      validated newtype for a document UUID
Timestamp       UTC instant, represented neutrally in the Core
MarkdownSource  raw UTF-8 Markdown content
```

Rules:

- `VaultId` and `DocumentId` are immutable during the object's lifetime.
- IDs are validated before any path composition.
- The Core does not accept absolute paths or `..` segments as vault/document identity.

### 5.2 `Vault`

```text
Vault {
  id: VaultId,
  name: String,
  schema_version: u32,
  created_at: Timestamp,
  updated_at: Timestamp,
  documents: DocumentMetadataMap,
}
```

- `name` is display metadata only; it is never used as a directory name.
- `schema_version` starts at `1` and enables future `vault.json` migrations.
- The vault physical path does not belong to the domain model.
- `documents` stores per-document metadata (at minimum the display title), never document content.

### 5.3 `VaultSummary`

```text
VaultSummary {
  id: VaultId,
  name: String,
  updated_at: Timestamp,
}
```

Used in listings to avoid loading unnecessary content.

### 5.4 `Document`

```text
Document {
  id: DocumentId,
  vault_id: VaultId,
  title: String,
  content: MarkdownSource,
  created_at: Timestamp,
  updated_at: Timestamp,
}
```

- `content` is the original Markdown text, without rendering transformations.
- `title` comes from vault metadata, with a read-only fallback when metadata is missing.
- `created_at` comes from vault metadata when available; `updated_at` comes from filesystem metadata for the `.md` file.
- The Markdown file is the source of truth for content; `vault.json` is not a content index.

### 5.5 `DocumentSummary`

```text
DocumentSummary {
  id: DocumentId,
  title: String,
  updated_at: Timestamp,
}
```

### 5.6 Document identity and title metadata

- **Physical filename:** `documents/<document-uuid>.md`. The UUID is the stable identity and is never derived from the title.
- **Content:** only Markdown UTF-8 is stored in the `.md` file. No mandatory front matter and no Folium-proprietary header are embedded in document files.
- **Title storage:** document titles are stored in `vault.json` under a `documents` object keyed by document UUID:

```json
{
  "schema_version": 1,
  "id": "550e8400-e29b-41d4-a716-446655440000",
  "name": "My vault",
  "created_at": "2026-12-28T12:00:00Z",
  "updated_at": "2026-12-28T12:00:00Z",
  "documents": {
    "6f1d8a74-5c2e-4d1a-9b0f-3a6a2c8e4b21": {
      "title": "Meeting notes",
      "created_at": "2026-12-28T12:05:00Z"
    }
  }
}
```

- **Title update strategy:** creating, renaming, or deleting a document updates only the `documents` entry in `vault.json` using atomic write. Renaming a title never rewrites or reformats the Markdown file.
- **Autosave separation:** saving document content updates only `documents/<uuid>.md`; it does not rewrite `vault.json`. This avoids metadata contention on every autosave.
- **Missing metadata:** a Markdown file added externally or a document whose metadata entry is absent receives a temporary display fallback (for example, “Untitled” or a derived first-level heading). The fallback may be persisted only during an explicit metadata operation or save, never by silently rewriting the Markdown content.
- **Orphan metadata:** a metadata entry without a corresponding `.md` file is reported/ignored in listings and is not automatically deleted.
- **Updated timestamp:** derived from the Markdown file's filesystem metadata, keeping content saves independent from metadata writes.
- **No front matter:** YAML front matter or other app-specific Markdown headers are not required. Optional interoperability with user-authored front matter is a deferred decision.

### 5.7 Attachment metadata

The `attachments/` directory is part of the conceptual structure, but an attachment model is not required for the initial MVP. Its modeling (`AttachmentId`, document association, MIME type, size) is deferred until an approved use case exists.

## 6. Storage, autosave, and recovery strategy

### 6.1 Location

The private application data directory is resolved by infrastructure using `glib::user_data_dir()` (respecting `XDG_DATA_HOME` natively and the Flatpak private directory when packaged).

Conceptual structure:

```text
<user_data_dir>/folium/
└── vaults/
    └── <UUID>/
        ├── vault.json
        ├── documents/
        │   └── <document-uuid>.md
        ├── attachments/
        └── recovery/
            └── <document-uuid>.md
```

Inside Flatpak, `$XDG_DATA_HOME` already points to the application's private directory (`~/.var/app/io.github.rikelry.Folium/data`), so access does not require `--filesystem=home` or permission to `~/Documents`. `recovery/` holds best-effort crash-recovery snapshots and is not part of the user's document set.

### 6.2 Persistence rules

- **Source of truth:** Markdown files; no proprietary database in the MVP.
- **UTF-8:** documents are UTF-8 text; invalid files must produce a clear error and must never be silently overwritten.
- **Atomic writes:** create a temporary file in the destination directory, write, sync when applicable, and rename to the destination; remove temporary files on failure. This applies to `vault.json`, `.md` documents, and recovery snapshots.
- **Vault creation:** create a temporary directory, create `documents/`, `attachments/`, `recovery/`, atomically write `vault.json`, and only then rename the directory to `<UUID>`; clean up partial artifacts on error.
- **Path validation:** never concatenate user input as a path; validate IDs and confirm that the resolved path remains inside the vault root. Handle symlinks conservatively.
- **Concurrency:** the application is single-instance via GApplication; writes must still be serialized to a single writer per vault. Detection of external changes and inter-process locking are deferred decisions.
- **Permissions:** private directories with restrictive permissions (`0700`) and files with `0600` when supported by the filesystem.
- **No automatic destructive cleanup:** a corrupted vault or document must never be deleted automatically; the error is surfaced to the user.
- **No mandatory cache:** listing documents can read the directory and required file metadata; a search/performance index is deferred.

### 6.3 Import and export flow

**Import:**
1. The UI opens the GTK4 file chooser, which uses the system portal inside Flatpak.
2. The user selects a Markdown file; the portal grants access to that selected file.
3. The UI hands the `ImportExportService` a readable stream/file (or bytes initially).
4. The service validates size/encoding according to future policy and writes the content as a new document (or attachment, when approved) inside the vault through infrastructure.
5. The portal-mounted path is neither stored nor reused; content is copied into the vault.

**Export:**
1. The service obtains/generates the original Markdown from the vault document.
2. The UI opens the save chooser via portal.
3. The content is written to the user-selected destination; cancellation leaves the vault unchanged.
4. On error, the UI shows a message and no partial file remains in the vault.

No broad filesystem permission will be added to the Flatpak manifest to support this flow.

### 6.4 Automatic saving

Autosave is planned as a UI/service coordination mechanism, not implemented in this stage:

- **Debounce:** saving starts after typing stops, with an initial target debounce window in the 600–1000 ms range, exposed as a tuning constant/decision. It is not a fixed requirement yet, and it must be adjusted by testing.
- **Only dirty documents are saved:** saving is triggered when the buffer differs from the last successfully saved content and the document is still open.
- **Atomic writes:** every autosave uses the same temp-file + rename strategy, so the last valid file is not truncated if the process crashes mid-write.
- **Save-state indicator:** the UI exposes a visible, accessible save state near the document header: `Saved`, `Unsaved changes`, `Saving…`, and `Save failed`. State transitions are driven by the autosave service/controller, never inferred solely from timers.
- **Error handling:** on save failure, the in-memory buffer remains intact and dirty, the save state becomes `Save failed`, the user receives non-blocking feedback (banner/toast) with retry, and the error is logged. The application must not clear dirty state or discard content on failure.
- **Pending changes on close/quit:** window close/quit requests attempt to flush pending saves; if a save cannot complete, the user is warned and may cancel closing or discard explicitly. No silent data loss.
- **Recovery:** while changes are dirty/pending, a best-effort recovery snapshot is atomically written to `recovery/<document-uuid>.md`. On successful save, the recovery snapshot is removed. On startup, if a recovery snapshot exists and is newer/different from the saved document, the UI offers explicit **Restore** or **Discard** actions; it never silently overwrites the main document. Recovery is not a transactional database and may lose the last debounce interval on abrupt termination, but it protects confirmed dirty edits where possible.

### 6.5 Concurrent/blocking filesystem work

Filesystem and Markdown operations must never block the GTK main thread:

- `services` remain synchronous and independent of GTK.
- The UI dispatch layer (`ui/async_dispatch.rs`, planned) runs blocking calls in GLib worker threads/thread pool or an equivalent GLib async task mechanism, then delivers results back to the main context before touching any widget.
- Data crossing threads is owned/sendable (IDs, strings, plain models); no GTK object is touched from a worker thread.
- Operations on the same vault are serialized to preserve single-writer semantics. Rapid document switches use request generations/tokens so stale completions are discarded.
- Long operations (vault scan, import/export, large save or rendering) expose cancellation or busy state where appropriate.
- The preview renderer may run off the main thread with debounce for large documents; short renders may be scheduled after the source update is committed.
- Errors are converted on the main context and presented through UI error handlers.

## 7. UI ↔ service communication

- The UI (`ui/` controllers) calls service methods and receives `Result<T, ServiceError>`.
- Services are synchronous and GTK-agnostic. For I/O operations, the UI dispatches calls to a GLib worker/thread pool and returns to the main thread before touching widgets.
- The composition root injects services into the window/controller; there is no global filesystem singleton and no direct repository access from the UI.
- The UI holds only presentation state (navigation, editor mode, selection, dirty/save state). Domain state belongs to Core/services.
- The editor keeps the Markdown buffer as the source of truth. In split mode, source edits trigger derived rendering (with debounce later); preview is read-only and never writes rendered HTML/view models back into the source buffer.
- The three view modes are UI states: **Edit**, **Preview**, and **Split**. The visual representation is an immutable view model produced by the rendering service.
- Service errors become non-destructive feedback (toast/banner/dialog) with translatable English source messages; runtime flows must not use `unwrap()`.

### 7.1 Markdown editing and rendering strategy

Confirmed for the initial implementation (dependencies are not added in this stage):

- **GtkSourceView 5** for Markdown editing in GTK4, providing syntax highlighting, undo/redo, and a mature text buffer. The corresponding `sourceview5` crate version must be evaluated and approved before implementation; it belongs strictly to `ui/`.
- **`pulldown-cmark`** as the pure-Rust Markdown parser/renderer, without GTK or network. It stays behind the rendering contract; the Core does not know the library.
- **Native GTK widgets** for preview in the MVP, built from a neutral view model. **WebKitGTK is not used in the MVP**, avoiding extra attack surface, weight, and packaging complexity.
- **Separation:** the renderer receives `MarkdownSource` and returns a presentation structure; it never modifies the text or writes to the file.

## 8. Flatpak security model

- **Private application storage:** all vaults and documents live under the application's private data directory resolved via GLib/XDG, which maps to the Flatpak app data directory. The app does not use `~/Documents` or arbitrary `$HOME` paths.
- **File access through XDG portals:** importing and exporting files uses GTK4 file choosers backed by XDG desktop portals. Portal-granted paths are temporary selections; content is copied into the vault and the path is not persisted.
- **No broad Home filesystem permission:** the final sandbox must not include `--filesystem=home`, `--filesystem=host`, or broad XDG directory permissions.
- **No network permission:** Folium is local-first and the MVP has no network features. The final Flatpak sandbox must not include `--share=network` in `finish-args`. The current template manifest still contains network allowances and other audit issues; correcting the manifest is a separate authorized task and was not changed in this stage.
- **Sandbox isolation is not encryption at rest:** private storage and sandbox permissions isolate the app from other apps, but documents are stored as plain Markdown readable by the OS user and anyone with access to the sandbox data directory. Encryption at rest is not part of the MVP and requires a future decision.
- **Cleanup/minimal build:** unnecessary build artifacts should be removed from the Flatpak package; dependencies must be vendored or otherwise made available for an offline reproducible build in a later packaging task.

## 9. Error handling

- **Domain (`core::error`):** invariant and validation errors without I/O details.
- **Services (`services::error`):** use-case errors, including input validation, not found, conflict, cancellation, and wrapped storage/rendering failures.
- **Infrastructure (`infrastructure::error`):** I/O errors, invalid JSON, unsupported schema, invalid encoding, path outside the vault, and atomic-write failures; preserve internal cause for diagnostics without leaking sensitive paths to the UI.
- **UI:** maps errors to clear, translatable messages and possible actions (retry, choose another file, report corruption). User cancellation is not a fatal error.
- **Panics:** forbidden in runtime flows; `unwrap`/`expect` only for invariant initialization or tests. The current `show_about()` with `active_window().unwrap()` is an example to fix in an authorized stage.
- **Logging:** use GLib facilities (`g_warning!`/`g_debug!` via the existing crate) or a future structured solution; current `RUST_LOG` has no effect because there is no logging crate.
- **External files:** errors in user files must never cause automatic deletion or silent overwrite.

## 10. Testing strategy

1. **Core (pure unit tests):** ID/name validation, model invariants, title/encoding rules, and error conversions; no GTK, GLib, or real filesystem.
2. **Services (unit tests with fakes):** in-memory repositories implementing ports; test list/create/open/save/import/export, call ordering, validation errors, and absence of writes on failure; test autosave state transitions and recovery decisions with a fake clock/scheduler.
3. **Infrastructure (integration tests with an injected temporary directory):** `vault.json` round-trip, Markdown read/write, atomic writes, temporary-file cleanup, invalid UTF-8, corrupted JSON, unknown schema, path traversal, symlinks, title metadata updates, and recovery snapshot behavior; never use real user directories.
4. **Rendering:** input/output tests for the view model across common Markdown and supported extensions (headings, lists, code, tables/task lists if enabled), without GTK dependency.
5. **UI:** guided manual tests and smoke tests in a graphical/headless environment where feasible; avoid brittle pixel tests early. Critical actions (open, save, import, export, view modes, restore/discard recovery) need a verification script.
6. **Build/packaging validation:** keep `meson test` (desktop, schema, AppStream) and add `cargo test`, `cargo fmt --check`, `cargo clippy`, and gettext catalog validation (`msgfmt --check`) in a future development/CI flow.
7. **Flatpak tests:** validate file portals, minimal permissions, and Wayland/X11 behavior; repeat on Linux mobile when available.

## 11. Internationalization

- English is the source language and the official repository language.
- The application uses gettext (`gettext-rs` in Rust; `translatable="yes"` in GTK UI files) with `po/meson.build` using `i18n.gettext('folium', preset: 'glib')`.
- `pt_BR` is the first supported translation and is registered in `po/LINGUAS` with `po/pt_BR.po`.
- New user-facing strings must follow the workflow documented in `docs/DEVELOPMENT.md`, including `POTFILES.in`, template extraction, catalog updates, and translation review.

## 12. Risks and deferred decisions

### Risks

- **Document title/naming:** storing titles in `vault.json` must stay synchronized with files; missing/orphan entries need explicit reconciliation rules.
- **External changes:** Markdown files may be edited outside the application; conflict detection and reload are not part of the MVP.
- **Autosave/recovery edge cases:** abrupt termination can lose the last debounce interval; recovery snapshots require careful stale-file handling and user prompts.
- **Linux mobile portals:** file chooser availability and behavior may vary across compositors; requires practical validation.
- **Future dependencies:** `serde`/`serde_json`, UUID generation, `pulldown-cmark`, `sourceview5`, and test tooling require decisions and updates to `Cargo.toml`/`Cargo.lock` and the Flatpak manifest.
- **Single-crate boundaries:** the compiler does not prevent `core` from importing GTK/GLib; discipline and review are required. Consider crate separation only when proven necessary.
- **Current template issues:** source-tree `config.rs`, invalid Flatpak origin/network allowances, placeholder metadata, and missing UI actions remain known audit items pending authorized fixes.
- **Privacy versus backup:** private vaults are not automatically visible to other apps; backup/export must be planned.
- **No encryption:** “private” means sandbox/logical isolation and local permissions, not encryption at rest.

### Deferred decisions

- Final Markdown filename naming trade-off (`<uuid>.md` is fixed for physical identity; display/title behavior may evolve).
- Optional YAML front matter or sidecar metadata interoperability.
- Attachment model and scope.
- Inter-process locking and external change detection.
- Deletion policy (confirmation, trash, retention).
- `vault.json` schema migration mechanics.
- Supported Markdown extensions (strict CommonMark versus GFM/tables/task lists).
- Autosave debounce final value, maximum file size, and large-document behavior.
- Local search and indexing.
- JSON library and UUID generation choices.
- Native GTK preview versus WebKitGTK.
- Multiple windows/tabs and state synchronization.
- Initial translation coverage and future languages beyond `pt_BR`.
- Backup/bulk export policy and possible future encryption.

## 13. Relationship to the audit

This architecture does not automatically fix the audit findings. The following remain pending for authorized stages:

- Flatpak manifest with invalid Git origin and build without vendoring/network policy;
- AppStream/desktop/icons metadata still using template placeholders;
- missing `app.preferences` and `app.shortcuts` actions;
- unused `shortcuts-dialog.ui`;
- generated and versioned `src/config.rs`;
- formatting/clippy issues and missing tests;
- empty/unused GSettings;
- repository/translation workflow refinements beyond the initial policy and catalogs created in this stage.
