# Label

A single line of text with style flags.

```rust
use yororen_ui::headless::label::label;

label("email", "Email", cx).strong(true).render(cx)
```

## Props

| Method | Purpose |
| --- | --- |
| `muted(v)` | Secondary text color. |
| `strong(v)` | Bold weight. |
| `mono(v)` | Monospace font. |
| `ellipsis(v)` | Truncate with `…` on overflow. |
| `wrap()` | Allow wrapping onto multiple lines. |
| `max_lines(n)` | Cap to `n` lines when wrapping. |
| `inherit_color(v)` | Inherit parent text color instead of the renderer default. |

Text is set at construction. `.render(cx)` returns `Stateful<Div>`.

See also: [Text](Component-Text), [Heading](Component-Heading).