# XML

`xml_file!` compiles a `.xml` file into headless builder calls during macro
expansion. The markup becomes ordinary Rust, so there is no runtime parser, no
schema lookup at run time, and no stringly-typed dispatch.

Two rules shape how it is used:

- **Layout lives in XML.** Layout tags, spacing, and component props.
- **Logic lives in Rust.** State, handlers, and derived values are bound into
  scope before the macro runs, and the XML refers to them by name.

## Setup

The facade enables XML by default:

```toml
yororen_ui = "0.4"           # default = ["xml"]
```

```rust
use yororen_ui::xml_file;
```

`xml_file!` reads a `.xml` file at compile time and expands it into an element
you can return from `Render::render`. The path is resolved relative to the `.rs`
file that invokes the macro, and the file is registered with Cargo, so editing
it rebuilds that crate.

### Inline `xml!`

`xml!` is exported next to `xml_file!` and accepts the same markup, but in 0.4.0
the inline form does not parse: the macro converts its token stream to a string
before handing it to the XML parser, and that conversion inserts spaces after
every `<` (`< Column >`), which XML forbids. The result is a compile error reading
`unexpected token` at the first tag. Put the markup in a `.xml` file and call
`xml_file!` instead — every demo does. The rest of this page uses `xml_file!`.

## A first view

`src/ui/header.xml`:

```xml
<Column gap="8">
    <Label id="title" text={title} strong />
    <Label id="count" text="Unread: {unread_count}" muted />
</Column>
```

```rust
use gpui::{Context, IntoElement};
use yororen_ui::xml_file;

struct Inbox;

impl Inbox {
    fn header(&self, cx: &mut Context<Self>) -> impl IntoElement {
        let title = "Inbox";
        let unread_count = 3;

        xml_file!(cx = &mut **cx, "ui/header.xml")
    }
}
```

Three things to notice:

1. **`cx = &mut **cx,`** threads an `&mut App` into the generated factory calls.
   `Context<T>` derefs to `App`, so `&mut **cx` is the usual form. With no clause
   at all, the macro passes the bare identifier `cx`; inside `Render::render`
   that is a `&mut Context<Self>`, which coerces to `&mut App`, so it works.
   Write the clause explicitly when the variable has a different name.
2. **`text="Unread: {unread_count}"`** interpolates a Rust value into the
   string. `text={expr}` is the general form: arbitrary Rust evaluated in the
   surrounding scope.
3. **`strong`** with no value is a boolean flag.

Only identifiers bound in the Rust function are visible to the file — here,
`title` and `unread_count`. Nothing else is in scope, so there is no accidental
coupling to view internals.

## Values

Three forms:

| Form | Example | Meaning |
| --- | --- | --- |
| Literal | `text="Inbox"` | Taken verbatim as a string |
| Text interpolation | `text="Unread: {count}"` | Fragments plus `{expr}` placeholders |
| Brace expression | `text={label.clone()}` | Arbitrary Rust expression |

Interpolation is available on the **text argument** of a component — `<Label>`,
`<Text>`, `<Heading>`, `<Badge>`, `<Tooltip>` (`text`), `<Disclosure>` and
`<ListItem>` (`title`), `<Tag>`, `<ShortcutHint>`, `<TreeItem>` (`label`), and
`<FormField>` (`name`). Each `{…}` is Rust that must implement `Display`, and the
macro builds a `format!` call out of the pieces:

```xml
<Label id="count" text="Unread: {count}" />
<Label id="count_fmt" text={format!("Unread: {}", count)} />
```

Those two lines compile to the same thing.

Interpolation does **not** apply to ordinary string props. `caption="Add {n}"` on
a `<Button>` and `placeholder="Search {field}"` are taken literally; use a brace
expression for those:

```xml
<Button id="add" caption={format!("Add {}", n)} />
```

There is no escape sequence for a literal `{` inside an interpolated text
argument. If the displayed text must contain braces, pass a brace expression
containing a string literal instead.

Boolean flags also work on components: `<Label id="title" text={title} strong />`.
A bare attribute name is normalized to `="true"`, so `strong` and
`strong="true"` are equivalent. On `<Div>`, layout flags must be bare —
`<Div flex="true">` is rejected with an error asking you to drop the value.

### Two-way binding

