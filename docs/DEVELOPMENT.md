# Folium Development Guide

**Status:** initial development and policy guide — Day 02

**Date:** 2026-12-28

**Scope:** documentation, language policy, and translation scaffolding; no application code, dependencies, Meson, Flatpak, or UI files were modified.

## 1. Project status

Folium started from the GNOME Builder Rust template for GTK4 + Libadwaita, with:

- Cargo for Rust compilation (`Cargo.toml`, `Cargo.lock`, a single binary crate).
- Meson/Ninja for build, installation, GResources, translations, GSettings schema, desktop file, metainfo, and D-Bus service.
- Flatpak as the intended distribution strategy.
- A minimal application with `FoliumApplication`, `FoliumWindow`, and the `window.ui` template (“Hello, World!”).

The previous technical audit recorded known issues that **are not fixed automatically** by this guide. See also:

- `docs/ARCHITECTURE.md`
- `docs/decisions/0001-local-first.md`
- `docs/decisions/0002-private-vaults.md`
- `docs/decisions/0003-markdown-storage.md`
- `docs/decisions/0004-layered-architecture.md`
- `ROADMAP.md`

## 2. Repository language policy

English is the **official language of the entire repository**.

All new repository content must be written in English, including:

- Rust source code.
- Module, function, variable, and type names.
- Code comments and documentation.
- `README.md` and technical Markdown files.
- AppStream metadata and desktop metadata.
- UI source strings.
- Commit messages.
- Development instructions, test names, and test data.

Do not introduce Portuguese identifiers, comments, or technical documentation. Portuguese user-facing text belongs **only** in gettext translation catalogs (`po/pt_BR.po` and future `po/*.po` files). Translators may write Portuguese inside catalog comments and `msgstr` values; all source `msgid` strings remain English.

Commit messages must be written in English, preferably using an imperative summary line (for example, `docs: define Folium technical architecture`).

## 3. Internationalization (gettext) policy

The application uses gettext for internationalization. English is the source language; Brazilian Portuguese (`pt_BR`) is the first supported translation.

Expected translation layout:

```text
po/
├── LINGUAS
├── POTFILES.in
├── pt_BR.po
└── meson.build
```

Current configuration:

- `po/meson.build` preserves `i18n.gettext('folium', preset: 'glib')`.
- `po/LINGUAS` registers `pt_BR` (keep entries sorted alphabetically).
- `po/POTFILES.in` lists files containing translatable strings, relative to the repository root, sorted alphabetically.
- `po/pt_BR.po` is a valid UTF-8 Brazilian Portuguese catalog.
- A catalog file must exist for every language listed in `LINGUAS`; Meson fails at setup if a listed `.po` file is missing.

### 3.1 Marking translatable strings in Rust

Use `gettext-rs` (already a dependency) and English string literals:

```rust
use gettextrs::{gettext, ngettext, pgettext};

let label = gettext("Open vault");
let count_label = ngettext("1 document", "{} documents", count);
let menu_label = pgettext("menu", "Open");
```

Rules:

- Keep `msgid` literals static and extractable; do not build translatable strings by concatenating translated fragments.
- Use `pgettext` / `C_` context when the same English word has different meanings.
- Add a `// Translators:` comment directly before a string when context is needed.
- Preserve format placeholders and accelerator markers (`_`) exactly.
- Any Rust file containing translatable strings must be listed in `po/POTFILES.in` (for example, `src/application.rs`). When new Rust modules add translatable strings, add them to `POTFILES.in` in the same change.

### 3.2 Marking translatable strings in GTK UI files

In GTK Builder `.ui` files, mark user-facing strings with `translatable="yes"`:

```xml
<property name="title" translatable="yes">Preferences</property>
<property name="title" translatable="yes" context="shortcut window">Quit</property>
```

Rules:

- Use `context="..."` for ambiguous strings (the existing `shortcuts-dialog.ui` uses `context="shortcut window"`).
- Keep source strings in English.
- Never hard-code translatable UI strings outside `.ui`/Rust files that are tracked in `POTFILES.in`.
- New `.ui` files with translatable strings must be added to `po/POTFILES.in`.

AppStream (`.metainfo.xml.in`), desktop (`.desktop.in`), and translatable GSettings schema (`.gschema.xml`) files are also listed in `POTFILES.in` when they contain translatable strings.

### 3.3 Extracting templates and updating catalogs

Run from the repository root after configuring Meson:

```bash
meson setup build
ninja -C build folium-pot
```

- `folium-pot` extracts strings from the files listed in `po/POTFILES.in` into `po/folium.pot` (generated template; do not edit it by hand).
- To update existing catalogs while preserving translations:

```bash
ninja -C build folium-update-po
```

This updates every `po/<lang>.po` listed in `LINGUAS` with `msgmerge`, preserving existing translations, marking obsolete entries, and flagging new/changed entries as fuzzy when needed.

Equivalent explicit merge for a single catalog:

```bash
ninja -C build folium-pot
msgmerge --update --backup=none po/pt_BR.po po/folium.pot
```

Catalog maintenance rules:

1. Preserve existing `msgstr` translations when updating catalogs; never reset a translation just because a source line number changed.
2. Resolve fuzzy entries before considering the catalog updated.
3. Remove obsolete entries only through normal `msgmerge` workflow, reviewing them first.
4. Keep the catalog header valid: `Language: pt_BR`, `Content-Type: text/plain; charset=UTF-8`, and plural forms.
5. Validate the catalog and build translations:

```bash
msgfmt --check -o /dev/null po/pt_BR.po
ninja -C build
meson test -C build
```

### 3.4 Adding a new language

1. Add the locale code to `po/LINGUAS` in alphabetical order.
2. Create `po/<lang>.po` from the generated template (for example, using `msginit --no-translator --locale=<lang> --input=po/folium.pot --output-file=po/<lang>.po`) and normalize the header to UTF-8.
3. Translate the catalog while preserving the `msgid` values.
4. Run `msgfmt --check` and rebuild.

### 3.5 Workflow for new or changed UI strings

1. Add or change the English source string in the `.ui`/Rust/metadata file, marked translatable as described above.
2. If a new file contains translatable strings, add it to `po/POTFILES.in` in sorted order.
3. Run `ninja -C build folium-pot` and `ninja -C build folium-update-po`.
4. Translate new/changed entries in `po/pt_BR.po` and resolve fuzzy entries.
5. Validate with `msgfmt --check`, build, and run tests.
6. Do not leave new UI strings outside the translation workflow.

## 4. Local prerequisites

Tools and versions observed during the audit:

| Tool | Observed version |
|---|---|
| Rust/Cargo | 1.100.1 |
| Meson | 1.12.1 |
| Ninja | 1.13.2 |
| Flatpak | 1.18.6 |
| GTK4 | 4.24.2 |
| Libadwaita | 1.10.0 |
| GLib/GIO | 2.90.2 |
| gettext-tools | 1.0 |

Complete Flatpak packaging also requires:

- `flatpak-builder` (not installed during the audit);
- `org.freedesktop.Sdk.Extension.rust-stable` compatible with the chosen runtime (not installed locally during the audit);
- `org.gnome.Platform//51` and `org.gnome.Sdk//51` (present during the audit).

## 5. Local build and execution

### 5.1 Direct Cargo compilation

```bash
cargo check --locked
cargo build
```

To avoid writing build artifacts into the source tree when running one-off checks, prefer an external target directory:

```bash
cargo check --locked --target-dir /tmp/folium-target
```

### 5.2 Meson/Ninja flow (current template)

```bash
meson setup build
ninja -C build
meson test -C build
meson install -C build
```

Important notes:

- The current `src/meson.build` generates `src/config.rs` from `src/config.rs.in` and copies it into the source tree. This is a known debt: Meson builds can make `git status` dirty. Do not work around it by changing the build without authorization/ADR.
- Meson also runs Cargo with `--target-dir` inside the build directory and an isolated `CARGO_HOME`.
- `src/config.rs` is versioned with installation paths (`/app/...`) used in Flatpak; local generation can overwrite that file. This should be resolved in a planned future task without rewriting the template hastily.

### 5.3 Current validations

```bash
glib-compile-schemas --strict --dry-run data
meson test -C build
msgfmt --check -o /dev/null po/pt_BR.po
```

`meson test` validates, when tools are available:

- generated desktop file;
- GSettings schema;
- AppStream metainfo with `appstreamcli validate --no-net`.

Validate `data/io.github.rikelry.Folium.desktop.in` only through the Meson-generated `.desktop` file; validating the `.in` file directly fails due to its extension.

### 5.4 Rust code quality

```bash
cargo fmt --check
cargo clippy --locked
```

During the audit, `cargo fmt --check` reported import-ordering differences and `cargo clippy` reported one warning in `application.rs`. Both remain pending authorized fixes.

## 6. Architecture conventions

### 6.1 Layer boundaries

- **`core/`:** models, IDs, rules, and ports. Do not import GTK, Libadwaita, GLib, `std::fs`, network, `serde`, or UI types. Must be testable without starting a graphical application.
- **`services/`:** use cases and orchestration. Depends only on `core` and the Rust standard library. Do not import GTK/Adwaita/GLib or concrete filesystem implementations.
- **`infrastructure/`:** persistence, JSON, filesystem, XDG resolution via GLib, and rendering adapter. Implements ports/contracts without leaking details into Core.
- **`ui/`:** widgets, controllers, dialogs, and GTK4/Libadwaita adapters. Never accesses files or repositories directly.
- **Composition root (`main.rs`/`application.rs`):** the only place that assembles concrete infrastructure and injects services into the UI.

Create only the modules needed for the current use case. Avoid empty folders, traits, and files.

### 6.2 Preserving the GNOME Builder template

- Keep `src/main.rs`, `src/application.rs`, `src/window.rs`, `src/config.rs.in`, `src/folium.gresource.xml`, `src/window.ui`, and `src/shortcuts-dialog.ui` in their current locations until an explicit migration decision exists.
- Preserve Meson, Cargo, GResources, GSettings, and integration files.
- Do not create a Cargo workspace without proven need.
- New internal Rust modules go in `src/core/`, `src/services/`, `src/infrastructure/`, and `src/ui/`.
- Register new `.ui`/resource files in `src/folium.gresource.xml` and, when translatable, in `po/POTFILES.in`.

