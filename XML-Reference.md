# XML reference

Every tag, attribute, directive, and event the XML layer understands. For the
narrative version with examples, read [XML](XML) first.

## Tag inventory

### Layout and structure

| Tag | Kind | Notes |
| --- | --- | --- |
| `Column` | layout | Vertical stack; typed layout props |
| `Row` | layout | Horizontal stack; typed layout props |
| `Div` | container | Plain block; gpui style shorthands |
| `Center` | layout | Centers children on both axes |
| `Stack` | layout | Children painted on top of each other |
| `Wrap` | layout | Wrapping flex row |
| `Expanded` | layout | Fills the remaining space |
| `Spacer` | leaf | Flexible gap; needs an `id` like every leaf |
| `Fragment` | file root | Groups children with no element of its own; only valid at the root of a `.xml` file |
| `ScrollView` | control flow | Scrollable viewport; mints a controller from `id` (or takes `controller={…}`); needs `window` |
| `VirtualList` | control flow | Virtualized list; needs `window` in the preamble |
| `UniformVirtualList` | control flow | Fixed-height virtual list |

### Components

| Area | Tags |
| --- | --- |
| Text | `Label`, `Text`, `Heading`, `Icon`, `Image`, `Avatar`, `Badge`, `Tag` |
| Actions | `Button`, `IconButton`, `ToggleButton`, `ButtonGroup`, `SplitButton`, `FocusRing` |
| Inputs | `TextInput`, `PasswordInput`, `NumberInput`, `SearchInput`, `FilePathInput`, `TextArea`, `KeybindingInput`, `Switch`, `Checkbox`, `Radio`, `RadioGroup`, `Slider`, `Form`, `FormField` |
| Selection | `Select`, `ComboBox`, `Listbox`, `GridView` |
| Menus | `Menu`, `DropdownMenu` |
| Lists | `ListItem`, `Table`, `Tree`, `TreeItem`, `Disclosure`, `PipsPager` |
| Overlays | `Modal`, `Popover`, `Tooltip`, `Overlay` |
| Feedback | `Progress`, `Skeleton`, `EmptyState` |
| Layout | `Panel`, `Card`, `Divider` |
| Affordances | `KeybindingDisplay`, `ShortcutHint` |

Each component tag maps to the headless factory of the same name:
`<TextInput>` calls `headless::text_input::text_input`, and its props are the
builder methods on that factory's props struct. See the component pages for the
full list per tag.

## Attributes

### `id`

Required on every leaf. Optional on containers; supplying one promotes the
container to `Stateful<Div>`, which is required for stateful style methods such
as `overflow_y_scroll`.

```xml
<Button id="save" caption="Save" />
<Div id="scroller" overflow_y_scroll> … </Div>
```

Ids can be expressions, which is how per-row identity works:

```xml
<Label id={format!("row_{}", i)} text={item.label.clone()} />
```

### Layout props

`Column`, `Row`, `Wrap`, `Center`, `Stack`, and `Expanded` are headless layout
components; their attributes are typed props rather than gpui shorthands.

| Attribute | Values |
| --- | --- |
| `gap` (`row_gap` / `col_gap` on `Wrap`) | number = px, `Npx`, `Nrem`, or `xs` … `xxl` (theme spacing) |
| `p` (`px`, `py`, `m` on `Column` / `Row`) | number = px, `Npx`, `Nrem`, or `xs` … `xl` (theme insets) |
| `items` | `start`, `end`, `center`, `baseline`, `stretch` |
| `justify` | `start`, `end`, `center`, `between`, `around`, `evenly` |
| `w`, `h` | number = px, `Npx`, `Nrem`, `N%`, `full`, `fit`, `auto` |
| Flags | `items_center`, `justify_between`, `justify_center`, `w_full`, `h_full`, `scrollable` |

`gap="8"` is 8 px; `gap="md"` resolves through the theme. `items="center"` and
`items_center` are the same alignment. `Column` renders `.flex().flex_col()` and
`Row` renders `.flex().flex_row()`, so adding `flex` is redundant. `Center` and
`Stack` take only `w` / `h`; `Expanded` takes none of these; `Wrap` has
`row_gap` / `col_gap` and no `justify_*` flags.

### Style shorthands on `Div` and leaves

`<Div>` is the plain gpui container. Any leaf attribute that is not one of that
leaf's props passes through to its rendered element the same way. Both paths map
to gpui `Styled` methods.

**Spacing and sizing** (`gap`, `p`, `px`, `py`, `pt`, `pb`, `pl`, `pr`, `m`,
`mx`, `my`, `mt`, `mb`, `ml`, `mr`, `w`, `h`, `size`, `min_w`, `min_h`,
`max_w`, `max_h`, `inset`):