`@bind={entity}` wires a component's value both ways: the macro reads the entity
to seed the component and writes back on change.

`ui/consent.xml`:

```xml
<Row gap="8" items_center>
    <Checkbox id="agree" @bind={agree} />
    <Label id="agree_label" text="I agree" />
</Row>
```

```rust
let agree = cx.new(|_| false);

xml_file!(cx = &mut **cx, "ui/consent.xml")
```

The entity must implement `XmlBinding<T>`, which is implemented for
`Entity<T>` where `T: Clone`. That covers `Entity<bool>`, `Entity<String>`,
`Entity<f32>`, and any plain data type you define.

The macro picks the component's value prop (`value`, `checked`, or `selected`)
and its change event (`on_change`, or `on_toggle`). Text inputs bind `String`,
numeric inputs bind `f64` / `f32` / `usize`, and checkboxes, switches, and
radios bind `bool`.

Each bound field needs its own entity. Two checkboxes bound to the same
`Entity<bool>` are the same checkbox as far as the macro is concerned — one
toggles, both redraw.

## Layout attributes

Layout tags fall into two families with different attribute rules.

### `Column`, `Row`, `Wrap`, `Center`, `Stack`, `Expanded`

These are headless layout components. Their attributes are typed props, so a
value can name a theme token as well as a pixel size:

| Attribute | Accepted values |
| --- | --- |
| `gap` (`row_gap` / `col_gap` on `Wrap`) | number = px, `Npx`, `Nrem`, or `xs` / `sm` / `md` / `lg` / `xl` / `xxl` |
| `p` (plus `px`, `py`, `m` on `Column` / `Row`) | number = px, `Npx`, `Nrem`, or `xs` … `xl` |
| `items` | `start`, `end`, `center`, `baseline`, `stretch` |
| `justify` | `start`, `end`, `center`, `between`, `around`, `evenly` |
| `w`, `h` | number = px, `Npx`, `Nrem`, `N%`, `full`, `fit`, `auto` |
| Flags | `items_center`, `justify_between`, `justify_center`, `w_full`, `h_full`, `scrollable` (`scrollable` only on `Column` / `Row`) |

`Center` and `Stack` accept only `w` / `h`; `Expanded` takes no props of its
own. `Wrap` adds `row_gap` / `col_gap` and has no `justify_*` flags — write
`justify="between"` there.

```xml
<Column gap="12" p="16" justify_between>
    <Row gap="md" items="center"> … </Row>
</Column>
```

`gap="8"` is 8 px; `gap="md"` looks up the theme's spacing token. `items="center"`
and `items_center` are two spellings of the same alignment, and
`justify="between"` matches `justify_between`.

Each component already establishes its axis — `Column` renders
`.flex().flex_col()`, `Row` renders `.flex().flex_row()` — so `flex` and
`flex_col` are redundant here. They still work through the style pass-through
described below.

### `Div`

`<Div>` is the plain gpui container, and its attributes are gpui `Styled`
shorthands:

| Value | Becomes |
| --- | --- |
| `gap="8"` | `.gap(px(8.))` |
| `gap="8px"` | `.gap(px(8.))` |
| `gap="2rem"` | `.gap(rems(2.))` |
| `w="50%"` | `.w(relative(0.5))` (width/height/size only) |
| `gap="0p5"` | `.gap_0p5()` (legacy tailwind suffix) |
| `flex_col` | `.flex_col()` — and `.flex()` is added automatically |
| `flex_1` | `.flex_1()` |
| `items_center` | `.items_center()` |
| `justify_between` | `.justify_between()` |
| `border_color="#2A2A2F"` | `.border_color(rgb(...))` |

`<Div flex_col gap="8">` therefore just works: the macro emits `.flex()` before
`.flex_col()`, because gpui's `flex_col()` sets direction but not display.

Numbers here are pixels; `gap="md"` is not a token on `<Div>`. Percentages are
only accepted on `w`, `h`, `size`, `min_w`, `min_h`, `max_w`, and `max_h`;
`gap="50%"` is a compile error. Alignment is a flag, not `items="center"`. Any
attribute that is neither a known flag nor a style prefix is rejected with the
list of attributes the tag accepts.

### Style pass-through on any component

