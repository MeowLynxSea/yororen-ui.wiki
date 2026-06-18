# Heading

A semantic heading (`h1` – `h6`).

```rust
use yororen_ui::headless::heading::{heading, HeadingLevel};

heading("page", HeadingLevel::H1, "Settings", cx).render(cx)
```

No builder methods — text and level are passed to the factory. `.render(cx)` returns `Stateful<Div>`. Typography from `tokens.typography.*`.

See also: [Label](Component-Label), [Text](Component-Text).