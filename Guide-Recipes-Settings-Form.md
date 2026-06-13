# Recipe: Settings form (`form` + `form_field` + the 7 text inputs)

This recipe builds a real settings form using the v0.3 headless
API. It shows all 7 text inputs wired with the canonical
`cx.entity().clone()` pattern, plus `form` + `form_field` for
the labels + errors, and a primary submit button.

Goal:

- Consistent label / control alignment.
- Inline help + inline error.
- "Uncontrolled" text inputs (smooth typing — no echo per
  keystroke into the render tree).
- Validation that updates the form's error map and a submit
  handler that reads it back.

## Building blocks

- **`form(id, cx)`** — owns field values, errors, and a
  `HashMap<SharedString, String>` snapshot the submit callback
  receives. Builder methods: `.value(field, v)`, `.error(field,
  e)`, `.submit(label)`, `.on_submit(cb)`, `.submit_button(cx)`
  for an auto-generated Primary submit button. Takes 2 args
  (id + `&mut App`).
- **`form_field(id, name, cx)`** — labelled wrapper for one
  input. Builder methods: `.label(text)`, `.required(bool)`,
  `.error(text)`, `.help(text)`, `.input(any_element)`. Takes
  3 args (id, name, `&mut App`).
- **The 7 text inputs** — `text_input`, `password_input`,
  `search_input`, `number_input`, `file_path_input`,
  `keybinding_input`, `text_area`. Each takes 1 arg (id) and
  renders via `.render(cx, window)` — **both arguments are
  required** because the renderer registers an IME handler on
  `window`.

## State

```rust
use std::path::PathBuf;

#[derive(Default)]
pub struct SettingsState {
    pub email:           String,
    pub email_error:     Option<String>,
    pub password:        String,
    pub number:          f64,
    pub search:          String,
    pub workspace_path:  Option<PathBuf>,
    pub keybinding:      String,
    pub notes:           String,
    pub submit_count:    u32,
}
```

## Full form wiring

