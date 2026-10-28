# Feedback and status

Feedback components tell the user what the application is doing when nothing is
clickable yet, or when something has already happened. This page covers the three
loading/status components and the notification system.

| Component | Factory | Renderer slot | Use it for |
| --- | --- | --- | --- |
| Progress bar | `progress(id, cx)` | `ProgressBar` | Determinate work, unknown-duration work |
| Skeleton | `skeleton(id, cx)` | `Skeleton` | Placeholder geometry while content loads |
| Empty state | `empty_state(id, cx)` | `EmptyState` | "There is nothing here yet" |
| Notifications | `NotificationCenter` | none (you build the host) | Transient toasts and sticky alerts |

```rust
use yororen_ui::headless::empty_state::empty_state;
use yororen_ui::headless::progress::progress;
use yororen_ui::headless::skeleton::skeleton;
```

## Progress bar

`ProgressBarProps` carries a value, a maximum, an optional label, and two
independent display switches.

| Prop | Type | Default | Meaning |
| --- | --- | --- | --- |
| `value` | `f32` | `0.0` | Current position, clamped to `[0, max]` when painted |
| `max` | `f32` | `1.0` | Upper bound; `0` or negative disables the fill |
| `label` | `Option<String>` | `None` | Text the renderer may draw next to the bar |
| `indeterminate` | `bool` | `false` | Ignore `value`, animate instead |
| `has_custom_height` | `bool` | `false` | The caller set `.h(...)`, so the theme default is skipped |

Builder methods mirror the fields: `.value(v)`, `.max(m)`, `.label(text)`,
`.indeterminate(bool)`, `.has_custom_height(bool)`.

```rust
use gpui::{Context, IntoElement, ParentElement, Styled};
use yororen_ui::headless::progress::progress;
use yororen_ui::headless::text::text;

pub struct UploadView {
    pub uploaded: f32,
    pub total: f32,
}

impl UploadView {
    fn progress_row(&self, cx: &mut Context<Self>) -> impl IntoElement {
        let percent = if self.total > 0.0 {
            (self.uploaded / self.total * 100.0).round() as i32
        } else {
            0
        };

        gpui::div()
            .flex()
            .flex_col()
            .gap_2()
            .child(
                progress("upload-progress", cx)
                    .value(self.uploaded)
                    .max(self.total)
                    .render(cx),
            )
            .child(text(format!("{percent}% uploaded"), cx))
    }
}
```

The fill is painted by the renderer, not the caller. In the default renderer the
track is `surface.hover` and the fill is `action.primary.bg`, so a theme change
recolors every bar in the app without touching call sites.

### Indeterminate work

When you cannot compute a ratio — a request that has not reported total size, a
retry loop — switch to `indeterminate` and drop `value`:

```rust
progress("sync-progress", cx)
    .indeterminate(true)
    .label("Syncing…")
    .render(cx)
```

`value` stays in the prop bag but the renderer ignores it, so a stale number
cannot flash on screen.

### Making it taller

The theme supplies `tokens.control.progress.bar_default_h`. If you want a
thicker bar, chain a height and tell the props about it:

```rust
progress("upload-progress", cx)
    .value(self.uploaded)
    .max(self.total)
    .has_custom_height(true)
    .render(cx)
    .h(px(12.))
```

`render` returns `Stateful<Div>`, so ordinary style methods still apply after it.
`has_custom_height` exists so a custom renderer knows not to re-apply the theme
height on top of yours.

## Skeleton

`SkeletonProps` is a shape descriptor. It has no state and no callbacks.

| Prop | Type | Default | Meaning |
| --- | --- | --- | --- |
| `block` | `bool` | `false` | `true` → filled rectangle; `false` → single line |
| `block_sharp` | `bool` | `false` | Only for blocks: square corners instead of rounded |
| `w` | `Option<Pixels>` | `None` | Explicit width |
| `h` | `Option<Pixels>` | `None` | Explicit height; replaces the line/block default |