### 6.3 Dependencies

Do not add dependencies without an explicit decision recorded in an ADR, including evaluation of:

- compatibility with the project's GTK4/Libadwaita versions and the Flatpak runtime;
- availability in the Flatpak runtime;
- impact on sandbox and attack surface;
- actual need for the MVP.

Candidate dependencies discussed but **not added in this stage**:

- `sourceview5` / GtkSourceView 5 for the Markdown editor;
- `pulldown-cmark` for Markdown rendering;
- JSON library for `vault.json` (for example, `serde` + `serde_json`);
- UUID generation (dedicated crate or GLib API, to be decided);
- temporary test tooling (for example, `tempfile`) as development dependencies.

## 7. UI ↔ service communication

- The UI calls services and receives `Result<T, ServiceError>`.
- Services are synchronous and do not know widgets. File operations run off the GTK main thread (for example, through GLib worker threads/tasks) and results are applied on the main thread.
- The UI does not call `std::fs`, does not open `vaults/` directly, and does not know the JSON persistence schema.
- The Markdown buffer is the source of truth; the rendered preview is derived and read-only.
- Service errors are presented with Libadwaita components and translatable messages; do not use `unwrap()` in runtime flows.
- Autosave is debounced after typing stops, uses atomic writes, exposes save-state indicators, preserves dirty data on failure, and uses best-effort recovery snapshots with explicit restore/discard prompts.

## 8. Storage and privacy

- Private application data lives under `glib::user_data_dir()/folium/` (inside the app's private directory in Flatpak).
- Planned structure: `vaults/<uuid>/vault.json`, `documents/`, `attachments/`, and `recovery/`.
- Documents are independent UTF-8 Markdown files named by document UUID; titles are stored in `vault.json` metadata without mandatory Markdown front matter.
- Writes must be atomic (temporary file in the same directory + rename).
- Import/export uses system XDG file portals; never add `--filesystem=home` to Flatpak.
- The final Flatpak sandbox must not request network permission; the current template manifest still has network allowances and invalid source configuration, pending separate correction.
- Never read or write user-selected paths outside portal flows.

## 9. Testing

### 9.1 Planned organization

- Core unit tests alongside modules (`#[cfg(test)]`) or in `tests/`.
- Service tests with in-memory fake repositories.
- Infrastructure integration tests using an injected temporary root directory.
- Rendering tests with Markdown input and expected view model.
- Guided manual UI tests and UI smoke tests where feasible.

### 9.2 Rules

- Tests must never touch `$XDG_DATA_HOME`, `$HOME`, or real vaults.
- Inject the root directory in `infrastructure/paths.rs` for isolation.
- Cover error paths: invalid JSON, unknown schema, invalid UTF-8, path traversal, symlinks, write failures, cancellation of import/export, autosave failures, and recovery restore/discard.
- Never use real user data in fixtures; create synthetic data in the test.
- Reference commands once Rust tests exist:

```bash
cargo test
cargo fmt --check
cargo clippy --locked
msgfmt --check -o /dev/null po/pt_BR.po
```

- Current `meson test` covers only metadata; integrating Rust tests into Meson/CI is a future task.

## 10. Flatpak build and distribution

The current `io.github.rikelry.Folium.json` manifest is **not yet ready for a reliable build**:

- the `file:///home/rikelry/Projetos` source is incorrect;
- Cargo crates are not vendored for an offline build;
- `--share=network` appears in the manifest;
- `flatpak-builder` and the Rust SDK extension are not installed locally;
- the target runtime is `org.gnome.Platform//51` with `org.freedesktop.Sdk.Extension.rust-stable`.

These points must be addressed in a dedicated stage with a vendoring strategy and without broadening sandbox permissions. Final permission policy: private app storage, portal-based file access, no broad Home filesystem permission, and no network permission. Sandbox isolation does not mean encryption at rest.

## 11. Documentation and decisions

- Relevant architectural decisions must be recorded as numbered ADRs in `docs/decisions/` (next available number: `0005`).
- The official roadmap keeps four versions: `0.1`, `0.2`, `0.3`, and `1.0` (`ROADMAP.md`).
- Process, dependency, storage-format, or permission changes require review before implementation.
- Do not commit/push without explicit authorization in the agreed workflow.

## 12. Known audit follow-ups

For reference, these remain open and outside the scope of this stage:

1. Fix the Flatpak manifest origin and offline build strategy.
2. Replace AppStream, desktop, icon, and README placeholders.
3. Align the metainfo release version with `0.1.0`.
4. Implement/register `app.preferences` and `app.shortcuts` actions and connect `shortcuts-dialog.ui`.
5. Resolve generated/versioned `src/config.rs`.
6. Expand translation coverage/locales beyond the initial `pt_BR` catalog setup.
7. Define actual GSettings usage.
8. Fix formatting/clippy and add tests/CI.
9. Remove unnecessary Flatpak permissions in a future authorized change.
10. Review `RUST_LOG` having no effect while no logging crate exists.
