# 🔴 Advanced Level — .pen Format Internals, Theming & AI Integration

---

## 1. .pen Format Deep Dive

### Document Structure

`.pen` files ကို JSON format နဲ့ ရေးထားပါတယ်။ HTML သို့မဟုတ် SVG လို object tree structure ဖြစ်ပါတယ်။

```json
{
  "version": "2.10",
  "variables": { ... },
  "themes": { ... },
  "imports": { ... },
  "children": [
    {
      "id": "my-element",
      "type": "rectangle",
      "x": 0,
      "y": 0,
      "width": 100,
      "height": 100,
      "fill": "#FF0000"
    }
  ]
}
```

### Object Properties

| Property | အဓိပ္ပာယ် |
|----------|---------|
| `id` | Unique identifier (`/` character မပါရ) |
| `type` | Object type (rectangle, frame, text, ref, etc.) |
| `x`, `y` | Position (top-left corner) |
| `width`, `height` | Size |
| `fill` | Fill color/gradient/image |
| `stroke` | Border/outline |
| `effect` | Effects (blur, shadow) |

---

## 2. Layout System

### Flexbox Layout

Parent objects တွေက flexbox-style layout system ကို သုံးနိုင်ပါတယ်။

```json
{
  "id": "container",
  "type": "frame",
  "layout": "vertical",
  "gap": 16,
  "padding": [24, 32],
  "justifyContent": "center",
  "alignItems": "start",
  "children": [ ... ]
}
```

### Layout Properties

| Property | Values | အဓိပ္ပာယ် |
|----------|--------|---------|
| `layout` | `none`, `vertical`, `horizontal` | Flex direction |
| `gap` | number | Children ကြား gap |
| `padding` | number / [h, v] / [t, r, b, l] | Inside padding |
| `justifyContent` | `start`, `center`, `end`, `space_between`, `space_around` | Main axis alignment |
| `alignItems` | `start`, `center`, `end` | Cross axis alignment |

### Sizing Behavior

```json
{
  "width": "fit_content",
  "height": "fill_container"
}
```

| Value | အဓိပ္ပာယ် |
|-------|---------|
| `fit_content` | Children ရဲ့ combined size အတိုင်း |
| `fill_container` | Parent ရဲ့ size အတိုင်း |
| `fit_content(100)` | Children မရှိရင် 100 fallback |

---

## 3. Graphics System

### Fill Types

```json
// Solid color
"fill": "#FF0000"

// Gradient
"fill": {
  "type": "gradient",
  "gradientType": "linear",
  "colors": [
    { "color": "#FF0000", "position": 0 },
    { "color": "#0000FF", "position": 1 }
  ]
}

// Image
"fill": {
  "type": "image",
  "url": "./image.png",
  "mode": "fill"
}

// Mesh gradient
"fill": {
  "type": "mesh_gradient",
  "columns": 3,
  "rows": 3,
  "colors": ["#FF0000", "#00FF00", "#0000FF", ...]
}
```

### Multiple Fills

```json
"fill": [
  { "type": "color", "color": "#FF0000" },
  { "type": "image", "url": "./pattern.png", "opacity": 0.3 }
]
```

### Stroke

```json
"stroke": {
  "align": "inside",
  "thickness": 2,
  "fill": "#000000",
  "join": "round",
  "cap": "round",
  "dashPattern": [5, 3]
}
```

### Effects

```json
"effect": [
  { "type": "shadow", "shadowType": "outer", "offset": { "x": 0, "y": 4 }, "blur": 8, "color": "#00000033" },
  { "type": "blur", "radius": 4 }
]
```

---

## 4. Advanced Components

### Nested Component Instances

Component တွေက instance တွေထဲမှာ ထပ်ထည့်နိုင်ပါတယ်။

```json
{
  "id": "alert-dialog",
  "type": "frame",
  "reusable": true,
  "children": [
    {
      "id": "message",
      "type": "text",
      "content": "Are you sure?"
    },
    {
      "id": "ok-button",
      "type": "ref",
      "ref": "round-button",
      "descendants": {
        "label": { "text": "OK" }
      }
    },
    {
      "id": "cancel-button",
      "type": "ref",
      "ref": "round-button",
      "descendants": {
        "label": { "text": "Cancel" }
      }
    }
  ]
}
```

### Descendants Customization

Nested instance ရဲ့ children တွေကို customize လုပ်နိုင်ပါတယ်။ Slash (`/`) prefix သုံးပါ။

