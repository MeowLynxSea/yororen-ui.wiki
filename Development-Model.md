# Development model

This page is the day-to-day mental model: how a component is created, how it gets on screen, how it holds state, and how events flow back into your application.

## Anatomy of a component call

Every headless factory follows the same shape:

```rust
use yororen_ui::headless::button::button;

let element = button("save", cx)     // required: stable id + app context
    .caption("Save")                 // optional: props
    .variant(ActionVariantKind::Primary)
    .on_click(|_, _, _| { /* event */ })
    .render(cx);                     // produce a gpui element
```

| Part | Meaning |
| --- | --- |
| First argument | `impl Into<ElementId>`. Identifies the element and keys any internal state. |
| `cx` | `&mut App`. Factories mint focus handles and read globals through it. |
| Builder methods | Plain data setters on a props struct. No side effects. |
| `.render(cx)` | Looks up the registered renderer and builds the visual element. |

Some factories take extra positional arguments because the text is part of the component's identity:

```rust
label("title", "Account", cx)
heading("title", HeadingLevel::H2, "Account", cx)
badge("status", "Active", cx)
list_item("row-1", "Ada Lovelace", cx)
```

Text-entry components take only the id and need a window at render time:

```rust
text_input("email").render(cx, window)
```

## Three ways to consume props

Every component supports the same three escape hatches:

| Call | Returns | What you get |
| --- | --- | --- |
| `.render(cx)` | Styled gpui element | The installed renderer's full visual, plus focus and events |
| `.apply(div)` | `Stateful<Div>` | Id, focus tracking, click handler — **no visual** |
| Custom element | Anything | You paint; call `.apply(...)` internally to keep the semantics |

```rust
// 1. Stock look.
button("save", cx).caption("Save").render(cx)

// 2. Your look, framework behavior.
button("save", cx)
    .on_click(|_, _, _| { /* … */ })
    .apply(div().bg(gpui::rgb(0x2f63ff)).rounded(gpui::px(6.)).p_2())
    .child("Save")

// 3. Entirely custom element.
MyRippleButton::new("save", cx)
```

Use `.render` unless you have a reason not to. It is the path that picks up the active theme and renderer, and the path the component documentation assumes.

## Applying a theme to the root

The window background is not painted automatically. Paint it once at the root:

```rust
use yororen_ui::ActiveTheme;

let surface = cx
    .theme()
    .get_color("surface.base")
    .unwrap_or_else(|| gpui::hsla(0.0, 0.0, 0.98, 1.0));

center("root", cx)
    .w_full()
    .h_full()
    .child(/* … */)
    .render(cx)
    .bg(surface)
```

Without this, platforms that do not composite an opaque window (notably Windows) can show a transparent or black background behind your UI.

## State: three owners

### 1. Application state in your view entity

```rust
struct SettingsView {
    display_name: String,
    notifications: bool,
}

impl Render for SettingsView {
    fn render(&mut self, window: &mut Window, cx: &mut Context<Self>) -> impl IntoElement {
        let entity = cx.entity();
        let name_entity = entity.clone();

        column("settings", cx)
            .child(
                text_input("display-name")
                    .value(self.display_name.clone())
                    .placeholder("Your name")
                    .on_change(move |value, _, cx| {
                        name_entity.update(cx, |state, cx| {
                            state.display_name = value.to_string();
                            cx.notify();
                        });
                    })
                    .render(cx, window),
            )
            .render(cx)
    }
}
```

`cx.entity()` returns a cheap handle to the current view. Clone it once per `move` closure — the first closure moves the handle, so sharing one clone across several closures does not compile.

### 2. Component state in an entity you create once

Composite components need memory across frames: is the modal open, which option is highlighted, where is the caret. That state lives in `Entity<XxxState>`, created once and passed into the factory each frame.

```rust
use yororen_ui::headless::select::SelectState;

struct MyView {
    role: gpui::Entity<SelectState>,
}

impl MyView {
    fn new(cx: &mut gpui::Context<Self>) -> Self {
        let role = SelectState::new(cx);
        role.update(cx, |state, _cx| {
            state.set_options(vec![
                yororen_ui::headless::select::SelectOption::new("admin", "Administrator"),
                yororen_ui::headless::select::SelectOption::new("editor", "Editor"),
            ]);
            state.set_value("editor");
        });
        Self { role }
    }
}

// In render:
yororen_ui::headless::select::select("role", self.role.clone()).render(cx)
```

Never create the entity inside `render` — that would reset the component every frame. Create it in the view constructor, or in `window.use_keyed_state` when the state belongs to a keyed subtree.

