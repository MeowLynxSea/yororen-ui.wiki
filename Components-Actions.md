# Actions

Action components trigger work. They share the same variant vocabulary (`Neutral`, `Primary`, `Danger`), the same focus semantics, and the same `on_click` callback shape.

```rust
use yororen_ui::ActionVariantKind;
use yororen_ui::headless::button::button;
use yororen_ui::headless::button_group::button_group;
use yororen_ui::headless::focus_ring::focus_ring;
use yororen_ui::headless::icon_button::icon_button;
use yororen_ui::headless::icon::IconSource;
use yororen_ui::headless::split_button::split_button;
use yororen_ui::headless::toggle_button::toggle_button;
```

## Button

```rust
button("save", cx)
    .caption("Save")
    .variant(ActionVariantKind::Primary)
    .on_click(|_, _, _| { /* … */ })
    .render(cx)
```

| Method | Effect |
| --- | --- |
| `.caption(text)` | Text label |
| `.icon(IconSource)` | Leading icon |
| `.icon_size(px)` | Icon size (default 16 px) |
| `.caption_icon(text, icon)` | Set both at once |
| `.variant(ActionVariantKind)` | `Neutral` (default), `Primary`, `Danger` |
| `.disabled(bool)` | Dim and block interaction |
| `.clickable(bool)` | Keep focus but suppress the click handler |
| `.on_click(f)` | `Fn(&ClickEvent, &mut Window, &mut App)` |

If you do not set a caption, add content yourself on the rendered element:

```rust
use gpui::ParentElement;

button("custom", cx)
    .on_click(|_, _, _| { /* … */ })
    .render(cx)
    .child("Custom content")
```

### Variants

| Variant | Theme slots | Use for |
| --- | --- | --- |
| `Neutral` | `action.neutral.*` | Secondary actions, cancel |
| `Primary` | `action.primary.*` | The single main action on a surface |
| `Danger` | `action.danger.*` | Destructive actions |

Each slot carries `bg`, `hover_bg`, `active_bg`, `fg`, `disabled_bg`, and `disabled_fg`. A custom theme can restyle all three without code changes.

## IconButton

```rust
icon_button("close-panel", cx)
    .icon(IconSource::Builtin("close".into()))
    .icon_size(gpui::px(16.))
    .on_click(|_, _, _| { /* … */ })
    .render(cx)
```

| Method | Effect |
| --- | --- |
| `.icon(IconSource)` | Required icon |
| `.icon_size(px)` | Size |
| `.variant(ActionVariantKind)` | Palette |
| `.disabled(bool)` | Block interaction |
| `.on_click(f)` | Click callback |

Icon-only controls have no visible label, so wrap them in a [Tooltip](Components-Overlays#tooltip) when the meaning is not obvious.

## ToggleButton

A button that stays pressed.

```rust
toggle_button("bold", cx)
    .caption("Bold")
    .selected(self.bold)
    .on_toggle({
        let entity = cx.entity();
        move |selected, _, _, cx| {
            entity.update(cx, |view, cx| {
                view.bold = selected;
                cx.notify();
            });
        }
    })
    .render(cx)
```

| Method | Effect |
| --- | --- |
| `.caption(text)` / `.icon(...)` / `.caption_icon(...)` | Content |
| `.selected(bool)` | Pressed state |
| `.variant(ActionVariantKind)` | Palette |
| `.disabled(bool)` | Block interaction |
| `.on_toggle(f)` | `Fn(bool, Option<&ClickEvent>, &mut Window, &mut App)` |

The component does not flip `selected` itself. You own the boolean and pass it back in.

## ButtonGroup

Groups rendered buttons into a single visual unit.

```rust
button_group("zoom", cx)
    .attached(true)
    .child(button("zoom-out", cx).caption("−").render(cx))
    .child(button("zoom-reset", cx).caption("100%").render(cx))
    .child(button("zoom-in", cx).caption("+").render(cx))
    .render(cx)
```

| Method | Effect |
| --- | --- |
| `.child(Stateful<Div>)` | Add an already-rendered button |
| `.vertical()` | Stack vertically |
| `.attached(bool)` | Remove the gaps and merge borders |

`.child` accepts the `Stateful<Div>` returned by `button(...).render(cx)`, not arbitrary elements.

## SplitButton

A primary action plus a chevron that opens a menu.

```rust
use yororen_ui::headless::dropdown_menu::{DropdownItem, DropdownMenuItem};

split_button(
    "run",
    move |_, _, _| { /* primary action */ },
    cx,
)
    .caption("Run")
    .state(self.run_menu.clone())
    .items(vec![
        DropdownItem::Item(DropdownMenuItem::new("run-release", "Run (release)")),
        DropdownItem::Item(DropdownMenuItem::new("run-debug", "Run (debug)")),
    ])
    .on_select({
        let entity = cx.entity();
        move |id, _, cx| {
            entity.update(cx, |view, cx| {
                view.last_action = id.to_string();
                cx.notify();
            });
        }
    })
    .render(cx)
```

| Method | Effect |
| --- | --- |
| `.caption(text)` | Primary label |
| `.items(Vec<DropdownItem>)` | Flyout content |
| `.state(Entity<DropdownMenuState>)` | Open/highlight state |
| `.on_select(f)` | Item chosen |
| `.disabled(bool)` | Disable both halves |
| `.toggled(bool)` | Render as a toggle split button (accent checked look) |
| `.selected_item(Option<SharedString>)` | Replace the primary caption with the chosen item's label |

The primary callback is the second factory argument. The factory also mints two focus handles, so the primary half and the chevron are independently keyboard reachable.

## FocusRing

`focus_ring` draws the theme's focus ring around an arbitrary element. It takes an existing `FocusHandle`:

```rust
use yororen_ui::headless::focus_ring::focus_ring;

let handle = cx.focus_handle();

div()
    .track_focus(&handle)
    .child(focus_ring("custom-focus", &handle, cx).render(cx))
    .child("Custom control")
```

| Method | Effect |
| --- | --- |
| `.has_custom_color(bool)` | Tell the renderer you are overriding the ring color |

Most built-in components already draw their own focus ring. Reach for `focus_ring` when you build a custom interactive element.

## Shortcut affordances

`shortcut_hint` and `keybinding_display` render keycaps next to or below a label. See [Text and display](Components-Text#keybindingdisplay-and-shortcuthint).

## Composition: a dialog footer

```rust
use gpui::ParentElement;
use yororen_ui::headless::layout::{Spacing, row};

row("dialog-actions", cx)
    .w_full()
    .justify_end()
    .gap(Spacing::Sm)
    .child(
        button("cancel", cx)
            .caption("Cancel")
            .on_click(|_, _, _| { /* close */ })
            .render(cx),
    )
    .child(
        button("delete", cx)
            .caption("Delete")
            .variant(ActionVariantKind::Danger)
            .on_click(|_, _, _| { /* confirm */ })
            .render(cx),
    )
    .render(cx)
```

Place the primary action last and the destructive action visually distinct. For dialogs, see [Overlays](Components-Overlays#modal).

## See also

- [Theming](Theming) — `action.*` slots and variant composition.
- [Inputs and forms](Components-Inputs) — form submit buttons.
- [Menus](Components-Menus) — flyout item models.