Leaves accept the same style shorthands as `<Div>` and apply them to their
rendered element. `<Spacer id="gap" w_full h={gpui::px(16.)} />` and
`<Label id="title" text="Hi" w_full />` work without wrapping in a `<Div>`.

## Events

An event attribute points at a function or method. The macro fills in the
event signature for you:

```xml
<Button id="inc" caption="+" on_click={controller.increment} />
```

`controller.increment` is a field access, so the macro emits:

```rust
{
    let __auto_clone = (controller).clone();
    move |__ev, __window: &mut gpui::Window, cx: &mut gpui::App| {
        __auto_clone.increment(__ev, __window, cx)
    }
}
```

The receiver is cloned once, before the closure, so `controller` does not need
to be `Copy` — just `Clone`. This is why the controller pattern works: every
handler clones the same cheap handle.

### Handler signatures by event

| Event | Closure parameters |
| --- | --- |
| `on_click` | `(&ClickEvent, &mut Window, &mut App)` |
| `on_change` on text inputs | `(&str, &mut Window, &mut App)` |
| `on_change` on number / slider | `(f64, &mut Window, &mut App)` / `(f32, …)` |
| `on_toggle` on checkbox, switch, radio, toggle button | `(bool, Option<&ClickEvent>, &mut Window, &mut App)` |
| `on_toggle` everywhere else | `(&ClickEvent, &mut Window, &mut App)` |
| `on_clear`, `on_start_capture`, `on_cancel_capture` | `(&mut Window, &mut App)` |
| `on_scroll` | `(Point<Pixels>, Size<Pixels>, &mut Window, &mut App)` |
| `on_visible_range_change` | `(Range<usize>, usize, &mut Window, &mut App)` |

The first parameter's type is whatever the component's setter expects. Match the
method you point at to the event, or write a closure with the exact shape.

### Extra arguments

`bind!(callee, args…)` binds additional leading arguments:

```xml
<For each={todos} let:item let:index={i} key={i}>
    <Button id={format!("remove_{}", i)} caption="Remove"
            on_click={bind!(controller.remove, i)} />
</For>
```

The generated call is `controller.remove(i, __ev, __window, cx)` — bound
arguments first, event arguments last. The method signature is therefore
`fn remove(&self, index: usize, ev: &ClickEvent, window: &mut Window, cx: &mut App)`.

### Inline closures

Closures are allowed when the logic is one line and local to the view:

```xml
<Button id="clear" caption="Clear"
        on_click={move |_ev, _window, cx| {
            draft_for_clear.update(cx, |draft, cx| {
                draft.clear();
                cx.notify();
            });
        }} />
```

Two constraints apply:

- A closure captures by value. `draft_for_clear` above is a clone of the
  `Entity<String>` bound in Rust; if you capture `draft` directly, the entity
  moves and cannot be used by a later XML call in the same function.
- The third closure parameter is `&mut App`, not `Context<T>`. `App::notify`
  requires an entity id, so repaint through `entity.update(cx, |_, cx| cx.notify())`
  rather than `cx.notify()`.

Anything longer belongs in the controller. XML files are harder to refactor and
harder to unit test than Rust, and the codegen exists to keep them declarative.

### Modifiers

Event names accept dot suffixes:

| Suffix | Effect |
| --- | --- |
| `.stop` | `cx.stop_propagation()` before running the handler |
| `.prevent` | `window.prevent_default()` |
| `.ctrl`, `.shift`, `.alt` | Require the modifier |
| `.platform`, `.meta`, `.cmd` | Require the platform key |
| `.function` | Require a function key |

```xml
<Button id="close" caption="Close" on_click.stop={controller.close} />
<Button id="delete" caption="Delete" on_click.platform={controller.delete} />
```

Modifiers compose left to right: `on_click.platform.stop` runs only when the
platform key is held and swallows the click so a parent handler does not also
run.

Two suffixes need care:

- **`.secondary`** is accepted by the name parser, but the generated code reads
  `modifiers().secondary` as a field. gpui-ce 0.3.0 exposes `Modifiers::secondary()`
  as a method, so the expansion does not compile. Use `.platform` (Command on
  macOS) or `.ctrl` (Control elsewhere) instead.
- **Key-name filters** (`.enter`, `.escape`, `.tab`, …) emit
  `event.keystroke()`. The built-in XML events carry a click or a value, not a
  keystroke, so these filters do not type-check there either.

