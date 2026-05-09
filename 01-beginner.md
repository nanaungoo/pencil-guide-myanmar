# 🟢 Beginner Level — Pencil အခြေခံများ

---

## 1. Pencil ဆိုတာဘာလဲ？

**Pencil** ဆိုတာ development environment ထဲမှာ တိုက်ရိုက် ထည့်သွင်းအသုံးပြုနိုင်တဲ့ **vector design tool** ဖြစ်ပါတယ်။ ရိုးရာ design tools တွေလို separate application သို့မဟုတ် browser tab ထဲမှာ မဟုတ်ဘဲ code နဲ့ အတူတူ အလုပ်လုပ်ပါတယ်။

### Pencil ရဲ့ အဓိက တန်ဖိုး

```
❌ ရိုးရာ workflow:
   Figma မှာ design → export → code ထဲထည့် → update ဖြစ်ရင် ပြန်လုပ်

✅ Pencil workflow:
   IDE ထဲမှာ design → AI က code generate ပေး → sync ဖြစ်နေ
```

### Pencil က ဘာတွေ လုပ်ပေးနိုင်သလဲ？

- **Design** — UI components, screens, layouts ဒီဇိုင်းဆွဲခြင်း
- **Code Generate** — design ကနေ React, Vue, HTML code ထုတ်ပေးခြင်း
- **Code Import** — ရှိနှင့်ပြီးသား code ကို design ထဲ ပြန်ထည့်ခြင်း
- **Design System** — reusable components, variables, themes စီမံခြင်း
- **AI Assistant** — Claude Code, Codex နဲ့ design ပြင်ဆင်ခြင်း

---

## 2. Installation

### Option A: VS Code Extension

```bash
# ၁။ VS Code ဖွင့်ပါ
# ၂။ Extensions သွားပါ (Cmd/Ctrl + Shift + X)
# ၃။ "Pencil" ရှာပါ
# ၄။ Install နှိပ်ပါ
```

### Option B: Cursor Extension

```bash
# ၁။ Cursor ဖွင့်ပါ
# ၂။ Extensions သွားပါ
# ၃။ "Pencil" ရှာပါ
# ၄။ Install နှိပ်ပါ
```

### Option C: Desktop Application

**macOS:**
```bash
# .dmg file ကို download လုပ်ပါ
# Applications folder ထဲ ထည့်ပါ
# Launch လုပ်ပါ
# macOS security warning ပေါ်ရင်: right-click → Open
```

**Linux:**
```bash
# .deb package
sudo dpkg -i pencil-*.deb

# .AppImage
chmod +x pencil-*.AppImage
./pencil-*.AppImage
```

**Windows:**
- Desktop app မရရှိနိုင်သေးပါ
- VS Code (သို့) Cursor extension ကို သုံးပါ

---

## 3. Installation Verification

### Extension စစ်ဆေးခြင်း

```bash
# ၁။ .pen file အသစ်ဖန်တီးပါ (ဥပမာ: test.pen)
# ၂။ File ကို open လုပ်ပါ
# ၃။ Editor ရဲ့ top-right corner မှာ Pencil icon ပေါ်မပေါ် ကြည့်ပါ
```

Icon မပေါ်ရင်:
```bash
# Command Palette ဖွင့်ပါ (Cmd/Ctrl + Shift + P)
# "Pencil" ရှာပြီး commands တွေ ကြည့်ပါ
# Extensions panel မှာ extension enable ဖြစ်မဖြစ် စစ်ပါ
```

---

## 4. Claude Code Setup (AI Features)

Pencil ရဲ့ AI features တွေကို သုံးဖို့ **Claude Code** လိုအပ်ပါတယ်။

### Claude Code Install

```bash
# npm နဲ့ install
npm install -g @anthropic-ai/claude-code-cli

# ဒါမှမဟုတ် official installer
curl https://claude.ai/cli/install.sh | sh
```

### Claude Code Authentication

```bash
# Claude Code login
claude

# Browser authentication flow လိုက်ပါ
# Anthropic account နဲ့ login ဝင်ပါ
```

### Verification

```bash
# login status စစ်ပါ
claude --version
```

---

## 5. Pencil Activation

### First-Time Activation

```bash
# ၁။ Pencil ကို ပထမဆုံးဖွင့်တဲ့အခါ activation prompt ပေါ်ပါတယ်
# ၂။ Email ထည့်ပါ
# ၃။ Email ထဲက activation code ကို ယူပါ
# ၄။ Code ထည့်ပြီး activation ပြီးပါပြီ
```

> ⚠️ **မှတ်ချက်:** Activation email မပေါ်ရင် spam/junk folder ကို စစ်ပါ။

---

