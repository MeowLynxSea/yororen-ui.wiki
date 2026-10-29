# Inputs and forms

Input components collect data. Text-entry components share one caret/selection/IME engine in the headless layer, so they behave consistently across renderers.

```rust
use yororen_ui::headless::checkbox::checkbox;
use yororen_ui::headless::file_path_input::file_path_input;
use yororen_ui::headless::form::form;
use yororen_ui::headless::form_field::form_field;
use yororen_ui::headless::keybinding_input::{KeybindingInputMode, keybinding_input};
use yororen_ui::headless::number_input::number_input;
use yororen_ui::headless::password_input::password_input;
use yororen_ui::headless::radio::radio;
use yororen_ui::headless::radio_group::radio_group;
use yororen_ui::headless::search_input::search_input;
use yororen_ui::headless::slider::slider;
use yororen_ui::headless::switch::switch;
use yororen_ui::headless::text_area::text_area;
use yororen_ui::headless::text_input::text_input;
```

## Before you start: the keymap

Text entry needs the shared keymap:

```rust
yororen_ui::headless::text_input::init(cx);
```

Call it once at startup. It binds Backspace, Delete, Enter, Escape, arrows, Shift+selection, select-all, clipboard, Home/End, and the character palette against the `UITextInput` key context. It is idempotent. Without it, typing works through the IME path but editing keys do not.

## Text-entry basics

All seven text components follow the same pattern:

```rust
text_input("email")
    .placeholder("you@example.com")
    .value(self.email.clone())
    .on_change({
        let entity = cx.entity();
        move |value, _window, cx| {
            entity.update(cx, |view, cx| {
                view.email = value.to_string();
                cx.notify();
            });
        }
    })
    .render(cx, window)
```

| Fact | Detail |
| --- | --- |
| Factory | Takes only the id: `text_input("email")` |
| Render | `.render(cx, window)` — two arguments |
| Value | The prop seeds state when the component is first created; the live value lives in the keyed element state |
| Reset | Change the id to mint fresh state |
| Callback | `on_change(&str, &mut Window, &mut App)` |

Because the component owns its editing state, `.value(...)` is not a controlled binding. Write the new value into your application state in `on_change`, and pass it back on the next frame only if you want to re-seed after an id change.

### Shared styling overrides

Every text component exposes the same group:

| Method | Effect |
| --- | --- |
| `.has_custom_bg` / `.custom_bg(color)` | Background override |
| `.has_custom_border` / `.custom_border(color)` | Border override |
| `.has_custom_focus_border` / `.custom_focus_border(color)` | Focus ring override |
| `.custom_text_color(color)` | Text color override |
| `.disabled(bool)` | Block editing and dim |
| `.placeholder(text)` | Placeholder text |

## TextInput

Single-line text with `on_change` and `on_submit`.

```rust
text_input("name")
    .placeholder("Full name")
    .max_length(80)
    .on_change(|_, _, _| { /* … */ })
    .on_submit(|value, _window, _cx| { /* Enter pressed */ })
    .render(cx, window)
```

## PasswordInput

Masks the display while keeping the real value in state.

```rust
password_input("password")
    .placeholder("Enter password")
    .mask_char('•')
    .max_length(128)
    .on_change(|_, _, _| { /* … */ })
    .on_submit(|_, _, _| { /* submit */ })
    .render(cx, window)
```

## NumberInput

A numeric field with optional stepper buttons.

```rust
number_input("quantity")
    .value(self.quantity)
    .min(0.0)
    .max(100.0)
    .step(1.0)
    .on_change({
        let entity = cx.entity();
        move |value, _, cx| {
            entity.update(cx, |view, cx| {
                view.quantity = value;
                cx.notify();
            });
        }
    })
    .on_increment(|_, _, _| { /* stepper + */ })
    .on_decrement(|_, _, _| { /* stepper − */ })
    .render(cx, window)
```

| Method | Effect |
| --- | --- |
| `.value(f64)` | Initial value |
| `.min(f64)` / `.max(f64)` | Clamp range |
| `.step(f64)` | Stepper increment |
| `.disabled(bool)` | Disable the field and both steppers; no value change or callbacks |
| `.on_change(f)` | `Fn(f64, &mut Window, &mut App)` |
| `.on_increment(f)` / `.on_decrement(f)` | Stepper callbacks, `Fn(f64, &mut Window, &mut App)` |