Modifier filters read the event payload: `&ClickEvent` exposes
`modifiers()`, which is what `.ctrl`, `.shift`, `.alt`, `.platform`, and
`.function` inspect.

## Control flow

### If / ElseIf / Else

```xml
<If condition={notifications}>
    <Label id="on" text="Notifications ON" strong />
</If>
<ElseIf condition={!notifications}>
    <Label id="off" text="Notifications OFF" muted />
</ElseIf>
<Else>
    <Label id="unknown" text="—" />
</Else>
```

Consecutive `If`/`ElseIf`/`Else` siblings collapse into one Rust `if` chain, so
they behave exactly like the Rust construct. Put anything between them and the
chain is broken — the later branches become independent.

### For

```xml
<For each={tasks} let:item let:index={i} key={i}>
    <Row gap="8" items_center>
        <Checkbox id={format!("task_{}", i)} @bind={item.done} />
        <Label id={format!("task_label_{}", i)} text={item.label.clone()} />
    </Row>
</For>
```

| Attribute | Required | Meaning |
| --- | --- | --- |
| `each` | yes | An expression with `.iter()` — rows are visited by reference |
| `let:item` | no | Binds `item`; without the attribute the binding is `it` |
| `let:item={task}` | no | Binds a custom name; the brace form is what carries the name |
| `let:index={i}` | no | Binds the enumerate index (bare `let:index` also gives `i`) |
| `key` | strongly recommended | Stable identity per row |

Three details matter:

- A bare `let:task` does **not** bind `task`. The name only comes from the
  brace form, `let:item={task}`; the bare form always uses the default name. If
  the XML mentions `task` after `let:task`, the build fails with an unresolved
  name.
- Rows are references. In the snippet, `item` is `&Task`, so an owned field must
  be cloned: `text={item.label.clone()}`.
- Without `key`, rows are unkeyed: reordering can move stateful children to the
  wrong row, and the macro prints a warning to stderr at build time. `key={i}`
  is fine for static lists; use a stable id (`key={item.id}`) for anything that
  reorders. The key becomes the row wrapper's element id, `for_row_{key}`.

### Match / Case

```xml
<Match on={connection}>
    <Case pattern={crate::state::ConnectionStatus::Disconnected}>
        <Label id="conn_off" text="Status: disconnected" muted />
    </Case>
    <Case pattern={crate::state::ConnectionStatus::Connected}>
        <Label id="conn_ok" text="Status: connected" strong />
    </Case>
</Match>
```

Patterns are Rust patterns in brace expressions. The arms become a `match`
expression, so exhaustiveness applies — add a fallback `Case` if the enum is
`#[non_exhaustive]`. `<Match>` requires at least one `<Case>`.

### State

`<State>` mints a local entity for a subtree:

```xml
<State name="count" default={counter * 7}>
    <Label id="state_value" text={format!("Local count = {}", count.read(cx))} strong />
</State>
```

`name` must be a plain identifier and `default` is required. The entity is
created **on every render**, seeded from `default`, so read it as a derived
local value: children can call `count.read(cx)` without recomputing, but edits
stored in it are discarded on the next render. For durable state, keep an
`Entity<T>` in Rust and bind it with `@bind`.

## Composing files

### `xml_file!`

Keep markup out of Rust once a view grows past a screenful:

```rust
use gpui::{Context, IntoElement};
use yororen_ui::xml_file;

fn render(&mut self, _window: &mut Window, cx: &mut Context<Self>) -> impl IntoElement {
    let todos = self.state.read(cx).todos.clone();
    let controller = self.controller.clone();

    xml_file!(cx = &mut **cx, "ui/showcase.xml")
}
```

The path is resolved relative to the file that calls the macro, at compile time.
Every identifier the XML uses must be bound in scope above the call — that is the
entire interface between Rust and markup.

`xml_file!` accepts `window = &mut *window` when the file uses components whose
render method needs a window: `<TextInput>`, `<PasswordInput>`, `<SearchInput>`,
`<TextArea>`, `<NumberInput>`, `<FilePathInput>`, `<KeybindingInput>`,
`<ComboBox>`, `<TreeItem>`, `<VirtualList>`, and `<ScrollView>`. Without the clause
the generated code refers to a bare `window` identifier, which only exists if
the function has a parameter of that name.