```json
{
  "id": "save-dialog",
  "type": "ref",
  "ref": "alert-dialog",
  "descendants": {
    "message": { "content": "Save changes before closing?" },
    "ok-button/label": { "content": "Save" },
    "cancel-button/label": { "content": "Discard", "fill": "#FF0000" }
  }
}
```

### Object Replacement

Instance ထဲက object တစ်ခုလုံးကို အသစ်နဲ့ အစားထိုးနိုင်ပါတယ်။

```json
{
  "id": "icon-button",
  "type": "ref",
  "ref": "round-button",
  "descendants": {
    "label": {
      "id": "icon",
      "type": "icon_font",
      "iconFontFamily": "lucide",
      "icon": "check"
    }
  }
}
```

### Children Replacement

Container-style components အတွက် children တွေကို အစားထိုးနိုင်ပါတယ်။

```json
{
  "id": "menu-sidebar",
  "type": "ref",
  "ref": "sidebar",
  "descendants": {
    "content": {
      "children": [
        {
          "id": "home-btn",
          "type": "ref",
          "ref": "round-button",
          "descendants": { "label": { "text": "Home" } }
        },
        {
          "id": "settings-btn",
          "type": "ref",
          "ref": "round-button",
          "descendants": { "label": { "text": "Settings" } }
        }
      ]
    }
  }
}
```

---

## 5. Slots

### Slot ဆိုတာဘာလဲ？

Component ထဲက frame တစ်ခုကို `slot` property နဲ့ mark လုပ်ရင် instance တွေမှာ children ထည့်နိုင်ပါတယ်။

```json
{
  "id": "sidebar",
  "type": "frame",
  "reusable": true,
  "children": [
    { "id": "header", "type": "frame", "fill": "#FF0000" },
    {
      "id": "content",
      "type": "frame",
      "fill": "#00FF00",
      "slot": ["round-button", "icon-button"]
    },
    { "id": "footer", "type": "frame", "fill": "#0000FF" }
  ]
}
```

Pencil က slot တွေကို special effect နဲ့ ပြပေးပြီး suggested components တွေကို single click နဲ့ insert လုပ်နိုင်ပါတယ်။

---

## 6. Variables & Theming

### Document Variables

Colors, numbers, strings တွေကို document-wide variables အဖြစ် သတ်မှတ်နိုင်ပါတယ်။

```json
{
  "variables": {
    "color.primary": { "type": "color", "value": "#3b82f6" },
    "color.background": { "type": "color", "value": "#FFFFFF" },
    "color.text": { "type": "color", "value": "#333333" },
    "spacing.md": { "type": "number", "value": 16 },
    "radius.lg": { "type": "number", "value": 12 },
    "font.title": { "type": "string", "value": "Inter" }
  }
}
```

### Variable Usage

Variable ကို `$` prefix နဲ့ reference လုပ်ပါ။

```json
{
  "id": "my-element",
  "fill": "$color.primary",
  "cornerRadius": "$radius.lg"
}
```

### Theming System

Variables တွေကို theme configuration အလိုက် values အမျိုးမျိုး သတ်မှတ်နိုင်ပါတယ်။

```json
{
  "variables": {
    "color.background": {
      "type": "color",
      "value": [
        { "value": "#FFFFFF", "theme": { "mode": "light" } },
        { "value": "#000000", "theme": { "mode": "dark" } }
      ]
    },
    "color.text": {
      "type": "color",
      "value": [
        { "value": "#333333", "theme": { "mode": "light" } },
        { "value": "#AAAAAA", "theme": { "mode": "dark" } }
      ]
    }
  },
  "themes": {
    "mode": ["light", "dark"],
    "spacing": ["regular", "condensed"]
  }
}
```

### Theme Application

Object တစ်ခုပေါ်မှာ `theme` property နဲ့ theme သတ်မှတ်နိုင်ပါတယ်။

```json
{
  "id": "dark-section",
  "type": "frame",
  "theme": { "mode": "dark" },
  "fill": "$color.background",
  "children": [
    {
      "id": "title",
      "type": "text",
      "fill": "$color.text",
      "content": "Dark Mode"
    }
  ]
}
```

---

## 7. Object Types Reference