| Value | Result |
| --- | --- |
| `"8"` | `px(8.)` |
| `"8px"` | `px(8.)` |
| `"2rem"` | `rems(2.)` |
| `"50%"` | `relative(0.5)` — width/height/size only |
| `"0p5"` | `.gap_0p5()` style tailwind suffix |
| `{expr}` | Passed straight to the method |

**Flags** (no value): `flex`, `flex_col`, `flex_row`, `flex_col_reverse`,
`flex_row_reverse`, `flex_wrap`, `flex_wrap_reverse`, `flex_nowrap`, `flex_1`,
`flex_auto`, `flex_initial`, `flex_none`, `flex_grow`, `flex_shrink`,
`flex_shrink_0`, `items_start`, `items_end`, `items_center`, `items_baseline`,
`items_stretch`, `justify_start`, `justify_end`, `justify_center`,
`justify_between`, `justify_around`, `justify_evenly`, `w_full`, `h_full`,
`size_full`, `min_w_full`, `min_h_full`, `max_w_full`, `max_h_full`,
`overflow_hidden`, `overflow_x_hidden`, `overflow_y_hidden`, `overflow_scroll`,
`overflow_x_scroll`, `overflow_y_scroll`, `visible`, `invisible`, `block`,
`inline_block`, `inline_flex`, `hidden`, `relative`, `absolute`,
`cursor_default`, `cursor_pointer`, `cursor_text`, `cursor_move`,
`cursor_not_allowed`, `cursor_grab`, `cursor_grabbing`, `border`, `border_1`,
`border_2`, `border_4`, `border_8`, `border_t`, `border_b`, `border_l`,
`border_r`, `border_x`, `border_y`, `rounded`, `rounded_sm`, `rounded_md`,
`rounded_lg`, `rounded_xl`, `rounded_full`, `rounded_none`, `shadow_sm`,
`shadow_md`, `shadow_lg`, `shadow_xl`, `shadow_none`, `opacity_0`,
`opacity_25`, `opacity_50`, `opacity_75`, `opacity_100`.

A flex-direction flag emits `.flex()` first, so `<Div flex_col gap="8">` works
without writing `flex` twice.

**Colors**: `border_color="#rrggbb"` accepts a literal hex string (6 or 8 digits).
For anything else, use a brace expression with `cx.theme()`:

```xml
<Div border_1
     border_color={cx.theme().get_color("border.default").unwrap_or_default()} />
```

### Leaf props

Leaf attributes are typed. The common shapes:

| Type | Accepts | Example |
| --- | --- | --- |
| String | `"literal"`, `{expr}` | `caption="Save"` |
| Bool | bare flag, `"true"`, `{expr}` | `disabled`, `strong` |
| Number | `"8"`, `{expr}` | `size="14"` |
| Variant | `"neutral"`, `"primary"`, `"danger"` | `variant="primary"` |
| IconSource | `"name"` for a bundled icon | `icon="info"` |
| Color | `"#rrggbb"`, `{expr}` | `color="#FF0000"` |