### Include

`<Include src="ui/shared/section.xml" />` splices another file at compile time.
Shared files usually root themselves at `<Fragment>`, which contributes no
element of its own:

```xml
<Fragment>
    <Include src="ui/shared/cell.xml" />
    <Include src="ui/shared/section.xml" />

    <VirtualList id="gallery-sections" size_full>
        <Section><Include src="ui/sections/actions.xml" /></Section>
        <Section><Include src="ui/sections/inputs.xml" /></Section>
    </VirtualList>
</Fragment>
```

An included file whose root is not `<Fragment>` keeps that root element; a
`<Fragment>` root is spliced away. Included files share the caller's scope, so a
file can reference identifiers bound in the Rust function that invokes
`xml_file!`. Paths in `src` resolve against the `.rs` file that calls the macro,
at every nesting level — not against the file that contains the `<Include>`.

### Template and Slot

`<Template name="Section">` defines a reusable tag; `<Slot />` marks where
children go:

```xml
<!-- ui/shared/section.xml -->
<Fragment>
    <Template name="Section">
        <Div flex_col gap="16" p="16" w_full>
            <Slot />
        </Div>
    </Template>
</Fragment>
```

Used as `<Section> … </Section>`. `<Fragment>` is a file-root construct: it groups
children without emitting an element, and it is only meaningful at the root of a
`.xml` file, not inside an inline `xml!` block. Templates are scoped to the
expanded document: includes are spliced in before templates are collected, so a
template defined in any included file is visible everywhere in the same macro
call, and definition order does not matter. Duplicate names are a compile error.

## Custom tags

For application widgets that do not exist in the schema, register a factory:

```rust
use gpui::{AnyElement, InteractiveElement, ParentElement, Styled, div};

fn render_status_pill(id: String, cx: &mut gpui::App) -> AnyElement {
    let _ = cx;
    div()
        .id(id)
        .px(gpui::px(8.))
        .py(gpui::px(2.))
        .rounded(gpui::px(9999.))
        .child("beta")
        .into_any_element()
}

yororen_ui::register_xml_component!(StatusPill => render_status_pill);
```

Then use it anywhere in XML:

```xml
<StatusPill id="header-pill" />
```

The factory signature is fixed:

```rust
fn(String, &mut gpui::App) -> gpui::AnyElement
```

The `String` is the `id` attribute, so your widget can honour element identity.
Registration uses `inventory`, so the tag is available anywhere in the crate
without an init call; the first matching descriptor wins.

Custom tags are resolved at **runtime**, unlike built-in tags. A typo therefore
does not fail the build — it renders an empty div and prints a stderr line
beginning `yororen-ui-xml: unknown xml component tag` on every frame.

> **Dependency note.** The generated code for a custom tag calls
> `::yororen_ui_xml::runtime::render_or_empty`. Because that path is absolute, a
> crate that registers custom tags must depend on `yororen-ui-xml` directly,
> even though `yororen_ui` re-exports it as `yororen_ui::xml`:
>
> ```toml
> yororen_ui = { version = "0.4", features = ["xml"] }
> yororen_ui_xml = "0.4"
> ```
>
> The `gallery_xml` and `showcase_xml` demos both list it.

## A complete example

A task list: state in Rust, layout in XML, handlers on a controller.

### State

```rust
// src/state.rs
use gpui::{App, AppContext, Entity};

#[derive(Clone)]
pub struct Task {
    pub label: String,
    pub done: Entity<bool>,
}

pub struct TaskState {
    pub draft: Entity<String>,
    pub tasks: Vec<Task>,
}

impl TaskState {
    pub fn new(cx: &mut App) -> Self {
        Self {
            draft: cx.new(|_| String::new()),
            tasks: vec![
                Task { label: "Write the XML".into(), done: cx.new(|_| true) },
                Task { label: "Ship it".into(), done: cx.new(|_| false) },
            ],
        }
    }
}
```

### Controller

