# About Yororen UI

Yororen UI is a reusable UI Components + Widgets library built on
top of Zed's [`gpui`](https://github.com/zed-industries/zed),
distributed via the [`gpui-ce`](https://crates.io/crates/gpui-ce)
crate. It is opinionated about one thing: **a button is not a
visual, it is a focusable, clickable thing with a label and an
optional icon** — and the visual is a swappable plug-in.

The library is shaped around three independently-versioned layers
you compose at the import boundary:

| Layer | Crate | Role |
|---|---|---|
| **headless** | [`yororen-ui-core`](https://crates.io/crates/yororen-ui-core) | data + state machine + a11y. No visual decisions. |
| **renderer** | [`yororen-ui-default-renderer`](https://crates.io/crates/yororen-ui-default-renderer) (or `-brutalism-`) | turns props into a styled `Div`. 54 marker slots, filled with `Token*` or `Brutal*` impls. |
| **theme** | a JSON file | palette + tokens the renderer reads by path. |

The meta-crate [`yororen-ui`](https://crates.io/crates/yororen-ui)
re-exports core + the default renderer + three bundled locales, so
most apps only need a single dependency.

The full architecture write-up lives in
[3-layer architecture](Design-Three-Layer-Architecture).

## Goals

- **A consistent, theme-driven design system.** Every visual knob
  (background, foreground, border, padding, radius, hover, active,
  animation timing) reads from a JSON theme. Customising a brand is
  shipping a JSON file, not a fork.
- **Performance-friendly UI by default.** Long lists go through
  `VirtualList` / `VirtualRow`. State changes invalidate the right
  `Entity<T>` and nothing else. Stable `.id(...)` / `.key(...)` on
  stateful children is the rule, not the suggestion.
- **Composability over coverage.** Every component is a `XxxProps`
  builder in the headless layer. Renderers are trait impls registered
  against a global `RendererRegistry`. You can write a custom
  renderer for one component without forking the rest.
- **Pragmatic a11y.** Focus handles, focus traps, click-outside
  guards, scroll-lock guards, keyboard navigation — opt in per
  element via composable modules in `yororen-ui-core/src/a11y/`.
- **Multi-locale out of the box.** Three bundled locales
  (`en`, `zh-CN`, `ar`) ship in the meta-crate; `ar` flips the layout
  to RTL via `cx.i18n().text_direction()`. App strings are JSON
  `TranslationMap`s layered on top.
- **Embedded assets.** 13 universal SVG icons live in
  `yororen-ui-core/assets/icons/`; a `CompositeAssetSource` lets your
  app ship its own alongside.

## Non-goals

- **This is not a full application framework.** It focuses on UI
  building blocks. Window management, command palette, project
  tree, editor buffer, language server — those are your app's
  problem.
- **This is not a designer surface.** There is no live "drag this
  control" editor. Theme customisation is editing a JSON file and
  `cargo run`.
- **This is not a cross-platform widget abstraction.** Yororen UI
  only runs on the platforms `gpui` runs on (macOS, Linux, Windows
  desktop). It does not target web or mobile.
- **The headless layer is the source of truth, not a soft suggestion.**
  Renderers are plug-ins, but the headless contract (which events
  fire, which keys are bound, which ARIA roles are exposed) is
  non-negotiable. Custom renderers that skip focus wiring will look
  fine until the user tabs into the app.
- **The brutalism renderer is not a "skinning API".** It is one
  shipped alternative visual. It is **not** a base class for
  building your own look — for that, write a renderer crate and
  register it via `cx.register_renderer_arc`.

## Status: v0.3.0

The library is at **v0.3.0** (released 2026-06-12). v0.3 is the
first release built on the headless core + swappable renderer
split. v0.2 was a single crate (`yororen_ui`) with internal
`component` and `widget` modules and a strong-typed Rust `Theme`
struct (no JSON theme, no renderer registry, no headless layer);
v0.2-era wiki pages have been rewritten to match v0.3. See the
[Migration guide](Migration) and the [Changelog](Changelog) for the
full list of breaking changes.

v0.3.0 ships:

- 6 demos in `crates/yororen-ui-demos/` (counter, gallery_demo,
  inputs_demo, layers_demo, theme_showcase, variant_showcase).
- 54 default `TokenXxxRenderer` impls and 54 brutalism
  `BrutalXxxRenderer` impls, one per marker slot in
  `yororen-ui-core/src/renderer/markers.rs`.
- 3 bundled locales (`en`, `zh-CN`, `ar`).
- 1 system theme per light/dark mode for the default renderer; 1
  per light/dark for the brutalism renderer.

## License

Yororen UI is licensed under the Apache License, Version 2.0. It is
built on top of `gpui` (Zed Industries), also Apache-2.0. See
`LICENSE` and `NOTICE` in the repository root for attribution
details.