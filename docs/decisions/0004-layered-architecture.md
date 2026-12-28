# ADR 0004 — Layered architecture

- **Status:** Proposed — awaiting review
- **Date:** 2026-12-28
- **Deciders:** Folium project

## Context

Folium started from the GNOME Builder Rust template with a minimal GTK4/Libadwaita application. To evolve safely — especially with a Markdown editor, rendered preview, private vaults, and file persistence — responsibilities must be organized without replacing Meson, creating an unnecessary Cargo workspace, or abandoning template conventions.

## Decision

Adopt four layers in a **single Cargo binary crate**:

1. **`core/`** — domain models, IDs, invariants, domain errors, and repository ports. Does not depend on GTK, Libadwaita, GLib, filesystem, `serde`, or network.
2. **`services/`** — use cases and orchestration. Depends only on `core` and the Rust standard library; does not know UI or concrete infrastructure.
3. **`infrastructure/`** — adapters: filesystem, JSON, private directory resolution via GLib, rendering adapter (`pulldown-cmark`). Implements ports/contracts.
4. **`ui/`** — widgets, controllers, dialogs, and GTK4/Libadwaita adapters. Calls services and never accesses files directly.

The original bootstrap files (`src/main.rs`, `src/application.rs`, `src/window.rs`) remain at the root as GNOME shell and composition root. `main.rs`/`application.rs` assemble concrete infrastructure and services; `window.rs` delegates to `ui/`.

Additional rules:

- Do not create a Cargo workspace without proven need.
- Do not move existing `.ui` files or GResources in this phase.
- Services are synchronous and GTK-independent; the UI uses GLib worker/thread mechanisms so filesystem operations do not block the GTK main thread.
- Markdown rendering is a service contract with a neutral view model; concrete implementation lives in infrastructure and presentation in UI.
- The initial editor/preview strategy is GtkSourceView 5 for editing, `pulldown-cmark` for parsing, native GTK widgets for preview, and no WebKitGTK in the MVP.
- Do not create empty modules or abstractions before the first real use case.
- English is the official repository language; gettext catalogs (`po/pt_BR.po` first) hold localized text.

## Consequences

### Positive

- Core is testable without a graphical environment.
- Low coupling between UI, rules, and persistence.
- Preserves the GNOME Builder template and minimizes churn in Meson/GResource.
- Allows changing renderer/persistence without changing the domain.
- Avoids a large reorganization early in the project.

### Negative / trade-offs

- In a single crate, the compiler does not prevent improper imports (for example, `core` importing GTK); discipline depends on review, conventions, and tests.
- There is a risk of over-layering; incremental simplicity must be actively preserved.
- Manual dependency injection at the composition root must be maintained as the application grows.
- Extracting the Core into a library crate may become necessary if real reuse appears, but it is not justified now.

## Alternatives considered

1. **Everything in `application.rs`/`window.rs`:** faster initially, but hinders testing and mixes domain, I/O, and UI.
2. **Multi-crate Cargo workspace from the start:** enforces boundaries at compile time, but adds build complexity contrary to the rule against unnecessary workspaces.
3. **Full hexagonal architecture with many traits and crates:** excessive for the MVP and increases maintenance cost.

## Related decisions

- ADR 0001: local-first.
- ADR 0002: private vaults.
- ADR 0003: Markdown storage.
- `docs/ARCHITECTURE.md` for module details, models, flows, and tests.
