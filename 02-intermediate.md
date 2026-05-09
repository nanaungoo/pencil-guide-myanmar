# 🟡 Intermediate Level — .pen Files, Components & Design Workflow

---

## 1. .pen Files — Design File Format

### .pen File ဆိုတာဘာလဲ？

`.pen` files တွေက Pencil ရဲ့ design file format ဖြစ်ပါတယ်။

| Feature | ရှင်းလင်းချက် |
|---------|-------------|
| **JSON-based** | Structured, readable data format |
| **Version-control friendly** | Git နဲ့ code file လိုပဲ အလုပ်လုပ်ပါတယ် |
| **Portable** | Teams နဲ့ platforms အကြား share လုပ်နိုင်ပါတယ် |

### .pen File ဖန်တီးခြင်း

```bash
# IDE ထဲမှာ:
# .pen extension နဲ့ file အသစ်ဖန်တီးပါ
# ဥပမာ: dashboard.pen, components.pen

# Desktop app ထဲမှာ:
# File → New (Cmd/Ctrl + N)
```

### .pen File ဖွင့်ခြင်း

```bash
# .pen files ကို double-click လုပ်ပါ
# IDE ထဲမှာ file အဖြစ် open လုပ်ပါ
# Pencil က automatically activate ဖြစ်ပါတယ်
```

### Best Practices

```bash
# ✅ မကြာခဏ save လုပါ (auto-save မရှိသေးပါ)
# ✅ Git နဲ့ regularly commit လုပ်ပါ
# ✅ .pen files ကို project workspace ထဲမှာ code နဲ့ အတူတူ ထားပါ
# ✅ descriptive names သုံးပါ: dashboard.pen, components.pen
```

---

## 2. Design → Code Workflow

### Basic Code Export

```bash
# ၁။ Pencil မှာ design ဆွဲပါ
# ၂။ .pen file ကို project workspace ထဲမှာ save လုပ်ပါ
# ၃။ AI chat ဖွင့်ပါ (Cmd/Ctrl + K)
# ၄။ Code generate ခိုင်းပါ
```

### Example Prompts — Component Generation

```
"Create a React component for this button"
"Generate TypeScript types for this form"
"Export this card as a reusable component"
```

### Example Prompts — Full Pages

```
"Generate a Next.js page from this design"
"Create a landing page component with Tailwind CSS"
"Export this dashboard as a React component"
```

### Example Prompts — Specific Libraries

```
"Generate code using Shadcn UI components"
"Create this form using React Hook Form"
"Export using Lucide icons instead of Material Icons"
```

---

## 3. Code → Design Workflow

### Importing Existing Code

```bash
# ရှိနှင့်ပြီးသား code components တွေကို Pencil ထဲ ပြန်ထည့်နိုင်ပါတယ်
```

**Requirements:**
- .pen file ကို code နဲ့ အတူတူ workspace ထဲမှာ ထားပါ
- AI agent က files နှစ်ခုလုံးကို access လုပ်နိုင်ရပါမယ်

### Import Prompts

```
"Recreate the Button component from src/components/Button.tsx"
"Import the LoginForm from my codebase into this design"
"Add the Header component from src/layouts/Header.tsx"
```

### ဘာတွေ import ဖြစ်သလဲ？

- Component structure and hierarchy
- Layout and positioning
- Styling (colors, typography, spacing)

---

## 4. Two-Way Sync — Design ↔ Code

### အစွမ်းထက်ဆုံး Workflow

```bash
# ၁။ Code ကနေ စပါ — existing components တွေကို Pencil ထဲ import လုပ်ပါ
# ၂။ Design improvements လုပ်ပါ — Pencil မှာ visual changes ပြင်ပါ
# ၃။ Code update လုပ်ပါ — AI ကို changes ကို code ပြန် apply ခိုင်းပါ
# ၄။ Iterate လုပ်ပါ — လိုသလို ပြန်လုပ်ပါ
```

---

## 5. Variables & Design Tokens

### CSS Variables ↔ Pencil Variables

**CSS → Pencil Import:**

```
"Create Pencil variables from my globals.css"
"Import design tokens from src/styles/tokens.css"
```

**Pencil → CSS Export:**

```
"Update globals.css with these Pencil variables"
"Sync these design tokens to my CSS"
```

### File Organization

```
my-project/
├── src/
│   ├── components/
│   └── styles/
├── design.pen ← Design file
└── package.json
```

**အကျိုးကျေးဇူးများ:**
- AI agent က design နဲ့ code နှစ်ခုလုံး မြင်ရပါတယ်
- Version control က နှစ်ခုလုံးကို အတူတူ track လုပ်ပေးပါတယ်
- Sync လုပ်ရ လွယ်ကူပါတယ်

---

## 6. Components & Instances

### Reusable Components

Object တစ်ခုကို `reusable: true` နဲ့ mark လုပ်ရင် reusable component ဖြစ်သွားပါတယ်။

