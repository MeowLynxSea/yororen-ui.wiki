# Troubleshooting

Symptoms, causes, and fixes for the problems that show up when wiring Yororen UI
into an application. Most of them are one missing install call.

## First paint panics with a renderer name

```text
thread 'main' panicked at ...: ButtonRenderer registered
```

The component resolved its renderer through the registry and found nothing. The
message is the `expect` text from the component's `render`, so the name tells you
which trait is missing.

**Fix**: install a renderer before opening a window.

```rust
yororen_ui::renderer::install(cx, cx.window_appearance());
```

If you installed a renderer crate but the panic persists, check the install is
reached — a window opened earlier in `main` renders before your install call
runs.

## Panic on `cx.t(...)` or `cx.i18n()`

No `I18n` global is installed. `I18nContext::i18n()` calls `cx.global::<I18n>()`,
which panics when the slot is empty.

**Fix**: install a locale during startup.

```rust
yororen_ui::locale::install_locale(cx, "en");   // or locale_en::install(cx)
```

## The window never appears (macOS)

`cx.open_window(...)` called directly inside `app.run(|cx| ...)` deadlocks or
silently fails because gpui-ce 0.3.0 holds the platform lock inside the native
launch callback.

**Fix**: defer to the foreground task.

```rust
app.run(|cx: &mut App| {
    cx.spawn(async |cx| cx.update(open_window)).detach();
});
```

See [Getting-Started](Getting-Started) for the full sequence.

## The window is transparent or black

gpui does not paint a window background. If your root element has no background,
you see whatever is behind the window.

**Fix**: paint the root with a theme color.

```rust
use yororen_ui::theme::ActiveTheme;

div()
    .size_full()
    .bg(cx.theme().get_color("surface.base").unwrap_or_default())
    .child(/* … */)
```

If the window is black rather than transparent, the root probably has
`.bg(...)` with an unparsed color. `get_color` returns `None` for CSS function
strings like `"rgba(0,0,0,0.2)"`; the `unwrap_or_default()` then yields
transparent. Use `#rrggbbaa`.

## Everything renders but is invisible

Same root cause as above, one level deeper: the theme is installed but the keys
the renderers read are missing.

Checklist:

1. Is a theme installed at all? `Theme::default()` is an empty object.
2. Did you install the WinUI renderers with a default theme? WinUI reads
   `winui.*`, which the default themes do not define.
3. Is the path spelled exactly as the renderer reads it? A typo returns `None`,
   and `unwrap_or_default()` makes the element transparent.

```rust
let theme = cx.theme();
assert!(theme.get_color("surface.base").is_some(), "theme not installed");
assert!(theme.get_color("action.primary.bg").is_some(), "missing action keys");
```

## Typing in an input does nothing

The text-entry keymap is not installed. Inputs share one editing keymap that
must be registered once per process.

**Fix**:

```rust
yororen_ui::headless::text_input::init(cx);
```

It is idempotent (guarded by a gpui global), so calling it in every `main` is
harmless. The `inputs-demo` and `gallery-demo` both call it at boot.

## The UI does not update after a state change

Three common causes:

| Cause | Fix |
| --- | --- |
| State changed, no repaint requested | Call `cx.notify()` on the view entity |
| View observes the wrong entity | Observe the entity that actually changes |
| Component holds its own state | Use the component's state entity (e.g. `SelectState`) |

```rust
// Re-render whenever the aggregate state changes.
cx.observe(&controller.state(), |_, _, cx| cx.notify()).detach();
```

If a value is bound through `@bind`, writing to the bound entity does **not**
repaint the view — the binding updates the entity, not the observer. Observe the
entity if the view displays it.

## Rows share state or the wrong row toggles

Two elements with the same `ElementId` share state. This happens when a `<For>`
body uses a constant id, or when two sibling components both use `"row"`.

**Fix**: derive the id from the row.

```rust
checkbox(("row", ix), cx)          // tuple form
checkbox(format!("row_{ix}"), cx)  // string form
```

In XML: `id={format!("task_{}", i)}`.

## Modals are clipped, or appear behind content

Overlays must paint after normal flow. Wrap them in `deferred` with a priority.

| Priority | Surface |
| --- | --- |
| 1 | Popovers, dropdown panels |
| 2 | Modal scrim and dialog |
| 3 | Notification host |