```rust
// src/controller.rs
use gpui::{App, AppContext, ClickEvent, Entity, Window};

use crate::state::{Task, TaskState};

#[derive(Clone)]
pub struct TaskController {
    state: Entity<TaskState>,
}

impl TaskController {
    pub fn new(state: Entity<TaskState>) -> Self {
        Self { state }
    }

    pub fn state(&self) -> Entity<TaskState> {
        self.state.clone()
    }

    pub fn add_task(&self, _ev: &ClickEvent, _window: &mut Window, cx: &mut App) {
        self.state.update(cx, |state, cx| {
            let label = state.draft.read(cx).trim().to_string();
            if label.is_empty() {
                return;
            }
            let done = cx.new(|_| false);
            state.tasks.push(Task { label, done });
            state.draft.update(cx, |draft, cx| {
                draft.clear();
                cx.notify();
            });
            cx.notify();
        });
    }
}
```

The handler receives `&mut App`, which has no `notify()` of its own. Repainting
goes through `Entity::update`, whose closure receives `&mut Context<T>`.

### View

```rust
// src/view.rs
use gpui::{Context, IntoElement, Render, Window};

use crate::controller::TaskController;
use yororen_ui::xml_file;

pub struct TaskView {
    controller: TaskController,
}

impl TaskView {
    pub fn new(cx: &mut Context<Self>, controller: TaskController) -> Self {
        cx.observe(&controller.state(), |_, _, cx| cx.notify()).detach();
        Self { controller }
    }
}

impl Render for TaskView {
    fn render(&mut self, window: &mut Window, cx: &mut Context<Self>) -> impl IntoElement {
        let controller = self.controller.clone();
        let state = self.controller.state();
        let state = state.read(cx);
        let tasks = state.tasks.clone();
        let draft = state.draft.clone();

        xml_file!(cx = &mut **cx, window = &mut *window, "ui/tasks.xml")
    }
}
```

`src/ui/tasks.xml`:

```xml
<Column gap="12" p="16">
    <Label id="tasks_title" text="Tasks" strong />

    <Row gap="8" items_center>
        <Div flex_1>
            <TextInput id="draft" placeholder="New task…" @bind={draft} />
        </Div>
        <Button id="add" caption="Add" variant="primary"
                on_click={controller.add_task} />
    </Row>

    <For each={tasks} let:item let:index={i} key={i}>
        <Row gap="8" items_center>
            <Checkbox id={format!("task_row_{}", i)} @bind={item.done} />
            <Label id={format!("task_row_label_{}", i)} text={item.label.clone()} />
        </Row>
    </For>
</Column>
```

What this demonstrates end to end:

- **State** is plain Rust entities; the view observes the aggregate entity and
  repaints when it changes.
- **Two-way binding** covers both the draft string and each row's checkbox,
  without a single change handler in the Rust code.
- **Per-row identity** comes from the `format!` in each id; reusing a constant
  id would let the first row's focus and state leak into every other row.
- **The controller** is cloned into each handler by the macro, so
  `on_click={controller.add_task}` needs no closure boilerplate.
- **The XML** contains no logic beyond per-row `format!` calls and one binding.

## Rules and diagnostics

| Rule | Consequence when broken |
| --- | --- |
| Leaves require `id` | Compile error: `<X> requires an id attribute` |
| Sibling ids must be unique | gpui shares state between same-id elements |
| Unknown attribute | Compile error naming the accepted attributes for that tag |
| Custom names need `let:item={name}` | A bare `let:name` binds the default, so the name is unresolved |
| Unknown tag | Runtime lookup; if unregistered, empty div + stderr warning per frame |
| `If`/`ElseIf`/`Else` must be adjacent | Later branches become independent elements |
| `<For>` without `key` | Build-time stderr warning; stateful rows may lose identity |
| Template names are document-unique | Compile error on the duplicate |
| `.secondary` modifier | Expansion does not compile; use `.platform` or `.ctrl` |

Errors carry a line and column from the `.xml` file plus a one-line snippet; the
compiler attributes them to the `xml_file!` call, so the note is what points at
the offending attribute.

Two more practical notes:

- **No hot reload.** XML is read during macro expansion; editing a `.xml` file
  rebuilds the crate that includes it, but the running app is not patched.
- **Everything is type-checked.** A brace expression that does not type-check
  fails the build, with the error anchored at the macro call and the XML
  location in the note.

## Related

- [XML-Reference](XML-Reference) — every tag, attribute, and event in one table
- [Development-Model](Development-Model) — the Rust side of the pattern above
- [Components](Components) — what each tag renders to
- [Demos](Demos) — `showcase_xml` and `gallery_xml` in full
