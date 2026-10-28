# Components

58 components, grouped into nine pages. This page is the index: what exists, what
each thing is called, and which page documents it.

## How a component is used

Every component is a factory function that returns a props struct:

```rust
use yororen_ui::headless::button::button;

button("save", cx)            // props: id, focus handle, defaults
    .caption("Save")          // builder methods
    .on_click(|_, _, _| {})   // event
    .render(cx)               // terminal: renderer paints it
```

Three terminals exist, and each component supports the ones that make sense for
it:

| Terminal | Returns | What it does |
| --- | --- | --- |
| `.render(cx)` | `Stateful<Div>`, `Div`, or `AnyElement` | Looks up the renderer, composes the visual, attaches a11y |
| `.render(cx, window)` | same | For components that need a window while rendering (text entries, tree rows, virtual lists) |
| `.apply(div)` | `Stateful<Div>` | Attaches id, focus handle, and click handler to your own div — no visuals |

```rust
use gpui::{InteractiveElement, ParentElement, Styled, div, px};

button("save", cx)
    .on_click(|_, _, _| {})
    .apply(div().bg(gpui::black()).px(px(12.)).py(px(6.)).rounded(px(6.)))
    .child("Save")
```

See [Development model](Development-Model) for when to use which.

## Import paths

```rust
use yororen_ui::headless::button::button;          // canonical
use yororen_ui::headless::text_input::text_input;  // needs &mut Window in render
use yororen_ui::headless::layout::{column, row, center};  // layout primitives
use yororen_ui::renderer::markers;                 // registry keys
```

`yororen_ui::headless` also re-exports many factories at its root (for example
`yororen_ui::headless::button` names the function, not the module), but the set is
not complete — selectors, overlays, and forms are only reachable through their
modules. Prefer the explicit `headless::xxx::xxx` form; it always works.

## Stateful components

Most components are pure props: create, configure, render. Ten own state and
are passed in as an `Entity`:

| State entity | Used by | Created with |
| --- | --- | --- |
| `SelectState` | Select | `SelectState::new(cx)` |
| `ComboBoxState` | ComboBox | `ComboBoxState::new(cx)` |
| `ListboxState` | Listbox | `ListboxState::new(cx)` |
| `GridViewState` | GridView | `GridViewState::new(cx)` |
| `MenuState` | Menu | `MenuState::new(cx)` |
| `DropdownMenuState` | DropdownMenu | `DropdownMenuState::new(cx)` |
| `ModalState` | Modal | `ModalState::new(cx)` |
| `PopoverState` | Popover | `PopoverState::new(cx)` |
| `TooltipState` | Tooltip | `TooltipState::new(cx)` |
| `PipsPagerState` | PipsPager | `PipsPagerState::new(cx)` |

Value-object props (no entity) cover the rest: `FormProps`, `TreeProps`,
`TableProps`, `VirtualListProps`, `SplitButtonProps`, `OverlayProps`.

## Choosing a component

| Task | Use | Page |
| --- | --- | --- |
| Trigger an action | `button`, `icon_button`, `split_button` | [Actions](Components-Actions) |
| Show a label or heading | `label`, `text`, `heading` | [Text](Components-Text) |
| Collect text | `text_input`, `text_area`, `search_input` | [Inputs](Components-Inputs) |
| Pick one of N | `select`, `combo_box`, `radio_group` | [Selection](Components-Selection) |
| Show rows | `list_item`, `table`, `tree` | [Lists](Components-Lists) |
| Show many rows | `virtual_list`, `uniform_virtual_list` | [Lists](Components-Lists) |
| Ask for confirmation | `modal` | [Overlays](Components-Overlays) |
| Show a menu | `dropdown_menu`, `menu` | [Menus](Components-Menus) |
| Report progress | `progress`, `skeleton` | [Feedback](Components-Feedback) |
| Report an outcome | `NotificationCenter` | [Feedback](Components-Feedback) |
| Arrange a page | `column`, `row`, `center`, `stack` | [Layout](Components-Layout) |

## Inventory

### Layout — [Components-Layout](Components-Layout)

`column`, `row`, `center`, `stack`, `wrap`, `expanded`, `spacer`, `divider`,
`panel`, `card`.

Layout primitives have **no renderer**: they build gpui elements directly from
theme spacing tokens.

### Text and display — [Components-Text](Components-Text)

