# Layout and containers

Layout primitives turn gpui's builder API into a small, theme-aware vocabulary. They do not have renderer traits — a column is always a flex column — but their spacing values are read from the active theme, so a compact theme and a roomy theme can share the same layout code.

```rust
use yororen_ui::headless::layout::{
    AlignItems, Inset, JustifyContent, Length, Spacing, center, column, expanded, row, spacer, stack, wrap,
};
```

## When to use layout primitives

| Use a layout primitive when… | Use a raw `div()` when… |
| --- | --- |
| You want spacing from theme tokens | You need a one-off style |
| You want the same layout to work across themes | You are inside a custom renderer |
| You are building a page skeleton | You need low-level control over every property |

The primitives are thin wrappers. `column("id", cx).render(cx)` is a `div()` with `display: flex`, `flex-direction: column`, an id, and the accumulated styles.

## Spacing vocabulary

`Spacing` and `Inset` resolve to theme paths at render time:

| Enum | Variant | Theme path | Fallback |
| --- | --- | --- | --- |
| `Spacing` | `Xs` | `tokens.spacing.gap_1` | 4 px |
| `Spacing` | `Sm` | `tokens.spacing.gap_2` | 8 px |
| `Spacing` | `Md` | `tokens.spacing.gap_3` | 12 px |
| `Spacing` | `Lg` | `tokens.spacing.gap_4` | 16 px |
| `Spacing` | `Xl` | `tokens.spacing.gap_5` | 20 px |
| `Spacing` | `Xxl` | `tokens.spacing.gap_6` | 24 px |
| `Inset` | `Xs` | `tokens.spacing.inset_xs` | 4 px |
| `Inset` | `Sm` | `tokens.spacing.inset_sm` | 8 px |
| `Inset` | `Md` | `tokens.spacing.inset_md` | 12 px |
| `Inset` | `Lg` | `tokens.spacing.inset_lg` | 16 px |
| `Inset` | `Xl` | `tokens.spacing.inset_xl` | 24 px |

Both accept raw values: `Spacing::Px(10.0)`, `Spacing::Rem(1.5)` (×16 px), `Inset::Px(6.0)`. Because `impl Into<Spacing>` and `impl Into<Inset>` are implemented for `f32`, `f64`, and `Pixels`, you can also pass numbers directly:

```rust
column("page", cx).gap(12.0).p(16.0)
```

`Length` handles width and height:

| Variant | Result |
| --- | --- |
| `Full` | `w_full()` / `h_full()` |
| `Px(v)` | `w(px(v))` |
| `Rem(v)` | `w(px(v * 16.0))` |
| `Pct(v)` | `w(relative(v / 100.0))` |
| `Fit`, `Auto` | no-op (content-sized) |

## Column and Row

`column(id, cx)` and `row(id, cx)` expose the same builder:

| Method | Effect |
| --- | --- |
| `.gap(Spacing)` | Main-axis gap |
| `.p(Inset)` | Padding on all sides |
| `.px(Spacing)` / `.py(Spacing)` | Horizontal / vertical padding |
| `.m(Inset)` | Margin |
| `.items(AlignItems)` | Cross-axis alignment |
| `.items_center()` | Shorthand for `AlignItems::Center` |
| `.justify(JustifyContent)` | Main-axis distribution |
| `.justify_center()` / `.justify_between()` | Shorthands |
| `.w(Length)` / `.w_full()` | Width |
| `.h(Length)` / `.h_full()` | Height |
| `.scrollable()` | `overflow_y_scroll` |
| `.child(el)` / `.children(iter)` | Content |
| `.render(cx)` | `Stateful<Div>` |

```rust
use yororen_ui::headless::layout::{Inset, Spacing, column, row};
use yororen_ui::headless::label::label;

let header = row("header", cx)
    .w_full()
    .justify_between()
    .items_center()
    .p(Inset::Md)
    .child(label("title", "Inbox", cx).strong(true).render(cx))
    .child(label("count", "12 unread", cx).muted(true).render(cx))
    .render(cx);
```

## Center

`center(id, cx)` is a flex container that centers both axes. It accepts `.w`, `.w_full`, `.h`, `.h_full`, `.child`, `.children`, and `.render`.

```rust
center("empty", cx)
    .w_full()
    .h_full()
    .child(label("message", "Nothing here yet", cx).muted(true).render(cx))
    .render(cx)
```