```rust
use std::collections::HashMap;

use gpui::{
    Context, IntoElement, ParentElement, Render, SharedString, Styled, Window, div, px,
};
use yororen_ui::headless::file_path_input::file_path_input;
use yororen_ui::headless::form::form;
use yororen_ui::headless::form_field::form_field;
use yororen_ui::headless::keybinding_input::{KeybindingInputMode, keybinding_input};
use yororen_ui::headless::number_input::number_input;
use yororen_ui::headless::password_input::password_input;
use yororen_ui::headless::search_input::search_input;
use yororen_ui::headless::text_area::text_area;
use yororen_ui::headless::text_input::text_input;

pub struct SettingsPage;

impl Render for SettingsPage {
    fn render(&mut self, _w: &mut Window, cx: &mut Context<Self>) -> impl IntoElement {
        let entity = cx.entity();

        // Snapshot the values once for the form's initial map.
        let state = entity.read(cx);
        let email       = state.email.clone();
        let pw          = state.password.clone();
        let number      = state.number;
        let search      = state.search.clone();
        let path_str    = state.workspace_path.as_ref()
            .map(|p| p.display().to_string()).unwrap_or_default();
        let kb          = state.keybinding.clone();
        let notes       = state.notes.clone();
        let email_error = state.email_error.clone();
        drop(state);

        // ---- Form scaffold ------------------------------------------------
        let entity_for_form = entity.clone();
        let form_el = form("settings-form", &mut *cx)
            .value("email",    email.clone())
            .value("password", pw.clone())
            .value("number",   number.to_string())
            .value("search",   search.clone())
            .value("path",     path_str.clone())
            .value("keybind",  kb.clone())
            .value("notes",    notes.clone())
            .error("email", email_error.as_deref())
            .submit("Save")
            .on_submit(move |vals: HashMap<SharedString, String>, _w, cx| {
                entity_for_form.update(cx, |s, _cx| {
                    s.submit_count += 1;
                    if let Some(e) = vals.get("email") {
                        s.email = e.to_string();
                        s.email_error = if e.contains('@') {
                            None
                        } else {
                            Some("must contain @".into())
                        };
                    }
                    if let Some(p) = vals.get("password") { s.password = p.to_string(); }
                    if let Some(n) = vals.get("number")   { s.number   = n.parse().unwrap_or(0.0); }
                    if let Some(q) = vals.get("search")   { s.search   = q.to_string(); }
                    if let Some(p) = vals.get("path")     { s.workspace_path = Some(std::path::PathBuf::from(p)); }
                    if let Some(k) = vals.get("keybind")  { s.keybinding    = k.to_string(); }
                    if let Some(t) = vals.get("notes")    { s.notes         = t.to_string(); }
                });
            });

        let submit_btn = form_el.submit_button(&mut *cx)
            .expect("submit label was set");

        // ---- Field: email (with inline error) -----------------------------
        let entity_for_email = entity.clone();
        let email_field = form_field("settings-email", "email", &mut *cx)
            .label("Email")
            .required(true)
            .help("Used for sign-in and notifications.")
            .input(
                text_input("settings-email-input")
                    .placeholder("you@example.com")
                    .on_change(move |new: &str, _w, cx| {
                        entity_for_email.update(cx, |s, _cx| {
                            s.email = new.to_string();
                        });
                    })
                    .render(cx, _w),
            )
            .render(&mut *cx);

        // ---- Field: password (masked) -------------------------------------
        let entity_for_pw = entity.clone();
        let password_field = form_field("settings-password", "password", &mut *cx)
            .label("Password")
            .help("8 characters minimum.")
            .input(
                password_input("settings-password-input")
                    .placeholder("••••••••")
                    .mask_char('•')
                    .on_change(move |new: &str, _w, cx| {
                        entity_for_pw.update(cx, |s, _cx| s.password = new.to_string());
                    })
                    .render(cx, _w),
            )
            .render(&mut *cx);

        // ---- Field: number (with min/max/step + stepper callbacks) --------
        let entity_for_num       = entity.clone();
        let entity_for_num_inc   = entity.clone();
        let entity_for_num_dec   = entity.clone();
        let number_field = form_field("settings-number", "number", &mut *cx)
            .label("Retries")
            .help("How many times to retry a failed request.")
            .input(
                number_input("settings-number-input")
                    .min(0.0).max(10.0).step(1.0)
                    .value(number)
                    .on_change(move |new: f64, _w, cx| {
                        entity_for_num.update(cx, |s, _cx| s.number = new);
                    })
                    .on_increment(move |next: f64, _w, cx| {
                        entity_for_num_inc.update(cx, |s, _cx| s.number = next);
                    })
                    .on_decrement(move |next: f64, _w, cx| {
                        entity_for_num_dec.update(cx, |s, _cx| s.number = next);
                    })
                    .render(cx, _w),
            )
            .render(&mut *cx);

        // ---- Field: search (with on_clear) --------------------------------
        let entity_for_search = entity.clone();
        let search_field = form_field("settings-search", "search", &mut *cx)
            .label("Default search engine")
            .input(
                search_input("settings-search-input")
                    .placeholder("Search…")
                    .on_change(move |new: &str, _w, cx| {
                        entity_for_search.update(cx, |s, _cx| s.search = new.to_string());
                    })
                    .on_clear(|_w, _cx| {
                        // Renderer already cleared the input's value on
                        // Escape; this hook is for the caller's extra
                        // work (logging, re-fetching).
                    })
                    .render(cx, _w),
            )
            .render(&mut *cx);

        // ---- Field: file path (with native browse) ------------------------
        let entity_for_path = entity.clone();
        let path_field = form_field("settings-path", "path", &mut *cx)
            .label("Workspace")
            .help("Used for caches and profiles.")
            .input(
                file_path_input("settings-path-input")
                    .placeholder("/path/to/folder")
                    .on_change(move |new: &str, _w, cx| {
                        entity_for_path.update(cx, |s, _cx| {
                            s.workspace_path = Some(std::path::PathBuf::from(new));
                        });
                    })
                    .on_browse(move |_picked: &str, _w, _cx| {
                        // Renderer already wrote the picked path into
                        // the input's state and fired on_change.
                    })
                    .render(cx, _w),
            )
            .render(&mut *cx);

        // ---- Field: keybinding (with start_capture / cancel_capture) ------
        let entity_for_kb_change = entity.clone();
        let entity_for_kb_start  = entity.clone();
        let entity_for_kb_cancel = entity.clone();
        let keybinding_field = form_field("settings-keybind", "keybind", &mut *cx)
            .label("Toggle shortcut")
            .help("Click the field, then press a key combo.")
            .input(
                keybinding_input("settings-keybind-input")
                    .mode(KeybindingInputMode::Idle)
                    .on_change(move |new: &str, _w, cx| {
                        entity_for_kb_change.update(cx, |s, _cx| {
                            s.keybinding = new.to_string();
                        });
                    })
                    .on_start_capture(move |_w, cx| {
                        entity_for_kb_start.update(cx, |s, _cx| {
                            // … switch your status line to Capturing …
                        });
                    })
                    .on_cancel_capture(move |_w, cx| {
                        entity_for_kb_cancel.update(cx, |s, _cx| {
                            // … switch your status line back to Idle …
                        });
                    })
                    .render(cx, _w),
            )
            .render(&mut *cx);

        // ---- Field: notes (multi-line text_area) --------------------------
        let entity_for_notes = entity.clone();
        let notes_field = form_field("settings-notes", "notes", &mut *cx)
            .label("Notes")
            .help("Free-form notes. Enter inserts a newline.")
            .input(
                text_area("settings-notes-input")
                    .placeholder("Anything you want to remember…")
                    .on_change(move |new: &str, _w, cx| {
                        entity_for_notes.update(cx, |s, _cx| s.notes = new.to_string());
                    })
                    .render(cx, _w),
            )
            .render(&mut *cx);

        // ---- Compose into a scrollable column -----------------------------
        div()
            .size_full()
            .p_4()
            .flex()
            .flex_col()
            .gap_4()
            .id("settings-scroll")
            .overflow_y_scroll()
            .child(email_field)
            .child(password_field)
            .child(number_field)
            .child(search_field)
            .child(path_field)
            .child(keybinding_field)
            .child(notes_field)
            .child(div().pt_2().child(submit_btn))
    }
}
```