## SearchInput

A text field with a clear affordance.

```rust
search_input("search")
    .placeholder("Search projects")
    .value(self.query.clone())
    .on_change(|value, _, _| { /* filter */ })
    .on_submit(|value, _, _| { /* run search */ })
    .on_clear(|_, _| { /* clear results */ })
    .render(cx, window)
```

`on_clear` has the signature `Fn(&mut Window, &mut App)` — it does not receive the emptied string.

## FilePathInput

A path field with a browse button.

```rust
file_path_input("output-dir")
    .placeholder("/path/to/output")
    .value(self.output_dir.clone())
    .on_change(|value, _, _| { /* track the path */ })
    .on_browse(|current_path, _, _| { /* open a native picker */ })
    .render(cx, window)
```

`on_browse` receives the current path: `Fn(&str, &mut Window, &mut App)`. The framework supplies the button; opening a platform file dialog is your application's job.

## TextArea

Multi-line text. Enter inserts a newline instead of submitting.

```rust
text_area("notes")
    .placeholder("Notes…")
    .max_length(4000)
    .value(self.notes.clone())
    .on_change(|value, _, _| { /* … */ })
    .render(cx, window)
```

Supply an external scroll controller when something outside the text area needs to drive its scroll position:

```rust
use yororen_ui::headless::scroll_view::ScrollViewController;

text_area("notes")
    .scroll(&self.notes_scroll)
    .render(cx, window)
```

## KeybindingInput

Captures a key combination instead of text.

```rust
keybinding_input("shortcut")
    .mode(self.capture_mode)          // Idle | Capturing
    .placeholder("Press a shortcut")
    .on_start_capture(|_, _| { /* show recording UI */ })
    .on_cancel_capture(|_, _| { /* hide recording UI */ })
    .on_change(|value, _, _| { /* store the chord */ })
    .render(cx, window)
```

| Method | Effect |
| --- | --- |
| `.mode(KeybindingInputMode)` | `Idle` or `Capturing` |
| `.on_start_capture` / `.on_cancel_capture` | Capture lifecycle |
| `.on_change(&str, …)` | The captured chord |

## Boolean controls

### Switch

Settings-style on/off.

```rust
switch("notifications", cx)
    .checked(self.notifications)
    .on_toggle({
        let entity = cx.entity();
        move |checked, _, _, cx| {
            entity.update(cx, |view, cx| {
                view.notifications = checked;
                cx.notify();
            });
        }
    })
    .render(cx)
```

### Checkbox

Supports a third, indeterminate state.

```rust
checkbox("select-all", cx)
    .checked(self.all_selected)
    .indeterminate(self.some_selected)
    .on_toggle(|checked, _, _, _| { /* … */ })
    .render(cx)
```

| Method | Effect |
| --- | --- |
| `.checked(bool)` | Checked state |
| `.indeterminate(bool)` | Mixed state (renderer paints a dash) |
| `.custom_tone(color)` | Override the checked fill |
| `.disabled(bool)` | Block toggling |
| `.on_toggle(f)` | `Fn(bool, Option<&ClickEvent>, &mut Window, &mut App)` |

### Radio and RadioGroup

`radio` is a single button. `radio_group` is the shell; add radios as children after render:

```rust
use gpui::ParentElement;

radio_group("plan", cx)
    .name("plan")
    .selected(self.plan_index)
    .on_change({
        let entity = cx.entity();
        move |index, _, cx| {
            entity.update(cx, |view, cx| {
                view.plan_index = index;
                cx.notify();
            });
        }
    })
    .render(cx)
    .child(
        radio("plan-free", cx)
            .checked(self.plan_index == 0)
            .on_toggle(|_, _, _, _| { /* select 0 */ })
            .render(cx),
    )
    .child(
        radio("plan-pro", cx)
            .checked(self.plan_index == 1)
            .on_toggle(|_, _, _, _| { /* select 1 */ })
            .render(cx),
    )
```

The group does not create the radios and does not enforce exclusivity. Render one `radio` per option, derive `checked` from the selected index, and update the index in the callbacks. `.name(...)` is a logical grouping label for the renderer.