## Stack

`stack(id, cx)` establishes a `relative` containing block for children that position themselves absolutely. It does not position children for you.

```rust
use gpui::{ParentElement, Styled, div};

stack("badge-host", cx)
    .w_full()
    .h_full()
    .child(inbox)
    .child(
        div()
            .absolute()
            .top_2()
            .right_2()
            .child(badge("unread", "3", cx).render(cx)),
    )
    .render(cx)
```

## Wrap

`wrap(id, cx)` lays children out in rows and wraps to the next line. Methods: `.gap`, `.row_gap`, `.col_gap`, `.p`, `.items`, `.justify`, `.w`/`.w_full`, `.h`/`.h_full`, `.child`, `.children`.

```rust
wrap("tags", cx)
    .gap(Spacing::Sm)
    .items(AlignItems::Center)
    .children(tags.iter().map(|tag| {
        yororen_ui::headless::tag::tag(("tag", tag.id), tag.label.as_str(), cx).render(cx)
    }))
    .render(cx)
```

## Expanded and Spacer

- `expanded(id, cx)` is `div().flex_1()` with optional children. Use it inside a column or row to fill the remaining space.
- `layout::spacer(id, cx)` is an empty `flex_1()` element. It is the layout-module spacer; the renderer-backed `headless::spacer` also exists and is used by XML, but `layout::spacer` is the lighter choice in Rust.

```rust
row("toolbar", cx)
    .w_full()
    .items_center()
    .child(label("title", "Editor", cx).strong(true).render(cx))
    .child(spacer("gap", cx).render(cx))
    .child(button("save", cx).caption("Save").render(cx))
    .render(cx)
```

## Divider

`divider(id, cx)` renders a hairline separator.

```rust
use yororen_ui::headless::divider::divider;

divider("sep", cx).render(cx)              // horizontal
divider("sep-v", cx).vertical().render(cx) // vertical
```

It reads `border.divider` and `tokens.control.divider.*` from the theme.

## Panel

`panel(id, cx)` is a bordered, optionally titled surface. Children are added after `.render(cx)`.

| Method | Effect |
| --- | --- |
| `.title(text)` | Optional heading row |
| `.padded(true)` | Apply the theme's panel padding |
| `.has_custom_bg` / `.has_custom_border` / `.has_custom_padding` | Tell the renderer to skip its defaults when you style the returned element |
| `.render(cx)` | `Stateful<Div>` |

```rust
panel("details", cx)
    .title("Details")
    .padded(true)
    .render(cx)
    .child(label("body", "Panel content", cx).render(cx))
```

## Card

`card(id, cx)` is a rounded surface for grouped content. `.interactive(true)` adds hover affordance. Children are added after render.

```rust
card("summary", cx)
    .interactive(true)
    .render(cx)
    .p_4()
    .child(column("summary-body", cx).gap(Spacing::Sm).child(title).child(body).render(cx))
```

Cards and panels read `surface.raised`, `surface.base`, `border.default`, `tokens.radii.*`, and `shadow.elevation_*`.

## A full page skeleton

```rust
use gpui::{ParentElement, Styled};
use yororen_ui::ActiveTheme;
use yororen_ui::headless::layout::{Inset, Spacing, column, expanded, row};

let surface = cx
    .theme()
    .get_color("surface.base")
    .unwrap_or_else(|| gpui::hsla(0.0, 0.0, 0.98, 1.0));

column("page", cx)
    .w_full()
    .h_full()
    .child(
        row("toolbar", cx)
            .w_full()
            .p(Inset::Md)
            .justify_between()
            .items_center()
            .child(label("title", "Projects", cx).strong(true).render(cx))
            .child(button("new", cx).caption("New").render(cx))
            .render(cx),
    )
    .child(divider("toolbar-sep", cx).render(cx))
    .child(
        expanded("content", cx)
            .child(
                row("split", cx)
                    .w_full()
                    .h_full()
                    .gap(Spacing::Lg)
                    .child(sidebar)
                    .child(expanded("main", cx).child(main_content).render(cx))
                    .render(cx),
            )
            .render(cx),
    )
    .render(cx)
    .bg(surface)
```

## See also

- [Text and display](Components-Text) — content for these containers.
- [Lists and data](Components-Lists) — scroll views and virtualized content.
- [Theming](Theming) — the token paths referenced above.