The text argument also accepts `{expr}` interpolation: `text="Count: {n}"` expands
to `format!("Count: {}", n)`. This applies to `text`, `title`, `label`, and `name`
on the tags listed in [XML § Values](XML#values); other String props are taken
literally. A bare attribute name is only valid for Bool and Flag props.

Text content can also be a child for tags that support it
(`<Button>Save</Button>`), which is equivalent to `caption="Save"`.

## Directives

| Directive | Applies to | Meaning |
| --- | --- | --- |
| `@bind={entity}` | Checkbox, Switch, Radio, RadioGroup, ToggleButton, TextInput, PasswordInput, NumberInput, SearchInput, FilePathInput, TextArea, KeybindingInput, Slider | Two-way binding to an `Entity<T>` |
| `key={expr}` | `<For>` | Stable row identity |
| `let:item` / `let:item={name}` | `<For>` | Bare form binds `item`; the brace form sets a custom name |
| `let:index={name}` | `<For>` | Index binding name |
| `each={expr}` | `<For>` | Collection to iterate |
| `condition={expr}` | `<If>`, `<ElseIf>` | Branch predicate |
| `on={expr}` | `<Match>` | Value being matched |
| `pattern={expr}` | `<Case>` | Pattern for that arm |
| `name="x"` | `<State>`, `<Template>` | Binding name / template name |
| `default={expr}` | `<State>` | Seed for the entity `<State>` creates on every render |
| `src="path"` | `<Include>` | File to splice, relative to the `.rs` file that calls the macro |

`@bind` is expanded into a read plus the component's change/toggle handler, so
you should not also write `on_change` for the same value.

## Events by tag

| Tag | Events |
| --- | --- |
| `Button`, `IconButton` | `on_click` |
| `Checkbox`, `Switch`, `Radio`, `ToggleButton`, `Disclosure` | `on_toggle` (4-arg form for the toggle components) |
| `RadioGroup` | `on_change` |
| `TextInput` | `on_change`, `on_submit` |
| `TextArea` | `on_change` |
| `PasswordInput` | `on_change`, `on_submit` |
| `SearchInput` | `on_change`, `on_submit`, `on_clear` |
| `NumberInput` | `on_change`, `on_increment`, `on_decrement` |
| `FilePathInput` | `on_change`, `on_browse` |
| `KeybindingInput` | `on_change`, `on_start_capture`, `on_cancel_capture` |
| `Slider` | `on_change` |
| `Form` | `on_submit` |
| `ListItem`, `Tag` | `on_click` (`Tag` also `on_close`) |
| `TreeItem` | `on_click`, `on_toggle`, `on_check`, `on_double_click` |
| `Table`, `SplitButton` | `on_select` |
| `Overlay` | `on_close` |
| `ScrollView` | `on_scroll` |
| `VirtualList`, `UniformVirtualList` | `on_visible_range_change` |

### Event modifiers

Suffixes after the event name wrap the handler:

| Suffix | Effect |
| --- | --- |
| `.stop` | `cx.stop_propagation()` before the handler |
| `.prevent` | `window.prevent_default()` |
| `.ctrl`, `.shift`, `.alt` | Require that modifier |
| `.platform`, `.meta`, `.cmd` | Require the platform key |
| `.function` | Require a function key |

`.secondary` parses but does not compile against gpui-ce 0.3.0 (the expansion
reads a field where the crate exposes a method); use `.platform` or `.ctrl`.
Key-name filters such as `.enter` need an event that carries a keystroke, which
the built-in events do not.

Handler shapes are listed in [XML § Events](XML#events). Remember the two
families:

- **Click-style**: `(ev, &mut Window, &mut App)`
- **Toggle-style** on checkbox / switch / radio / toggle button:
  `(bool, Option<&ClickEvent>, &mut Window, &mut App)`

## Expressions

Brace expressions are full Rust. The macro copies them into the generated code
verbatim, so anything you can write in a function body works:

```xml
<Label id="count" text={format!("{} of {}", done, total)} />
<Div w={if wide { gpui::px(320.) } else { gpui::px(240.) }} />
<If condition={items.len() > 3 && !collapsed}>
    <Label id="more" text="Many items" />
</If>
```

Text arguments interpolate; other quoted values are literal:

```xml
<Label id="count" text="Count: {counter}" />    <!-- format!("Count: {}", counter) -->
<Label id="braces" text={"Count: {counter}"} /> <!-- literal braces -->
<Button id="add" caption="Add {n}" />           <!-- literal braces -->
```

Rules:

- Interpolation applies to the text argument only: `text` on `Label` / `Text` /
  `Heading` / `Badge` / `Tooltip`, `title` on `Disclosure` / `ListItem`, `label`
  on `Tag` / `ShortcutHint` / `TreeItem`, and `name` on `FormField`.
- A brace expression is inserted verbatim, so it must type-check against the
  setter it feeds.
- Ordinary string props (`caption`, `placeholder`, …) are taken literally; use
  `{format!(…)}` there.
- There is no escape sequence for a literal brace in an interpolated text
  argument; use a brace expression with a string literal instead.

## Diagnostics

| Message | Cause |
| --- | --- |
| `<X> requires an id attribute` | Leaf without `id` |
| `unknown attribute … on <X>; containers only accept shorthand style attributes` | Typo or a leaf prop on a container |
| `attribute … is a flag (no value)` | Wrote `flex="true"` instead of `flex` |
| `invalid value … for …` | Spacing value that is not a number/unit/suffix |
| `percentage values are only allowed on width/height/size` | `gap="50%"` |
| `unknown event modifier …` | Unknown suffix after an event name |
| `<For> requires an each={...} attribute` | Missing collection |
| `<For key> requires a brace expression` | `key="i"` instead of `key={i}` |
| `duplicate <Template name="…">` | Two templates with the same name in one file |
| `unknown xml component tag …` (runtime) | Custom tag not registered |

Compile errors are attributed to the `xml_file!` call; the note carries the
line, column, and snippet from the `.xml` file. Custom tags resolve at runtime,
and a crate that registers one needs `yororen-ui-xml` as a direct dependency
because the generated code names `::yororen_ui_xml`.

## Related

- [XML](XML) — how to use the macro, with a complete example
- [Components](Components) — the Rust API behind each tag
- [Getting-Started](Getting-Started) — the feature flag and crate setup