## 6. MCP Server — AI ချိတ်ဆက်မှု

### MCP ဆိုတာဘာလဲ？

**MCP (Model Context Protocol)** ဆိုတာ AI assistants တွေကို design files တွေနဲ့ interact လုပ်ခွင့်ပေးတဲ့ protocol ဖြစ်ပါတယ်။

```
AI Assistant ←→ MCP Protocol ←→ Pencil MCP Server ←→ .pen files
                                  (local machine)
```

### MCP Server Verification

**Cursor မှာ:**
```bash
# Settings → Tools & MCP
# Pencil MCP server list ထဲမှာ ပေါ်မပေါ် ကြည့်ပါ
```

**VS Code မှာ:**
```bash
# MCP configuration ကို စစ်ပါ
```

---

## 7. ပထမဆုံး Design ဖန်တီးခြင်း

### Welcome File ဖွင့်ခြင်း

```bash
# Canvas ပေါ်မှာ right-click လုပ်ပါ
# "Open Welcome File" ကို ရွေးပါ
```

### .pen File အသစ်ဖန်တီးခြင်း

```bash
# IDE ထဲမှာ:
# File → New File
# "design.pen" လို့ နာမည်ပေးပါ

# Desktop app ထဲမှာ:
# File → New (Cmd/Ctrl + N)
```

### ပထမဆုံး Element ထည့်ခြင်း

```bash
# .pen file ကို open လုပ်ပါ
# Canvas ပေါ်မှာ shapes, text တွေ ဆွဲပါ
# Elements တွေကို drag & drop နဲ့ ရွှေ့ပါ
```

---

## 8. Basic Navigation

### Canvas Navigation

| Action | Shortcut |
|--------|----------|
| Pan | Middle mouse button / Space + drag |
| Zoom | Scroll wheel / Pinch |
| Select element | Click |
| Direct select (deepest element) | Cmd/Ctrl + Click |
| Select parent | Shift + Enter |

### Selection Colors

| Color | အဓိပ္ပာယ် |
|-------|---------|
| 🔵 Blue | Regular element |
| 🟣 Purple/Magenta | Reusable component/symbol |

---

## 9. Saving နှင့် Version Control

### Saving

```bash
# Cmd/Ctrl + S နဲ့ save လုပ်ပါ
# ⚠️ Auto-save မရှိသေးပါ — မကြာခဏ save လုပ်ပါ!
```

### Git Version Control

```bash
# .pen files ကို code နဲ့ အတူတူ commit လုပ်ပါ
git add design.pen
git commit -m "Add landing page design"
```

> 💡 **အကြံပြုချက်:** .pen files ကို project workspace ထဲမှာ code နဲ့ အတူတူ ထားပါ။ AI agent က design နဲ့ code နှစ်ခုလုံးကို မြင်ရပါလိမ့်မယ်။

---

## 10. အခြေခံ Workflow

### New Feature Workflow

```bash
# ၁။ Pencil မှာ design ဆွဲပါ
# ၂။ AI က code generate ပေးပါ (Cmd/Ctrl + K)
# ၃။ Code ကို refine လုပ်ပါ
# ၄။ Design ကို update လုပ်ပါ (လိုရင်)
# ၅။ Git commit လုပ်ပါ
```

### Existing Feature Update Workflow

```bash
# ၁။ Code component ကို Pencil ထဲ import လုပ်ပါ
# ၂။ Design ပြင်ဆင်ပါ
# ၃။ Changes ကို code ပြန် sync လုပ်ပါ
# ၄။ Git commit လုပ်ပါ
```

---

## 11. လေ့ကျင့်ခန်း (Practice)

### Exercise 1: Installation Verification

```bash
# ၁။ VS Code (သို့) Cursor ထဲမှာ Pencil extension install လုပ်ပါ
# ၂။ "my-first.pen" file ဖန်တီးပါ
# ၃။ File ကို open လုပ်ပါ
# ၄။ Pencil icon ပေါ်မပေါ် စစ်ပါ
# ၅။ Canvas ပေါ်မှာ rectangle တစ်ခု ဆွဲပါ
# ၆။ Cmd/Ctrl + S နဲ့ save လုပ်ပါ
```

### Exercise 2: Claude Code Connection

```bash
# ၁။ Terminal ထဲမှာ "claude" run ပါ
# ၂။ Browser authentication ပြီးအောင် လုပ်ပါ
# ၃။ "claude --version" run ပြီး စစ်ပါ
# ၄။ Pencil ထဲမှာ Cmd/Ctrl + K နှိပ်ပြီး AI prompt panel ပေါ်မပေါ် ကြည့်ပါ
```

---

[← README](README.md) | [Intermediate Level →](02-intermediate.md)
