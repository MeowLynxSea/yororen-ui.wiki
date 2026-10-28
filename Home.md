# Yororen UI

A headless-first component library for [gpui-ce](https://crates.io/crates/gpui-ce) 0.3.0.
Components carry data, state, and accessibility; a separate renderer decides what
they look like, and a JSON theme decides the renderer's colors and metrics.

```text
headless props  ──►  renderer (XxxRenderer)  ──►  gpui-ce element
(state + a11y)         (visuals, reads theme)        (painted)
                              ▲
                         theme JSON
```

That split is the whole idea: `button("save", cx)` describes a focusable,
clickable thing with a caption. `TokenButtonRenderer` paints it. Swap the
renderer and the same call produces Fluent pixels instead; swap the JSON and it
changes palette without touching a line of view code.

**Version 0.4.0** · Rust 1.95 · edition 2024 · gpui-ce 0.3.0 · gpui_ce_platform 0.3.0

## What you get

| | |
| --- | --- |
| 58 renderer slots | Buttons, inputs, selection, menus, lists, overlays, feedback, layout |
| Two renderers | Default (rounded, neutral) and WinUI (Fluent), both complete |
| JSON theming | No schema; dot-path reads; hot-swappable at runtime |
| Three locales | `en`, `zh-CN`, `ar` with RTL layout helpers |
| XML layer | `xml_file!` compiled to builder calls, with control flow and bindings |
| Custom renderers | One trait per component, one global registry, last-wins |

## When it fits

Yororen UI is a good fit when:

- You are building a desktop application on gpui-ce and want a component set
  larger than gpui's primitives.
- You need more than one visual language, or a brand palette that changes without
  a rebuild.
- You want the same widget to be reachable by keyboard and to behave correctly in
  RTL without writing two layouts.

It is a poor fit when:

- You need a web target — this is gpui only.
- You need screen-reader semantics beyond focus and keyboard navigation. gpui-ce
  0.3.0 has no public AccessKit bridge; focus, keyboard paths, and visual focus
  rings work, semantic announcement does not.
- You want a visual designer. Themes are JSON files and `cargo run`.

## Reading paths

### New to the library

1. [Getting started](Getting-Started) — install, boot sequence, first window.
2. [Architecture](Architecture) — the four layers and why they are separate.
3. [Development model](Development-Model) — props, state, events, `render` vs `apply`.
4. [Component index](Components) — find the component you need.

### Building a screen

1. [Component index](Components) — pick by task.
2. The matching category page — layout, text, actions, inputs, selection, menus,
   lists, overlays, feedback.
3. [Theming](Theming) — recolor it.
4. [Accessibility](Accessibility) — focus, escape, click-outside.

### Writing a renderer

1. [Architecture](Architecture) — where the registry sits.
2. [Renderers](Renderers) — install, switch, implement a trait, register it.
3. [Theming](Theming) — the key tree your renderer reads.

### Writing markup

1. [XML](XML) — `xml_file!`, bindings, control flow, a complete example.
2. [XML reference](XML-Reference) — tags, attributes, events, diagnostics.

## Documentation map

| Page | Covers |
| --- | --- |
| [Getting started](Getting-Started) | Dependencies, features, startup sequence, minimal app |
| [Architecture](Architecture) | Layers, crates, registry, render path, data flow |
| [Development model](Development-Model) | Factories, props, state ownership, events, composition |
| [Components](Components) | Inventory and decision table |
| [Layout](Components-Layout) | `column`/`row`/`center`/`stack`/`wrap`, spacing tokens |
| [Text and display](Components-Text) | Label, text, heading, icon, image, avatar, badge, tag |
| [Actions](Components-Actions) | Button, icon button, toggle, group, split, focus ring |
| [Inputs](Components-Inputs) | Seven text entries, switch, checkbox, radio, slider, form |
| [Selection](Components-Selection) | Select, combo box, listbox, grid view |
| [Menus](Components-Menus) | Dropdown items, menu, dropdown menu, context menus |
| [Lists](Components-Lists) | List item, table, tree, virtual lists, scroll view, disclosure |
| [Overlays](Components-Overlays) | Modal, popover, tooltip, overlay, paint order |
| [Feedback](Components-Feedback) | Progress, skeleton, empty state, notifications |
| [Theming](Theming) | Key map, tokens, custom themes, variants, live switching |
| [Renderers](Renderers) | Install, switch, custom renderer traits, registry |
| [Internationalization](Internationalization) | Catalogs, switching, placeholders, RTL |
| [Accessibility](Accessibility) | Focus, traps, click-outside, scroll lock, keyboard |
| [XML](XML) | `xml_file!` usage and end-to-end example |
| [XML reference](XML-Reference) | Every tag, attribute, directive, event |
| [Demos](Demos) | Nine runnable demos and what to read in each |
| [Troubleshooting](Troubleshooting) | Symptom → cause → fix |
| [Migration guide](Migration) | Upgrading from an earlier release |

## Install

```toml
[dependencies]
yororen_ui = "0.4"
gpui = { package = "gpui-ce", version = "0.3.0" }
gpui_ce_platform = "0.3.0"
```

The facade re-exports everything: `headless`, `theme`, `renderer`, `i18n`, `rtl`,
`a11y`, `animation`, `assets`, `notification`, the three locale crates, and — with
features — `xml` and `winui_renderer`.

```rust
use yororen_ui::headless::button::button;

button("save", cx)
    .caption("Save")
    .on_click(|_, _, _| { /* … */ })
    .render(cx)
```

`render` returns a `Stateful<Div>` painted by whichever `ButtonRenderer` is
registered. Nothing else in the call tells it to be rounded, dark, or 36 pixels
tall — the theme does.

## Project links

- [Repository](https://github.com/MeowLynxSea/yororen-ui)
- [crates.io](https://crates.io/crates/yororen_ui)
- [Demos](Demos) — nine runnable crates in the workspace