## Notes

- **`cx.entity().clone()` per closure.** Every `on_change` /
  `on_clear` / `on_browse` / `on_increment` / `on_decrement` /
  `on_start_capture` / `on_cancel_capture` closure needs its
  own `entity.clone()` at construction time. The closure owns
  the clone; the original entity stays on the render context.
  The `inputs_demo`
  (`crates/yororen-ui-demos/inputs_demo/src/inputs_app.rs`)
  has all 7 wired this way.
- **All input `.render()` calls take `(cx, window)` — not
  just `(cx)`.** The renderer registers an IME handler on
  `window`. `form_field.input(el)` accepts an `AnyElement`,
  so feed it the result of `.render(cx, window)` directly.
- **`.value(seed)` is set once at form construction time.**
  Don't echo the current value back into `.value(...)` every
  render — the text input owns its own caret / selection
  state and reading back on every render resets both, which
  is the "feedback loop" bug v0.3 was redesigned to avoid.
- **`number_input` has three callbacks.** `on_change(f64, …)`
  for the typed value, `on_increment(f64, …)` and
  `on_decrement(f64, …)` for the stepper buttons. All three
  write to the same field.
- **`keybinding_input` has its own mode.** `Idle | Capturing`.
  The renderer drives the mode transitions; you wire
  `on_start_capture` / `on_cancel_capture` to update your
  status line. Both are 2-arg
  `Fn(&mut Window, &mut App)`.
- **`search_input.on_clear` is 2-arg**
  (`Fn(&mut Window, &mut App)`) — no `&str` payload.
- **Submit button is auto-generated.**
  `form_el.submit_button(cx)` returns a ready-wired Primary
  button that fires `on_submit` with a snapshot of `values`.
  Place it where it makes sense — typically the last child
  of the form column.
- **Validation lives in `on_submit`.** The renderer's job is
  to lay out the fields (label / input / help / error). Your
  job is the validation logic — set `.error(field, msg)` on
  the props for any field that should display an error.
- **`form(id, cx)` and `form_field(id, name, cx)` need `&mut
  App`.** Inline `&mut *cx` at each call site — never store
  in a `let` (it ties up the borrow of `cx`).
- **`text_input::init(cx)` must be called at boot.** If the
  user types and nothing happens, the keymap wasn't bound.
  See [Guide-Quick-Start](Guide-Quick-Start) §3.

## See also

- [Guide-Composing-UI](Guide-Composing-UI) §4 — the scrollable
  form pattern
- [Component-Form](Component-Form) — full API reference for
  `form`
- [Component-FormField](Component-FormField) — full API
  reference for `form_field`
- `codex-skills/yororen-ui-state-inputs` §5 — form +
  form_field
- `crates/yororen-ui-demos/inputs_demo/` — the canonical
  example for all 7 text inputs