| Factory | Renders | Renderer slot |
| --- | --- | --- |
| `label(id, text, cx)` | Inline text | `Label` |
| `text(id, text, cx)` | Body text | `Text` |
| `heading(id, level, text, cx)` | Section heading | `Heading` |
| `icon(id, source, cx)` | Bundled or custom SVG | `Icon` |
| `image(id, source, cx)` | Image | `Image` |
| `avatar(id, cx)` | Avatar with optional status | `Avatar` |
| `badge(id, text, cx)` | Status pill | `Badge` |
| `tag(id, label, cx)` | Removable chip | `Tag` |
| `keybinding_display(id, keys, cx)` | Key chord | `KeybindingDisplay` |
| `shortcut_hint(id, label, keys, cx)` | Chord plus description | `ShortcutHint` |

### Actions — [Components-Actions](Components-Actions)

| Factory | Renderer slot |
| --- | --- |
| `button(id, cx)` | `Button` |
| `icon_button(id, cx)` | `IconButton` |
| `toggle_button(id, cx)` | `ToggleButton` |
| `button_group(id, cx)` | `ButtonGroup` |
| `split_button(id, primary, cx)` | `SplitButton` |
| `focus_ring(id, &handle, cx)` | `FocusRing` |

### Inputs — [Components-Inputs](Components-Inputs)

| Factory | Renderer slot |
| --- | --- |
| `text_input(id)` | `TextInput` |
| `password_input(id)` | `PasswordInput` |
| `number_input(id)` | `NumberInput` |
| `search_input(id)` | `SearchInput` |
| `file_path_input(id)` | `FilePathInput` |
| `text_area(id)` | `TextArea` |
| `keybinding_input(id)` | `KeybindingInput` |
| `switch(id, cx)` | `Switch` |
| `checkbox(id, cx)` | `Checkbox` |
| `radio(id, cx)` | `Radio` |
| `radio_group(id, cx)` | `RadioGroup` |
| `slider(id, cx)` | `Slider` |
| `form(id, cx)` | `Form` |
| `form_field(id, name, cx)` | `FormField` |

The text entries take only an id because their state is minted by the window via
`use_keyed_state`, keyed by that id. That is why dynamic ids matter: changing the
id gives you a fresh input.

### Selection — [Components-Selection](Components-Selection)

`select(id, state)`, `combo_box(id, state)`, `listbox(id, state)`,
`grid_view(id, state)` — each takes an `Entity<XxxState>`.

### Menus — [Components-Menus](Components-Menus)

`menu(id, state)`, `dropdown_menu(id, state)`, plus the `DropdownMenuItem` model
(`Item`, `Separator`, `Group`).

### Lists and data — [Components-Lists](Components-Lists)

| Factory | Renderer slot |
| --- | --- |
| `list_item(id, title, cx)` | `ListItem` |
| `table(id, cx)` | `Table` |
| `tree(id, cx)` | `Tree` |
| `tree_item(id, node_id, label, cx)` | `TreeItem` |
| `virtual_list(id, &controller, cx)` | `VirtualList` |
| `uniform_virtual_list(id, count, &controller, cx)` | `UniformVirtualList` |
| `scroll_view(id, &controller, cx)` | `ScrollView` |
| `disclosure(id, title, cx)` | `Disclosure` |
| `pips_pager(id, state)` | `PipsPager` |

Controllers: `VirtualListController`, `UniformVirtualListController`,
`ScrollViewController`.

### Overlays — [Components-Overlays](Components-Overlays)

`modal(id, state)`, `popover(id, state)`, `tooltip(id, text, state)`,
`overlay(id, cx)`.

Overlays belong in `deferred(...)`: `.priority(1)` for popovers, `.priority(2)`
for modals, `.priority(3)` for notification hosts.

### Feedback — [Components-Feedback](Components-Feedback)

`progress(id, cx)`, `skeleton(id, cx)`, `empty_state(id, cx)`, plus
`NotificationCenter` (a global queue; the toast host is yours to draw).

## What is not a component

Four things live in the same crate but are not factories:

| Module | What it is |
| --- | --- |
| `theme` | The JSON palette and `ActiveTheme` |
| `renderer` | Traits, markers, `RendererRegistry` |
| `i18n` / `rtl` | Catalogs, `cx.t`, direction helpers |
| `a11y` | Focus traps, click-outside, scroll lock, focus cycling |

## Related

- [Development model](Development-Model) — the contract every component follows
- [Architecture](Architecture) — where components sit in the four layers
- [Theming](Theming) — the keys that decide how they look
- [Demos](Demos) — every component in a running app
