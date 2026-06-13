# Yororen UI Wiki

This wiki documents **Yororen UI v0.3.0** — the headless-component,
swappable-renderer build of the library. v0.3 is a breaking release:
v0.2 was a single crate with internal `component` and `widget`
modules and a strong-typed Rust `Theme` struct (no JSON theme, no
renderer registry, no headless layer). Earlier v0.2-era wiki pages
have been rewritten; if a sample you read here fails to compile,
double-check the version banner at the top of the page.

> **Upgrading from v0.2?** v0.3 is a breaking release. Start at
> [Migration (v0.2 → v0.3)](Migration), then read
> [Changelog](Changelog).

## What is Yororen UI?

A reusable UI Components + Widgets library on top of Zed's
[`gpui`](https://github.com/zed-industries/zed) (via the
`gpui-ce` crate). It is opinionated about three things:

1. **Headless core** — every component is a `XxxProps` builder in
   `yororen-ui-core` with no bundled visual. The library decides
   *what a button is* (focusable, clickable, label + optional icon),
   not *what it looks like*.
2. **Swappable renderer** — a separate renderer crate
   (`yororen-ui-default-renderer` for the modern rounded look,
   `yororen-ui-brutalism-renderer` for the neo-brutalism look)
   registers trait impls against the core `RendererRegistry`. The
   same headless call produces a completely different visual.
3. **JSON-backed theme** — palettes and design tokens are
   `serde_json::Value` files, not Rust code. Author a JSON file,
   hand it to `default_renderer::install_with(cx, theme)`, ship.

The full story lives in
[Architecture: the 3-layer split](Design-Three-Layer-Architecture).
The mental model in one line: *theme JSON → renderer → headless → gpui-ce*.

## Getting started

- [Quick start](Guide-Quick-Start) — bootstrap a gpui app with
  `yororen_ui::renderer::install(...)` and render your first button.
- [Recommended practices](Guide-Recommended-Practices) — the rules
  the framework was built to enforce.
- [Composing UI (common patterns)](Guide-Composing-UI) — list rows,
  toolbar+content, modal forms.
- [Theming](Guide-Theming) — read theme values, author a custom JSON
  theme, swap at runtime.
- [Animation](Guide-Animation), [Notification](Guide-Notification) —
  the cross-cutting subsystems.

## Architecture

- [3-layer architecture](Design-Three-Layer-Architecture) — the
  canonical mental model: headless + renderer + theme JSON.
- [Design logic](Design-Logic) — components vs widgets, the three
  render pathways (`.apply(div)` / `.render(cx)` / custom element).
- [Keyed state](Design-Keyed-State), [Layout rules](Design-Layout-Rules),
  [Virtualization](Design-Virtualization) — what the headless layer
  doesn't decide for you.
- [Accessibility](Design-Accessibility),
  [Internationalization](Design-Internationalization) — the
  composable a11y / i18n primitives in `yororen-ui-core`.

## Recipes

Practical end-to-end examples, copy-and-adapt:

- [Settings form (Form + inputs + validation)](Guide-Recipes-Settings-Form)
- [Search + results list (SearchInput + VirtualList)](Guide-Recipes-VirtualList-Search)
- [Context menu on a list row (ContextMenuTrigger + Popover)](Guide-Recipes-ContextMenu)
- [Tree row (VirtualRow + ListItem + Disclosure)](Guide-Recipes-ListTreeRow)
- [Empty state](Guide-Recipes-EmptyState)

## Demos

Six runnable demos live in `crates/yororen-ui-demos/` (each is a
workspace member; the root `Cargo.toml` `[workspace] members` list
is the source of truth for what builds):

- `counter` — minimal counter, the canonical first example.
- `gallery_demo` — every component in one scrolling window.
- `inputs_demo` — text inputs, selects, forms, validation.
- `layers_demo` — the three render pathways side by side.
- `theme_showcase` — live theme switching across multiple JSON
  themes.
- `variant_showcase` — action / status / control variants.

Older v0.2-era demo folders (`flavor_gallery`, `theme_compare`,
`todolist`, `file_browser`, `popover_placement`, `tree_expanded`,
`toast_notification`, `headless demo`, `i18n_showcase`, `modal_a11y`,
`meta`) still exist on disk but are listed under `[workspace] exclude`
until each is ported to the v0.3 headless API — they are written in
the v0.2 component shape and do not compile.

See [Demos](Demos) for what each one demonstrates and how to run it.

## Reference

- [Components](Components) — index of all component pages.
- [Widgets](Widgets) — index of all widget pages.
- [Migration (v0.2 → v0.3)](Migration) — breaking-change walkthrough
  with before/after code.
- [Changelog](Changelog) — release notes for v0.3.0.

## Project info

- [About](About) — what Yororen UI is and is not.
- Repository: <https://github.com/MeowLynxSea/yororen-ui>
- License: Apache-2.0