```rust
use yororen_ui::headless::skeleton::skeleton;

// A line of placeholder text.
skeleton("title-skeleton", cx).w(px(180.)).render(cx)

// A thumbnail.
skeleton("thumb-skeleton", cx)
    .block(true)
    .w(px(56.))
    .h(px(56.))
    .render(cx)
```

Line skeletons default to a pill radius and `tokens.control.skeleton.line_h`;
blocks default to `tokens.radii.md` and `tokens.control.skeleton.block_min_h`.
`block_sharp` forces `0` radius for image grids and full-bleed placeholders.

### Skeleton screen for a list

Match the skeleton to the real layout. If each row is a 40px avatar plus two
lines, the placeholder should occupy the same rectangle so nothing jumps when
data arrives.

```rust
use gpui::{Context, IntoElement, Styled, px};
use yororen_ui::headless::skeleton::skeleton;
use yororen_ui::headless::layout::{Spacing, column, row};

fn skeleton_rows(cx: &mut Context<Self>, count: usize) -> impl IntoElement {
    let mut list = column("skeleton-rows", cx).gap(Spacing::Sm);
    for ix in 0..count {
        list = list.child(
            row(("skeleton-row", ix), cx)
                .gap(Spacing::Sm)
                .child(
                    skeleton(("skeleton-avatar", ix), cx)
                        .block(true)
                        .w(px(40.))
                        .h(px(40.))
                        .render(cx),
                )
                .child(
                    column(("skeleton-text", ix), cx)
                        .gap(Spacing::Xs)
                        .flex_1()
                        .child(skeleton(("skeleton-line-a", ix), cx).w(px(200.)).render(cx))
                        .child(skeleton(("skeleton-line-b", ix), cx).w(px(120.)).render(cx)),
                ),
        );
    }
    list
}
```

Every id is suffixed with `ix` so gpui can keep per-row identity; reusing one id
across rows makes the layout reuse the wrong node.

## Empty state

`EmptyStateProps` is icon + title + description, all optional.

| Prop | Type | Default |
| --- | --- | --- |
| `icon` | `Option<IconSource>` | `None` |
| `title` | `Option<String>` | `None` |
| `description` | `Option<String>` | `None` |

`IconSource` is the same enum the `icon` component uses:
`IconSource::Builtin("inbox".into())` resolves an embedded SVG,
`IconSource::Resource("my/empty.svg".into())` goes through your `AssetSource`.

```rust
use gpui::{Context, IntoElement, ParentElement};
use yororen_ui::headless::button::button;
use yororen_ui::headless::empty_state::empty_state;
use yororen_ui::headless::icon::IconSource;

fn empty_inbox(cx: &mut Context<Self>) -> impl IntoElement {
    empty_state("inbox-empty", cx)
        .icon(IconSource::Builtin("inbox".into()))
        .title("No messages")
        .description("Messages you receive will appear here.")
        .render(cx)
        .child(
            button("compose", cx)
                .on_click(|_, _, _| { /* open the compose modal */ })
                .render(cx)
                .child("Compose"),
        )
}
```

`render` returns `Stateful<Div>`, so appending an action button below the
description works by chaining `.child(...)`. Keep the empty-state copy short —
one line of title and one line of description reads better than three.

## Notifications

Notifications are the one feedback surface that is not a component. There is no
factory and no renderer slot; `NotificationCenter` is a headless queue, and you
draw the host yourself. That is deliberate: toast position, stacking direction,
and animation depend on the window chrome, so the library ships the model and
leaves the paint to the application.

### The model

| Type | Role |
| --- | --- |
| `NotificationCenter` | `Global` holding the queue, config, host window, and callbacks |
| `Notification` | One payload: id, title, message, kind, dismiss strategy, payload, sticky |
| `NotificationId` | Opaque monotonically increasing `u64` wrapper |
| `ToastKind` | `Neutral`, `Success`, `Warning`, `Error`, `Info` |
| `DismissStrategy` | `Manual` or `After { duration_ms }` (default 4000 ms) |

```rust
use yororen_ui::notification::center::{DismissStrategy, Notification, ToastKind};

let notification = Notification::new("3 files were synced")
    .title("Sync complete")
    .kind(ToastKind::Success)
    .dismiss(DismissStrategy::After { duration_ms: 2500 });
```