### Slider

```rust
slider("volume", cx)
    .range(0.0, 100.0)
    .step(1.0)
    .value(self.volume)
    .on_change({
        let entity = cx.entity();
        move |value, _, cx| {
            entity.update(cx, |view, cx| {
                view.volume = value;
                cx.notify();
            });
        }
    })
    .render(cx)
```

| Method | Effect |
| --- | --- |
| `.value(f32)` | Current value |
| `.range(min, max)` / `.min(v)` / `.max(v)` | Bounds |
| `.step(f32)` | Snap interval |
| `.disabled(bool)` | Block dragging |
| `.on_change(f)` | `Fn(f32, &mut Window, &mut App)` |

Clicking the track jumps the handle; dragging continues outside the track bounds.

## Form and FormField

`FormProps` is a value object that groups field values, validation errors, a submit callback, and an optional submit button. It does not create inputs.

```rust
use gpui::ParentElement;

let form_props = form("profile-form", cx)
    .value("email", self.email.clone())
    .error("email", self.email_error.clone().unwrap_or_default())
    .submit("Save")
    .on_submit({
        let entity = cx.entity();
        move |values, _, cx| {
            entity.update(cx, |view, cx| {
                view.email = values.get("email").cloned().unwrap_or_default();
                cx.notify();
            });
        }
    });

let submit = form_props.submit_button(cx);   // Option<AnyElement>

form_props
    .render(cx)
    .child(
        form_field("email-field", "email", cx)
            .label("Email")
            .required(true)
            .help("We only use this for receipts.")
            .error(self.email_error.clone().unwrap_or_default())
            .input(
                text_input("email")
                    .value(self.email.clone())
                    .on_change(|value, _, _| { /* track */ })
                    .render(cx, window),
            )
            .render(cx),
    )
    .child(submit.unwrap_or_else(|| gpui::div().into_any_element()))
```

| Form method | Effect |
| --- | --- |
| `.value(field, value)` | Seed a field value |
| `.error(field, message)` | Attach a validation message |
| `.submit(label)` | Create a submit button labeled `label` |
| `.submit_button(cx)` | Returns the wired `AnyElement`, or `None` |
| `.trigger_submit(window, cx)` | Fire `on_submit` programmatically |
| `.on_submit(f)` | `Fn(HashMap<SharedString, String>, &mut Window, &mut App)` |

| FormField method | Effect |
| --- | --- |
| `.label(text)` | Field label |
| `.required(bool)` | Required marker |
| `.help(text)` | Helper text |
| `.error(text)` | Error text |
| `.input(element)` | The control to wrap |

Validation is yours: compute errors in `on_submit` (or on change), store them on the view, and pass them back through `.error(...)` and `.error(field, ...)`.

## Composition: a complete settings form

```rust
use gpui::{IntoElement, ParentElement, Styled};
use yororen_ui::headless::layout::{Inset, Spacing, column};

column("form-page", cx)
    .w_full()
    .p(Inset::Xl)
    .gap(Spacing::Lg)
    .child(
        form_field("name-field", "name", cx)
            .label("Display name")
            .required(true)
            .input(
                text_input("name")
                    .placeholder("Ada Lovelace")
                    .value(self.name.clone())
                    .on_change(|value, _, _| { /* track */ })
                    .render(cx, window),
            )
            .render(cx),
    )
    .child(
        form_field("bio-field", "bio", cx)
            .label("Bio")
            .help("A short description shown on your profile.")
            .input(
                text_area("bio")
                    .value(self.bio.clone())
                    .on_change(|value, _, _| { /* track */ })
                    .render(cx, window),
            )
            .render(cx),
    )
    .child(
        form_field("notify-field", "notify", cx)
            .label("Email notifications")
            .input(
                switch("notify", cx)
                    .checked(self.notify)
                    .on_toggle(|checked, _, _, _| { /* track */ })
                    .render(cx),
            )
            .render(cx),
    )
    .render(cx)
```

## See also

- [Selection](Components-Selection) — when a choice is better expressed as a dropdown.
- [Layout](Components-Layout) — building the surrounding page.
- [Accessibility](Accessibility) — keyboard behavior for text and toggles.
