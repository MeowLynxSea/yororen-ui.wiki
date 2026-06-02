# Demos

> **v0.3:** Demos now live inside the workspace at
> `crates/yororen-ui-demos/<name>/`. They are still separate
> `cargo run`-able crates (each has its own `Cargo.toml`); they just
> moved under the `crates/` directory and were reorganized into a
> `yororen-ui-demos` workspace member.

This document showcases the official yororen-ui demos, each focusing on different core features and use cases.

## Running Demos

All demos live under `crates/yororen-ui-demos/`. Run them with:

```bash
cd crates/yororen-ui-demos/<demo-name> && cargo run
```

The top-level `cargo run -p <demo-name>` works from the workspace root too.

## Demo Overview

| Demo | Description | Best For |
|------|-------------|----------|
| [Counter](#counter) | Minimal counter app | Learning basics |
| [TodoList](#todolist) | Todo app template | Building full apps |
| [FileBrowser](#file-browser) | File browser | Complex hierarchical data |
| [ToastNotification](#toast-notification) | Toast demo | User feedback |
| [PopoverPlacement](#popover-placement) | Popover anchoring demo | Anchor/placement tuning |
| [TreeExpanded](#tree-expanded) | Tree expand/collapse demo | Tree component features |

---

## Counter

**Path**: `crates/yororen-ui-demos/counter`

**Purpose**: A minimal counter application demonstrating the most fundamental yororen-ui concepts.

**Key Features**:
- Simple global state management (`gpui::Entity<T>`)
- Button click event handling (`on_click`)
- Reactive UI updates (`cx.notify()`)

**Best For**: Developers new to yororen-ui as their first learning example.

**Run**:

```bash
cd crates/yororen-ui-demos/counter && cargo run
```

---

## TodoList

**Path**: `crates/yororen-ui-demos/todolist`

**Purpose**: A todo list application template demonstrating standard patterns and best practices for building complete yororen-ui applications.

**Key Features**:
- Application bootstrap pattern
- Modular architecture (state, components, models)
- Global state management
- CRUD operations (create, read, update, delete todo items)

**Best For**: Developers building production applications, serving as a starter template.

**Run**:

```bash
cd crates/yororen-ui-demos/todolist && cargo run
```

---

## File Browser

**Path**: `crates/yororen-ui-demos/file_browser`

**Purpose**: A fully functional file browser demo showing how to render and interact with complex hierarchical data structures.

**Key Features**:
- **Directory tree** (`Tree` + `TreeItem`): Display file system hierarchy
- **Icons**: File and folder icon display
- **Empty state**: Friendly message when no content
- **Context menu**: Right-click menu for copy/paste operations

**Best For**: Scenarios requiring tree structures, file managers, or any hierarchical data display.

**Run**:

```bash
cd crates/yororen-ui-demos/file_browser && cargo run
```

---

## Toast Notification

**Path**: `crates/yororen-ui-demos/toast_notification`

**Purpose**: Demonstrates the Toast notification component with various styles and usage patterns.

**Key Features**:
- Multiple Toast types: Success, Warning, Error, Info, Neutral
- Notification queue management (`NotificationCenter`)
- Interactive notifications (with action buttons)
- Custom notification content
- Different dismissal strategies (auto-dismiss/manual)

**Best For**: Applications that need to provide immediate feedback to users.

**Run**:

```bash
cd crates/yororen-ui-demos/toast_notification && cargo run
```

---

## Popover Placement

**Path**: `crates/yororen-ui-demos/popover_placement`

**Purpose**: A small playground for `Popover` anchoring, offsets, and
`PopoverPlacement` options. Useful for visually comparing the
different placements when designing toolbars or menus.

**Run**:

```bash
cd crates/yororen-ui-demos/popover_placement && cargo run
```

---

## Tree Expanded

**Path**: `crates/yororen-ui-demos/tree_expanded`

**Purpose**: A focused demo of the `Tree` / `TreeItem` components with
expand/collapse, drag-and-drop, and selection.

**Run**:

```bash
cd crates/yororen-ui-demos/tree_expanded && cargo run
```

---

## Choosing a Demo

| Your Goal | Recommended Demo |
|-----------|-----------------|
| First time learning yororen-ui | Counter |
| Starting a new project | TodoList |
| Need tree/hierarchical data | File Browser |
| Need user feedback/notifications | Toast Notification |

---

## Learn More

- [Quick Start Guide](Guide-Quick-Start)
- [Recommended Practices](Guide-Recommended-Practices)
- [Components](Components)