```json
{
  "id": "my-button",
  "type": "frame",
  "reusable": true,
  "cornerRadius": 8,
  "fill": "#3b82f6",
  "children": [
    {
      "id": "label",
      "type": "text",
      "content": "Click Me",
      "fill": "#FFFFFF"
    }
  ]
}
```

### Instances — Component ကို ပြန်သုံးခြင်း

`ref` type ကို သုံးပြီး component ရဲ့ instance ဖန်တီးနိုင်ပါတယ်။

```json
{
  "id": "submit-btn",
  "type": "ref",
  "ref": "my-button"
}
```

### Overrides — Instance Properties ပြင်ဆင်ခြင်း

Instance တစ်ခုချင်းစီကို သီးခြားပြင်ဆင်နိုင်ပါတယ်။

```json
{
  "id": "cancel-btn",
  "type": "ref",
  "ref": "my-button",
  "fill": "#ef4444"
}
```

---

## 7. Icon Libraries

### Built-in Icon Libraries

Pencil မှာ built-in icon libraries တွေ ပါဝင်ပါတယ်:

- **Material Symbols** (Outlined, Rounded, Sharp)
- **Lucide Icons**
- **Feather**
- **Phosphor**

### Custom SVG Icons

```bash
# Custom SVG icons တွေကို individual images အဖြစ် import လုပ်နိုင်ပါတယ်
```

### Code Generation — Icon Library Specification

```
"Generate this design using Lucide icons"
"Replace Material Icons with Heroicons in the code"
```

---

## 8. Popular Stacks & Libraries

Pencil က framework-specific မဟုတ်ပါ။ ဘယ် stack အတွက်မဆို code generate ခိုင်းနိုင်ပါတယ်။

### Frameworks

- React (JavaScript / TypeScript)
- Next.js
- Vue
- Svelte
- Plain HTML/CSS

### Styling

- Tailwind CSS
- CSS Modules
- Styled Components
- Plain CSS

### Component Libraries

- shadcn/ui
- Radix UI
- Chakra UI
- Material UI

### Stack Specification Prompts

```
"Generate Next.js 14 code with Tailwind CSS"
"Create a Vue component using TypeScript"
"Use shadcn/ui components for this layout"
```

---

## 9. Intermediate Workflow Patterns

### Pattern 1: Design System Creation

```bash
# ၁။ components.pen ဖန်တီးပါ
# ၂။ Button, Input, Card စတဲ့ base components ဆွဲပါ
# ၃။ Variables သတ်မှတ်ပါ (colors, spacing, typography)
# ၄။ AI ကို code generate ခိုင်းပါ
# ၅။ CSS variables နဲ့ sync လုပ်ပါ
```

### Pattern 2: Page Design → Implementation

```bash
# ၁။ landing.pen ထဲမှာ page layout ဆွဲပါ
# ၂။ Sections တွေ ခွဲပါ (hero, features, pricing, footer)
# ၃။ AI ကို "Generate a Next.js page from this design" ခိုင်းပါ
# ၄။ Generated code ကို refine လုပ်ပါ
# ၅။ Git commit လုပ်ပါ
```

### Pattern 3: Component Import → Enhancement

```bash
# ၁။ ရှိနှင့်ပြီးသား component ကို Pencil ထဲ import လုပ်ပါ
# ၂။ Visual improvements လုပ်ပါ
# ၃။ AI ကို changes ကို code ပြန် apply ခိုင်းပါ
# ၄။ Code review လုပ်ပါ
```

---

## 10. လေ့ကျင့်ခန်း (Practice)

### Exercise 1: .pen File Basics

```bash
# ၁။ "components.pen" ဖန်တီးပါ
# ၂။ Button component ဆွဲပါ (blue background, white text)
# ၃။ Button ကို reusable component အဖြစ် mark လုပ်ပါ
# ၄။ Instance ၃ ခု ဖန်တီးပြီး အရောင်တွေ ပြောင်းကြည့်ပါ
# ၅။ Save လုပ်ပြီး Git commit လုပ်ပါ
```

### Exercise 2: Design → Code

```bash
# ၁။ "dashboard.pen" ထဲမှာ simple dashboard layout ဆွဲပါ
# ၂။ Sidebar + main content area
# ၃။ Cmd/Ctrl + K နဲ့ AI chat ဖွင့်ပါ
# ၄။ "Generate a React component with Tailwind CSS" ခိုင်းပါ
# ၅။ Generated code ကို ကြည့်ပြီး refine လုပ်ပါ
```

### Exercise 3: Code → Design

```bash
# ၁။ ရှိနှင့်ပြီးသား React component ကို ရွေးပါ
# ၂။ Pencil ထဲမှာ import ခိုင်းပါ
# ၃။ Visual changes လုပ်ပါ
# ၄။ Changes ကို code ပြန် sync လုပ်ပါ
```

---

[← Beginner Level](01-beginner.md) | [Advanced Level →](03-advanced.md)