Builders on `Notification`: `.title`, `.kind`, `.dismiss`, `.action_label`,
`.payload(serde_json::Value)`, `.sticky(bool)`.

`.sticky(true)` has a side effect worth knowing: it also rewrites the dismiss
strategy to `Manual`, so a caller cannot accidentally create a sticky
notification that still expires. Sticky notifications are also included in the
persisted snapshot, so they survive a restart.

### Installing the center

Install it during startup, before the first window paints:

```rust
use yororen_ui::notification::center::NotificationCenter;

cx.set_global(NotificationCenter::new());
```

Configuration is a method call on the instance:

```rust
let center = cx.global::<NotificationCenter>().clone();
center.set_max_queue_len(3);
center.set_persistence(false, "yororen_ui:notifications");
```

| Method | Effect |
| --- | --- |
| `set_max_queue_len(usize)` | Cap the queue; oldest entries are dropped. Default `5`, minimum `1` |
| `set_persistence(bool, key)` | Enable/disable snapshot persistence and choose the key |
| `persistence_config()` | Read back `(enabled, key)` |
| `register_host_window(handle)` | Tell the center where to repaint and where auto-dismiss runs |
| `unregister_host_window(handle)` | Detach on window close |

### Pushing and dismissing

| Method | Signature |
| --- | --- |
| `notify` | `(&self, n: Notification, cx: &mut App) -> NotificationId` |
| `notify_with_callbacks` | `(&self, n, on_click, on_dismiss, cx) -> NotificationId` |
| `dismiss` | `(&self, id: NotificationId, cx: &mut App)` |
| `clear` | `(&self, cx: &mut App)` |
| `items` | `(&self) -> Vec<Notification>` |

```rust
use gpui::App;
use yororen_ui::notification::center::{Notification, NotificationCenter, ToastKind};

fn show_toast(cx: &mut App) {
    // Read the global into a local first: notify() takes &mut App
    // while the global reference borrows cx immutably.
    let center = cx.global::<NotificationCenter>().clone();
    center.notify(
        Notification::new("Settings saved")
            .title("Saved")
            .kind(ToastKind::Success),
        cx,
    );
}
```

The clone in that snippet is not optional style — `NotificationCenter` is an
`Arc<Mutex<…>>` handle, so cloning is cheap, and it ends the immutable borrow
before `notify` needs `&mut App`. Calling
`cx.global::<NotificationCenter>().notify(…, cx)` does not compile.

### The host is your responsibility

The center will happily queue notifications with no host; nothing draws them.
Two things must happen for toasts to appear and expire:

1. **A host element** must read `center.items()` and render the cards.
2. **`register_host_window`** must be called, or auto-dismiss is never scheduled.
   The center refuses to start a timer when it does not know which window to
   repaint.

A minimal host, rendered once per frame from the root view:

```rust
use gpui::{Context, IntoElement, ParentElement, Styled, Window, div, px};
use yororen_ui::notification::center::{Notification, NotificationCenter, ToastKind};
use yororen_ui::theme::ActiveTheme;

fn render_toasts(cx: &mut Context<Self>, window: &mut Window) -> impl IntoElement {
    let center = cx.global::<NotificationCenter>().clone();
    center.register_host_window(window.window_handle());

    let mut stack = div()
        .id("app:toast-host")
        .absolute()
        .top_0()
        .right_0()
        .mt(px(16.))
        .mr(px(16.))
        .flex()
        .flex_col()
        .gap(px(8.));

    for n in center.items() {
        let id = n.id;
        let path = match n.kind {
            ToastKind::Success => "status.success",
            ToastKind::Warning => "status.warning",
            ToastKind::Error => "status.error",
            ToastKind::Info => "status.info",
            ToastKind::Neutral => "status.neutral",
        };
        let bg = cx.theme().get_color(&format!("{path}.bg")).unwrap_or_default();
        let fg = cx.theme().get_color(&format!("{path}.fg")).unwrap_or_default();

        let dismiss_center = center.clone();
        stack = stack.child(
            div()
                .id(("app:toast", id.raw()))
                .w(px(320.))
                .p(px(12.))
                .rounded(px(6.))
                .border_1()
                .bg(bg)
                .text_color(fg)
                .flex()
                .justify_between()
                .child(toast_body(n))
                .child(
                    div()
                        .id(("app:toast-close", id.raw()))
                        .cursor_pointer()
                        .on_click(move |_, _, cx| dismiss_center.dismiss(id, cx))
                        .child("×"),
                ),
        );
    }

    stack
}

fn toast_body(n: Notification) -> impl IntoElement {
    let mut body = div().flex().flex_col().gap(px(2.)).flex_1();
    if let Some(title) = n.title.clone() {
        body = body.child(div().text_sm().child(title));
    }
    body.child(div().text_sm().child(n.message.clone()))
}
```

