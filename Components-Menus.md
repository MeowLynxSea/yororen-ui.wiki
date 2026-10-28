# Menus

Menus present **commands**, not values. Use them for actions that are secondary to the main surface: overflow menus, context menus, and split-button flyouts. For choosing one value from a set, use a [selection component](Components-Selection).

```rust
use gpui::IntoElement;
use yororen_ui::headless::dropdown_menu::{
    DropdownItem, DropdownMenuGroup, DropdownMenuItem, DropdownMenuState, dropdown_menu,
};
use yororen_ui::headless::menu::{MenuState, menu};
```

## The item model

`Menu` and `DropdownMenu` share `DropdownItem`:

```rust
let items = vec![
    DropdownItem::Item(
        DropdownMenuItem::new("new", "New file")
            .icon("file")
            .shortcut(vec!["Ctrl".into(), "N".into()]),
    ),
    DropdownItem::Item(
        DropdownMenuItem::new("open", "Open…")
            .icon("folder")
            .shortcut(vec!["Ctrl".into(), "O".into()]),
    ),
    DropdownItem::Separator,
    DropdownItem::Group(DropdownMenuGroup {
        label: "Recent".into(),
        items: vec![
            DropdownMenuItem::new("recent-1", "main.rs"),
            DropdownMenuItem::new("recent-2", "lib.rs"),
        ],
    }),
    DropdownItem::Item(
        DropdownMenuItem::new("delete", "Delete").disabled(true),
    ),
];
```

| Type | Purpose |
| --- | --- |
| `DropdownMenuItem::new(id, label)` | A command. `id` is passed to `on_select` |
| `.icon(name)` | Leading built-in icon |
| `.shortcut(vec!["Ctrl", "S"])` | Keycap hints on the right |
| `.disabled(true)` | Skip during navigation and ignore clicks |
| `DropdownItem::Separator` | A hairline separator |
| `DropdownItem::Group(DropdownMenuGroup { label, items })` | A labeled section |

`DropdownMenuGroup` is a plain struct with public `label` and `items` fields. There is no builder; construct it directly.

## Menu

`menu` renders an always-visible list of items. It is a building block: put it inside a popover, a panel, or a custom flyout.

```rust
let menu_state = MenuState::new(cx);
menu_state.update(cx, |state, _| {
    state.set_items(items.clone());
    state.set_on_select({
        let entity = cx.entity();
        move |id, _window, cx| {
            entity.update(cx, |view, cx| {
                view.last_command = id.to_string();
                cx.notify();
            });
        }
    });
});

menu("commands", self.menu.clone()).render(cx)
```

| State method | Effect |
| --- | --- |
| `set_items(Vec<DropdownItem>)` | Replace items |
| `set_on_select(f)` | `Fn(SharedString, &mut Window, &mut App)` |
| `highlight_next()` / `highlight_prev()` | Move the highlight |
| `select_highlighted(window, cx)` | Activate the highlighted item |
| `scroll_highlighted_into_view()` | Keep the highlight visible in long menus |

The renderer handles arrow keys, Home/End, Enter, and Escape, and paints separators and groups.

## DropdownMenu

`dropdown_menu` adds a trigger and a flyout around the same item model.

```rust
let overflow = DropdownMenuState::new(cx);
overflow.update(cx, |state, _| {
    state.set_items(items.clone());
    state.set_on_select(move |id, _window, cx| { /* … */ });
    state.set_dismiss_on_outside_click(true);
});

let trigger = button("more", cx)
    .caption("More")
    .on_click({
        let state = self.overflow.clone();
        move |_, _, cx| {
            state.update(cx, |state, _| state.toggle());
        }
    })
    .render(cx);

let content = menu("more-menu", self.overflow.clone()).render(cx);

dropdown_menu("more", self.overflow.clone())
    .trigger(trigger.into_any_element())
    .content(content.into_any_element())
    .render(cx)
```

| State method | Effect |
| --- | --- |
| `set_items(Vec<DropdownItem>)` | Flyout content |
| `open()` / `close()` / `toggle()` | Flyout state |
| `is_open()` / `is_visible()` | Open / animation state |
| `set_dismiss_on_outside_click(bool)` | Close when clicking elsewhere |
| `set_on_select(f)` | `Fn(SharedString, &mut Window, &mut App)` |
| `highlight_next/prev()` | Keyboard highlight |

| Props method | Effect |
| --- | --- |
| `.trigger(AnyElement)` | The element that opens the menu |
| `.content(AnyElement)` | The flyout body (usually a `menu`) |
| `.render(cx)` | Composed trigger + flyout |

The trigger does not open the menu by itself — attach the toggle to your trigger element, as above. This keeps the open state in one place and lets the same trigger also work with keyboard activation.

## Context menu

A context menu is a popover anchored to the row that was right-clicked. Use a `PopoverState` per surface and open it from a secondary-click handler:

```rust
use gpui::{InteractiveElement, MouseButton, ParentElement, StatefulInteractiveElement};
use yororen_ui::headless::label::label;
use yororen_ui::headless::menu::menu;
use yororen_ui::headless::popover::{PopoverState, popover};

let row_popover = PopoverState::new(cx);

let row = div()
    .id("file-row")
    .on_mouse_down(MouseButton::Right, {
        let popover = row_popover.clone();
        move |_, _, cx| {
            popover.update(cx, |state, _| {
                state.open();
            });
        }
    })
    .child(label("file-name", "main.rs", cx).render(cx));

popover("file-menu", row_popover)
    .trigger(row.into_any_element())
    .content(menu("file-menu-items", self.menu.clone()).render(cx).into_any_element())
    .render(cx)
```

The popover is positioned relative to its trigger. If you need the menu at the pointer position rather than the row, position a zero-size trigger at the pointer and open the popover from the same handler.

## Composition: a command bar

```rust
use gpui::{IntoElement, ParentElement};
use yororen_ui::headless::layout::{Spacing, row};

row("command-bar", cx)
    .w_full()
    .gap(Spacing::Sm)
    .child(button("build", cx).caption("Build").render(cx))
    .child(button("run", cx).caption("Run").render(cx))
    .child(
        dropdown_menu("more", self.overflow.clone())
            .trigger(
                button("more-trigger", cx)
                    .caption("More")
                    .on_click({
                        let state = self.overflow.clone();
                        move |_, _, cx| state.update(cx, |state, _| state.toggle())
                    })
                    .render(cx)
                    .into_any_element(),
            )
            .content(menu("more-items", self.overflow.clone()).render(cx).into_any_element())
            .render(cx),
    )
    .render(cx)
```

## See also

- [Selection](Components-Selection) — choosing values rather than commands.
- [Overlays](Components-Overlays) — popovers, modals, and layering.
- [Actions](Components-Actions#splitbutton) — a primary action with a built-in flyout.