| Type | အဓိပ္ပာယ် |
|------|---------|
| `rectangle` | Rectangle shape |
| `ellipse` | Ellipse/circle shape |
| `line` | Line |
| `polygon` | Regular polygon |
| `path` | SVG path |
| `text` | Text element |
| `frame` | Container (rectangle + children + layout) |
| `group` | Group of elements |
| `ref` | Component instance |
| `icon_font` | Icon from icon font |
| `note` | Note/comment |
| `prompt` | AI prompt |
| `context` | Context information |

---

## 8. Advanced AI Integration

### MCP Tools

AI က Pencil နဲ့ MCP tools တွေသုံးပြီး interact လုပ်ပါတယ်။

| Tool | အသုံးပြုပုံ |
|------|-------------|
| `batch_design` | Elements create, modify, insert, copy, update, replace, move, delete |
| `batch_get` | Read design components, search elements, inspect structure |
| `get_screenshot` | Render previews, verify output, compare before/after |
| `snapshot_layout` | Analyze layout, detect positioning issues, find overlaps |
| `get_editor_state` | Current context, selection info, active file |
| `get_variables` / `set_variables` | Read/update design tokens, sync with CSS |

### Advanced Prompting

**Design System Enforcement:**
```
"Ensure all buttons use the primary color variable"
"Update all headings to use the typography scale"
"Apply 8px spacing grid to all elements"
```

**Batch Operations:**
```
"Create 5 variations of this button component"
"Generate a complete form with all input types"
"Design an entire landing page with hero, features, pricing, and footer"
```

**Codebase Analysis:**
```
"Recreate all components from src/components in Pencil"
"Import the design system from our Tailwind config"
"Analyze the codebase and create matching designs"
```

---

## 9. Advanced Workflow Patterns

### Pattern 1: Design System Pipeline

```bash
# ၁။ tokens.pen — design variables သတ်မှတ်ပါ
# ၂။ components.pen — reusable components ဆွဲပါ
# ၃။ pages.pen — pages တွေ ဒီဇိုင်းဆွဲပါ
# ၄။ AI ကို code generate ခိုင်းပါ
# ၅။ CSS variables sync လုပ်ပါ
# ၆။ Git commit လုပ်ပါ
```

### Pattern 2: Multi-theme Design

```bash
# ၁။ Variables တွေကို light/dark theme values သတ်မှတ်ပါ
# ၂။ themes config ထဲမှာ theme axes သတ်မှတ်ပါ
# ၃။ Objects တွေပေါ်မှာ theme သတ်မှတ်ပါ
# ၄။ AI ကို CSS variables + theme support generate ခိုင်းပါ
```

### Pattern 3: Component Library Export

```bash
# ၁။ components.pen ထဲမှာ component library ဆွဲပါ
# ၂။ AI ကို "Generate a Storybook setup from these components" ခိုင်းပါ
# ၃။ Generated code ကို refine လုပ်ပါ
# ၄။ npm package အဖြစ် publish လုပ်ပါ
```

---

## 10. လေ့ကျင့်ခန်း (Practice)

### Exercise 1: Theming System

```bash
# ၁။ "theme-demo.pen" ဖန်တီးပါ
# ၂။ color.primary, color.background, color.text variables သတ်မှတ်ပါ
# ၃။ Light theme နဲ့ dark theme values ထည့်ပါ
# ၄။ Frame ၂ ခုဖန်တီးပြီး theme အမျိုးမျိုး apply လုပ်ပါ
# ၅။ AI ကို CSS variables generate ခိုင်းပါ
```

### Exercise 2: Component System

```bash
# ၁။ "design-system.pen" ဖန်တီးပါ
# ၂။ Button component (variants: primary, secondary, danger) ဆွဲပါ
# ၃။ Card component (slots: header, content, footer) ဆွဲပါ
# ၄။ Dialog component (nested buttons) ဆွဲပါ
# ၅။ AI ကို React component library generate ခိုင်းပါ
```

### Exercise 3: Full Design → Code Pipeline

```bash
# ၁။ "app.pen" ထဲမှာ complete app design ဆွဲပါ
# ၂။ Navigation, pages, components အားလုံး ထည့်ပါ
# ၃။ AI ကို "Generate a Next.js app with Tailwind CSS" ခိုင်းပါ
# ၄။ Generated code ကို review လုပ်ပြီး refine လုပ်ပါ
# ၅။ Git commit လုပ်ပါ
```

---

[← Intermediate Level](02-intermediate.md) | [Cheat Sheet →](04-cheatsheet.md)
