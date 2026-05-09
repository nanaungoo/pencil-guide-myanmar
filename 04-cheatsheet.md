# 📋 Pencil Cheat Sheet — အမြန်ကြည့်ရန်

---

## Keyboard Shortcuts

| Action | macOS | Windows/Linux |
|--------|-------|---------------|
| AI Prompt Panel | `Cmd + K` | `Ctrl + K` |
| Save | `Cmd + S` | `Ctrl + S` |
| New File | `Cmd + N` | `Ctrl + N` |
| Direct Select (deepest) | `Cmd + Click` | `Ctrl + Click` |
| Select Parent | `Shift + Enter` | `Shift + Enter` |
| Select Parent (alt) | `Cmd + Enter` | `Ctrl + Enter` |
| Convert to Component | `Cmd + Option + K` | `Ctrl + Alt + K` |
| Command Palette | `Cmd + Shift + P` | `Ctrl + Shift + P` |

---

## MCP Tools Reference

### Design Tools

| Tool | အသုံးပြုပုံ |
|------|-------------|
| `batch_design` | Create, modify, insert, copy, update, replace, move, delete elements |
| `batch_get` | Read components, search elements, inspect structure |

### Analysis Tools

| Tool | အသုံးပြုပုံ |
|------|-------------|
| `get_screenshot` | Render previews, verify visual output |
| `snapshot_layout` | Analyze layout, detect overlaps |
| `get_editor_state` | Current context, selection info |

### Variables Tools

| Tool | အသုံးပြုပုံ |
|------|-------------|
| `get_variables` | Read design tokens |
| `set_variables` | Update theme values |

---

## AI Prompt Templates

### Design Creation

```
"Create a [component type] with [properties]"
"Design a [page type] with [sections]"
"Add a [element] to this [location]"
```

### Code Generation

```
"Generate a [framework] component for this design"
"Create [library] code from this layout"
"Export this as a reusable [framework] component"
```

### Code Import

```
"Recreate [component] from [file path]"
"Import [component name] from my codebase"
"Add the [component] from [file path]"
```

### Design System

```
"Create Pencil variables from my [CSS file]"
"Sync these design tokens to my CSS"
"Ensure all [elements] use [variable]"
```

### Modifications

```
"Change all [element] to [property]"
"Make the [element] [adjective]"
"Add [property] between [elements]"
```

---

## .pen File Structure Quick Reference

```json
{
  "version": "2.10",
  "variables": { "color.name": { "type": "color", "value": "#hex" } },
  "themes": { "axis": ["value1", "value2"] },
  "imports": { "alias": "./path/to/file.pen" },
  "children": [ { "id": "unique", "type": "frame", ... } ]
}
```

---

## Object Types

| Type | ရှင်းလင်းချက် |
|------|-------------|
| `rectangle` | Rectangle shape |
| `ellipse` | Ellipse/circle |
| `line` | Line |
| `polygon` | Regular polygon |
| `path` | SVG path |
| `text` | Text element |
| `frame` | Container with layout |
| `group` | Group (no layout) |
| `ref` | Component instance |
| `icon_font` | Icon from font |
| `note` | Note/comment |
| `prompt` | AI prompt |

---

## Fill Types

| Type | ဥပမာ |
|------|------|
| Color | `"#FF0000"` |
| Gradient | `{ "type": "gradient", "gradientType": "linear", "colors": [...] }` |
| Image | `{ "type": "image", "url": "./img.png" }` |
| Mesh Gradient | `{ "type": "mesh_gradient", "columns": 3, "rows": 3 }` |

---

## Layout Properties

| Property | Values |
|----------|--------|
| `layout` | `none`, `vertical`, `horizontal` |
| `gap` | number |
| `padding` | number / [h,v] / [t,r,b,l] |
| `justifyContent` | `start`, `center`, `end`, `space_between`, `space_around` |
| `alignItems` | `start`, `center`, `end` |

---

## Sizing Behaviors

| Value | အဓိပ္ပာယ် |
|-------|---------|
| `fit_content` | Children size အတိုင်း |
| `fill_container` | Parent size အတိုင်း |
| `fit_content(100)` | Fallback 100 |

---

## Selection Colors

| Color | အဓိပ္ပာယ် |
|-------|---------|
| 🔵 Blue | Regular element |
| 🟣 Purple | Reusable component |

---

## Supported AI Assistants

- Claude Code (CLI & IDE)
- Claude Desktop
- Cursor
- Windsurf IDE (Codeium)
- Codex CLI (OpenAI)
- Antigravity IDE
- OpenCode CLI

---

## Built-in Icon Libraries

- Material Symbols (Outlined, Rounded, Sharp)
- Lucide Icons
- Feather
- Phosphor

---

## Variable Syntax

```
$variable-name     → Reference a variable
color.primary      → Variable naming convention
{ "mode": "dark" } → Theme application
```

---

## Common Error → Solution

| Error | Solution |
|-------|---------|
| "Claude Code not connected" | Run `claude` CLI |
| "Invalid API key" | Clear env vars, re-auth |
| "Process exited with code 1" | Check Claude Code config |
| "Need Cursor Pro" | Check Cursor subscription |
| "Invite not found" | Reinstall extension |
| "Can't access folder" | Update permissions |

---

[← Advanced Level](03-advanced.md) | [Troubleshooting →](05-troubleshooting.md)
