# Folium Roadmap

This roadmap preserves the **four official versions** of the project: `0.1`, `0.2`, `0.3`, and `1.0`. Dates are not fixed; each version's scope will be refined in its own planning cycle without anticipating implementation in this stage.

## 0.1 — Foundation and local MVP

**Goal:** first functional, private, offline version centered on Markdown.

- Consolidate the layered architecture on top of the GNOME Builder template (core, services, infrastructure, ui).
- Implement private local vaults in the application's private data directory.
- Implement real, independent Markdown documents with atomic writes.
- Provide a hybrid Markdown editor: editing, rendered preview, and split mode.
- Import and export Markdown through system portals, without broad filesystem permissions.
- No synchronization, accounts, or external services.
- Working Flatpak package with minimal permissions and a reproducible build.
- Reviewed AppStream metadata, desktop file, icons, and basic i18n (English source with `pt_BR` as the first translation).
- Domain, service, and persistence tests, in addition to existing build validations.
- Official repository language policy documented and enforced (English for source, docs, metadata, and commit messages).

## 0.2 — Organization and user experience

**Goal:** make daily use smoother and more organized.

- Complete vault and document management in the interface (list, create, rename, organize, and delete safely).
- Local search across documents and/or titles.
- Application preferences with GSettings once real keys exist.
- Polish shortcuts, menus, dialogs, and accessibility.
- Adaptation for smaller screens and Linux mobile devices.
- Evaluate attachments (`attachments/`) as an optional feature, only with an approved model and decision.
- Performance improvements for lists and larger vaults.

## 0.3 — Data maturity and robustness

**Goal:** increase reliability, recovery, and performance without adding external services.

- Versioned `vault.json` migrations and compatibility policy.
- Error recovery, corrupted-vault diagnostics, and safeguards against data loss.
- Strategy for external file changes/conflicts and safe write locking.
- Bulk backup/export and recovery flows.
- Expanded automated tests, including failure scenarios and Flatpak tests.
- Optimizations for large vaults and rendering long documents.
- Consolidation of technical documentation and ADRs.

## 1.0 — Stable and distributable

**Goal:** stable version for broad distribution on Linux desktop and Linux mobile.

- Stable vault formats and compatibility, with documented migration policy.
- Complete accessibility and consistent desktop/mobile experience.
- Validated Flatpak packaging prepared for distribution (including Flathub requirements).
- Clear user documentation, licensing, privacy, and backup policy.
- Consolidated test coverage and release validation.
- Still local-first, with no synchronization or external services in the official scope.