`NotificationId::raw()` returns the underlying `u64`, which is what you feed
into `("app:toast", id.raw())` so each card keeps its own element identity while
the stack reorders.

### Layering the host

Toasts must float above modals and popovers. Wrap the host in `deferred` and
give it the highest priority in the window:

```rust
use gpui::deferred;

// Inside the root render, after page content and overlays:
.child(deferred(render_toasts(cx, window)).priority(3))
```

| Priority | Surface |
| --- | --- |
| 1 | Popovers, dropdown panels |
| 2 | Modal scrim and dialog |
| 3 | Notification host |

`deferred` removes the element from normal layout flow and paints it after its
siblings at the given priority, so a toast is never clipped by a scrolling
container.

### Click and dismiss callbacks

`notify_with_callbacks` attaches per-notification behaviour. The callbacks run
with the notification payload and a window handle, so they can open a modal,
navigate, or retry a failed task:

```rust
use std::sync::Arc;
use gpui::App;

fn notify_with_retry(cx: &mut App) {
    let center = cx.global::<NotificationCenter>().clone();
    center.notify_with_callbacks(
        Notification::new("Upload failed")
            .title("Upload failed")
            .kind(ToastKind::Error)
            .action_label("Retry")
            .sticky(true),
        Some(Arc::new(|n, _ev, _window, cx| {
            let _ = &n.payload;
            let _ = cx; // start the retry here
        })),
        Some(Arc::new(|n, _window, _cx| {
            let _ = n.id;
        })),
        cx,
    );
}
```

Both callback parameters are `Option<_>` wrapping an `Arc<dyn Fn(…, &mut App)>`;
pass `None` for either. `action_label` is a hint for your host — the center does
not draw it, so render it yourself from `n.action_label`.

## Choosing between the three

| Situation | Use |
| --- | --- |
| Work with a known total | Progress bar |
| Work with an unknown total | Indeterminate progress bar |
| First load, layout already known | Skeleton screen |
| Loaded successfully, zero results | Empty state |
| Action finished and the user may not be looking | Notification |
| Action failed and needs acknowledgement | Sticky notification |

Do not stack all three on one screen. A skeleton is replaced by content or an
empty state; a notification reports the outcome of an action the user just took.

## Composition: loading, content, empty

```rust
enum LoadState {
    Loading,
    Ready(Vec<Item>),
    Failed(String),
}

fn body(&self, cx: &mut Context<Self>) -> impl IntoElement {
    match &self.state {
        LoadState::Loading => skeleton_rows(cx, 5).into_any_element(),
        LoadState::Ready(items) if items.is_empty() => empty_inbox(cx).into_any_element(),
        LoadState::Ready(items) => item_list(items, cx).into_any_element(),
        LoadState::Failed(message) => empty_state("load-failed", cx)
            .title("Could not load items")
            .description(message.clone())
            .render(cx)
            .into_any_element(),
    }
}
```

Three states, three surfaces, and every branch returns the same element type via
`into_any_element()`, which keeps the `match` arms unifiable.

## Related

- [Components](Components) — the full inventory and category index
- [Overlays](Components-Overlays) — modal, popover, tooltip, and the priority ladder
- [Theming](Theming) — where `status.*` and `surface.*` keys come from
- [Internationalization](Internationalization) — translating the strings above