### 3. Framework globals

Installed once, read anywhere:

| Global | Read with | Installed by |
| --- | --- | --- |
| Theme | `cx.theme()` | `renderer::install` / `theme::install` |
| Renderers | `cx.renderer_arc::<Marker, dyn Trait>()` | `renderer::install` |
| I18n | `cx.i18n()`, `cx.t(...)` | `locale_en::install` and friends |
| Notifications | `cx.global::<NotificationCenter>()` | `cx.set_global(NotificationCenter::new())` |

## Events

Callbacks are stored in props and fired by the renderer. The headless layer guarantees that disabled components do not fire them.

```rust
let entity = cx.entity();

button("delete", cx)
    .caption("Delete")
    .variant(ActionVariantKind::Danger)
    .on_click(move |_event, _window, cx| {
        entity.update(cx, |state, cx| {
            state.delete_selected();
            cx.notify();          // schedule the next frame
        });
    })
    .render(cx);
```

The two rules that matter:

1. **Capture a handle, not `cx`.** The closure is `'static`.
2. **Call `cx.notify()` when other UI depends on the change.** A text input repaints itself, but a label elsewhere in the tree will not update until the view entity notifies.

### Callback signatures

| Hook | Signature |
| --- | --- |
| `on_click` | `Fn(&ClickEvent, &mut Window, &mut App)` |
| `on_toggle` | `Fn(bool, Option<&ClickEvent>, &mut Window, &mut App)` |
| `on_change` (text) | `Fn(&str, &mut Window, &mut App)` |
| `on_change` (number) | `Fn(f64, &mut Window, &mut App)` |
| `on_change` (slider) | `Fn(f32, &mut Window, &mut App)` |
| `on_submit` (text) | `Fn(&str, &mut Window, &mut App)` |
| `on_select` (menu, dropdown, table) | `Fn(SharedString, …)` or `Fn(usize, …)` depending on the component |
| `on_close` (modal, popover) | Carries a close reason where the component defines one |

The exact signature is listed on each component page and in the rustdoc for the props type.

## Keyed state and ids

gpui keys element state by `ElementId`. A stable id preserves caret position, selection, scroll offset, and open/closed state across frames.

```rust
text_input("email")               // stable: state survives re-renders
text_input(("email", ix))          // string + usize, for indexed rows
text_input(format!("row-{ix}-email")) // per-row id
```

Rules:

- **Derive ids from data, not position**, when rows can be inserted, removed, or reordered. Use a primary key, UUID, or path.
- gpui supports string ids, integer ids, and `(&'static str, usize)` pairs. For logical namespaces, build a string with `format!`.
- **Index-based ids are fine for append-only lists** that never reorder.
- **Inside a virtual list row closure**, child ids are namespaced by the row automatically; derive them from the item anyway so state follows the item.
- **To reset a stateful component**, change its id. A new id mints a new state — this is the supported way to clear an input whose value is owned internally.

For example, this clears a search box by bumping a counter:

```rust
let input_id = format!("search-{}", self.reset_generation);

text_input(input_id)
    .value(self.query.clone())
    .render(cx, window)
```

## Composition patterns

### Toolbar + content

```rust
column("page", cx)
    .w_full()
    .h_full()
    .child(
        row("toolbar", cx)
            .w_full()
            .justify_between()
            .child(label("title", "Projects", cx).strong(true).render(cx))
            .child(button("new", cx).caption("New project").render(cx))
            .render(cx),
    )
    .child(
        yororen_ui::headless::layout::expanded("body", cx)
            .child(content)
            .render(cx),
    )
    .render(cx)
```

### List rows

```rust
column("rows", cx)
    .gap(Spacing::Xs)
    .children(items.iter().map(|item| {
        list_item(("project", item.id), item.name.clone(), cx)
            .description(item.path.clone())
            .selected(self.selected == Some(item.id))
            .on_click({
                let entity = cx.entity();
                let id = item.id;
                move |_, _, cx| {
                    entity.update(cx, |state, cx| {
                        state.selected = Some(id);
                        cx.notify();
                    });
                }
            })
            .render(cx)
    }))
    .render(cx)
```

### Modal form

```rust
let modal_state = self.modal.clone();

gpui::deferred(
    gpui::div()
        .absolute()
        .inset_0()
        .child(modal("edit", modal_state).render(cx)),
)
.priority(2)
```

Overlays are rendered at the root, as siblings of the scroll container, so they are not clipped. See [Overlays](Components-Overlays).

## Keep render pure

`Render::render` should read state and build elements. Put these in event handlers instead:

- Spawning tasks
- File or network I/O
- Mutating globals that other views read
- Creating component state entities

The exception is renderer/theme installation: `install` is idempotent and cheap, and calling it per frame is the supported way to hot-swap looks (the gallery demo does exactly this).

## A complete view, end to end

```rust
use gpui::{AppContext, Context, Entity, IntoElement, ParentElement, Render, Styled, Window};
use yororen_ui::ActiveTheme;
use yororen_ui::headless::button::button;
use yororen_ui::headless::label::label;
use yororen_ui::headless::layout::{Inset, Spacing, column, row};
use yororen_ui::headless::select::{SelectOption, SelectState, select};
use yororen_ui::headless::switch::switch;
use yororen_ui::headless::text_input::text_input;

pub struct SettingsView {
    name: String,
    notifications: bool,
    role: Entity<SelectState>,
    role_value: String,
    saved: bool,
}

impl SettingsView {
    pub fn new(cx: &mut Context<Self>) -> Self {
        let role = SelectState::new(cx);
        role.update(cx, |state, _| {
            state.set_options(vec![
                SelectOption::new("admin", "Administrator"),
                SelectOption::new("editor", "Editor"),
                SelectOption::new("viewer", "Viewer"),
            ]);
            state.set_value("editor");
            state.set_placeholder("Choose a role");
        });

        Self {
            name: String::new(),
            notifications: true,
            role,
            role_value: "editor".into(),
            saved: false,
        }
    }
}

impl Render for SettingsView {
    fn render(&mut self, window: &mut Window, cx: &mut Context<Self>) -> impl IntoElement {
        let entity = cx.entity();

        let name_entity = entity.clone();
        let toggle_entity = entity.clone();
        let role_state = self.role.clone();
        let role_entity = entity.clone();
        let save_entity = entity.clone();

        role_state.update(cx, |state, _| {
            state.set_on_change(move |value, _window, cx| {
                role_entity.update(cx, |view, cx| {
                    view.role_value = value.to_string();
                    cx.notify();
                });
            });
        });

        let can_save = !self.name.trim().is_empty();

        let surface = cx
            .theme()
            .get_color("surface.base")
            .unwrap_or_else(|| gpui::hsla(0.0, 0.0, 0.98, 1.0));

        column("settings", cx)
            .w_full()
            .p(Inset::Xl)
            .gap(Spacing::Lg)
            .child(label("title", "Settings", cx).strong(true).render(cx))
            .child(
                row("name-row", cx)
                    .gap(Spacing::Md)
                    .items_center()
                    .child(label("name-label", "Display name", cx).render(cx))
                    .child(
                        text_input("display-name")
                            .value(self.name.clone())
                            .placeholder("Your name")
                            .on_change(move |value, _, cx| {
                                name_entity.update(cx, |view, cx| {
                                    view.name = value.to_string();
                                    cx.notify();
                                });
                            })
                            .render(cx, window),
                    )
                    .render(cx),
            )
            .child(
                row("notify-row", cx)
                    .gap(Spacing::Md)
                    .items_center()
                    .child(label("notify-label", "Email notifications", cx).render(cx))
                    .child(
                        switch("notifications", cx)
                            .checked(self.notifications)
                            .on_toggle(move |checked, _, _, cx| {
                                toggle_entity.update(cx, |view, cx| {
                                    view.notifications = checked;
                                    cx.notify();
                                });
                            })
                            .render(cx),
                    )
                    .render(cx),
            )
            .child(
                row("role-row", cx)
                    .gap(Spacing::Md)
                    .items_center()
                    .child(label("role-label", "Role", cx).render(cx))
                    .child(select("role", self.role.clone()).render(cx))
                    .render(cx),
            )
            .child(
                button("save", cx)
                    .caption("Save")
                    .variant(yororen_ui::ActionVariantKind::Primary)
                    .disabled(!can_save)
                    .on_click(move |_, _, cx| {
                        save_entity.update(cx, |view, cx| {
                            view.saved = true;
                            cx.notify();
                        });
                    })
                    .render(cx),
            )
            .render(cx)
            .bg(surface)
    }
}
```

The point is the shape, not the particular fields: props are rebuilt every frame, entities persist, events mutate entities, and `cx.notify()` schedules the next frame.

## Checklist

- Stable id per component, derived from data.
- One entity clone per `move` closure.
- `cx.notify()` after mutations that other elements depend on.
- Composite state entities created once, never in `render`.
- Overlays at the root, not inside scroll content.
- Root element painted with `surface.base`.

Next: [Components overview](Components).
