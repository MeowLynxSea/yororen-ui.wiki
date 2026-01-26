# TitleBar

A window title bar widget.

TitleBar is a widget-level element that includes:

- A draggable title bar area (`WindowControlArea::Drag`)
- An internal navigation strip (a simple “tabs” model)
- Platform-specific window controls (for non-macOS platforms)

The navigation selection is stored inside the TitleBar entity, and you read it from your root view
to decide what page to render.

## When to use

- Desktop-style apps where you want a consistent custom title bar
- Apps that want a built-in simple navigation strip

Not a good fit:

- Complex routing requirements (you may want your own widget and state model)

## API

- `titlebar(cx: &mut App) -> Entity<TitleBar>`: construct with default items
- `titlebar_with_items(cx: &mut App, items) -> Entity<TitleBar>`: construct with custom items
- `titlebar_with_config(cx: &mut App, config) -> Entity<TitleBar>`: construct with default items + a configurable title/badge
- `titlebar_with_items_and_config(cx: &mut App, items, config) -> Entity<TitleBar>`: construct with custom items + a configurable title/badge

Advanced building blocks:

- `navigator(cx) -> Navigator` / `navigator_with_items(cx, items) -> Navigator`: the navigation
  strip element used by TitleBar

Reading state:

- `TitleBar::current_page(&self, cx) -> usize`: currently selected index

## Defaults

- Default navigation items: `DEFAULT_NAV_ITEMS`
- Height: `h_10()`

## Example

```rust
use gpui::{App, div};
use yororen_ui::widget::{TitleBar, TitleBarConfig, titlebar_with_items_and_config};

struct Root {
    title_bar: gpui::Entity<TitleBar>,
    pages: Vec<gpui::AnyView>,
}

impl Root {
    fn new(cx: &mut App, pages: Vec<gpui::AnyView>) -> Self {
        Self {
            title_bar: titlebar_with_items_and_config(
                cx,
                ["Home", "Explore", "Settings"],
                TitleBarConfig::new("My App").badge("Beta"),
            ),
            pages,
        }
    }

    fn render(&mut self, _window: &mut gpui::Window, cx: &mut gpui::Context<Self>) -> impl gpui::IntoElement {
        let current = self.title_bar.read(cx).current_page(cx);
        div()
            .flex()
            .flex_col()
            .child(self.title_bar.clone())
            .child(div().flex_1().child(self.pages[current].clone()))
    }
}
```

## Notes

- On macOS, TitleBar reserves space for the traffic lights when the window is not fullscreen.
- Double-clicking the title bar triggers window zoom/maximize.
