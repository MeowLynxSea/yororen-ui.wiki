# Home

Yororen UI is a UI component library for [GPUI](https://github.com/zed-industries/zed) (via the [`gpui-ce`](https://crates.io/crates/gpui-ce) crate).

A button is not a visual — it is a focusable, clickable thing with a label and an optional icon. The visual is a plug-in.

```text
theme JSON  ─▶  renderer (XxxRenderer)  ─▶  headless (XxxProps)  ─▶  gpui-ce
```

- **Headless** (`yororen-ui-core`) — data, state, a11y. No visual decisions.
- **Renderer** (`yororen-ui-default-renderer` or `yororen-ui-brutalism-renderer`) — turns props into a styled div. Swap the renderer, change the entire look.
- **Theme** — a JSON file. The renderer reads paths like `action.primary.bg`; missing paths fall back to renderer defaults.

## Get started

- [Quick start](Guide-Quick-Start) — bootstrap a GPUI app and render your first component.
- [Recommended practices](Guide-Recommended-Practices) — the rules every app converges on.
- [Composing UI](Guide-Composing-UI) — list rows, toolbar + content, modal forms.
- [Theming](Guide-Theming) — read tokens, write a JSON theme, swap at runtime.

## Architecture

- [3-layer architecture](Design-Three-Layer-Architecture) — the mental model.
- [Keyed state](Design-Keyed-State) — why `.id(...)` survives re-renders.
- [Layout rules](Design-Layout-Rules) — what headless factories don't decide.
- [Virtualization](Design-Virtualization) — `VirtualList` and `VirtualRow`.
- [Accessibility](Design-Accessibility) — `a11y/*` primitives.
- [Internationalization](Design-Internationalization) — `cx.t(...)`, RTL, locales.

## Recipes

- [Settings form](Guide-Recipes-Settings-Form) — `Form` + inputs + validation.
- [Search + results](Guide-Recipes-VirtualList-Search) — `SearchInput` + `VirtualList`.
- [Context menu](Guide-Recipes-ContextMenu) — `Popover` + right-click.
- [List / tree row](Guide-Recipes-ListTreeRow) — `VirtualRow` + `ListItem`.
- [Empty state](Guide-Recipes-EmptyState) — `EmptyState`.

## Demos

- [Demos](Demos) — 7 runnable apps under `crates/yororen-ui-demos/`.

## Reference

- [Components](Components) — every headless factory, one entry each.
- [Widgets](Widgets) — composed multi-component patterns.
- [Changelog](Changelog).

## Project

- [About](About) — what Yororen UI is and is not.
- Repository: <https://github.com/MeowLynxSea/yororen-ui>
- License: Apache-2.0