```rust
.child(deferred(modal.render(cx)).priority(2))
```

A modal placed as a normal child inside a scrolling container will be clipped by
that container.

## Toasts never disappear

`NotificationCenter` refuses to schedule auto-dismiss until it knows which window
to repaint.

**Fix**: call `register_host_window` from the host render.

```rust
// In the host's render, which already has the window.
let center = cx.global::<NotificationCenter>().clone();
center.register_host_window(window.window_handle());
```

If the host calls it but toasts still persist, the notification may be
`.sticky(true)` — sticky notifications are `DismissStrategy::Manual` by design.

## Toasts are hidden behind a modal

The host priority is too low. Give it 3, above the modal scrim at 2:

```rust
.child(deferred(render_toasts(cx)).priority(3))
```

## Switching the theme has no visible effect

Either the theme global or the renderer registry was not updated:

- `theme::install` replaces the palette but leaves renderers alone.
- `install_with` replaces both — that is what a switch should call.
- Nothing repaints unless you call `cx.notify()` afterwards.

If some components update and others do not, the ones that did not are reading
keys your new theme does not define.

## Switching the renderer has no effect

`register_renderer_arc` is last-wins, so calling `install_with` again should
work. If it does not:

1. Confirm the install runs before the frame you expect to change (inside
   `render` is fine; inside a click handler needs a `cx.notify()`).
2. Confirm the crate is actually enabled — `yororen_ui::winui_renderer` only
   exists with `features = ["winui"]`, and the code will not compile without it.

## A custom XML tag renders nothing

Unknown tags are resolved at **runtime**, so a typo compiles and produces an empty
div plus a stderr line:

```text
yororen-ui-xml: unknown xml component tag `StatusPill` at runtime
```

Checklist:

1. Is `register_xml_component!(StatusPill => factory)` present in the crate?
2. Does the factory match `fn(String, &mut gpui::App) -> gpui::AnyElement`?
3. Is the tag name spelled the same in both places (case-sensitive)?
4. Does the crate depend on `yororen-ui-xml` directly? If not, the build fails
   with `cannot find yororen_ui_xml in the crate root`: the generated code
   names `::yororen_ui_xml`, and the facade re-export does not satisfy an
   absolute path. Add the dependency (see [XML § Custom tags](XML#custom-tags)).

## Layout collapses or spacing is ignored

gpui's `flex_col()` sets direction but not `display: flex`. A div with
`.flex_col().gap(8)` and no `.flex()` ignores both.

**Fix**: chain `.flex()` first, or use the `column` / `row` layout primitives,
which do it for you. In XML, `<Div flex_col>` emits `.flex()` automatically.

## RTL locale looks identical to LTR

Padding written with `.pl(...)` / `.pr(...)` is physical and never mirrors.
Use the logical helpers:

```rust
use yororen_ui::rtl;

let mut style = gpui::StyleRefinement::default();
rtl::padding_start(&mut style, direction, gpui::px(8.));
```

Rows also need `.flex_direction(rtl::flex_row(direction))` for direction-sensitive
children. See [Internationalization](Internationalization).

## Compile error: method not found on a props type

Props structs are not divs. They expose their own builder methods and only some
terminals:

```text
error[E0599]: no method named `size_full` found for struct `StackProps`
```

Check the component page for the actual method list, or call `.render(cx)` first
and style the returned element:

```rust
stack("overlay", cx).w_full().h_full().render(cx)
```

## XML attribute rejected at compile time

```text
unknown attribute `gap` on <Button>; containers only accept shorthand style attributes
```

Leaves take component props, containers take style shorthands. A leaf that needs
to fill space must be wrapped:

```xml
<Div flex_1>
    <TextInput id="search" placeholder="Search…" />
</Div>
```

## Where to look next

| Symptom area | Page |
| --- | --- |
| Boot sequence and installs | [Getting-Started](Getting-Started) |
| Which install call does what | [Renderers](Renderers) |
| Missing or wrong colors | [Theming](Theming) |
| Overlay stacking | [Components-Overlays](Components-Overlays) |
| Focus and keyboard | [Accessibility](Accessibility) |
| Macro diagnostics | [XML-Reference](XML-Reference) |
| Older API shapes | [Migration](Migration) |
