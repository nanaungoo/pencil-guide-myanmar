# 🔧 Troubleshooting Guide — ပြဿနာဖြေရှင်းနည်းများ

---

## 1. Installation & Setup

### Extension installed but doesn't connect

**လက္ခဏာများ:**
- Pencil extension install ထားပေမယ့် အလုပ်မလုပ်
- Editor ထဲမှာ Pencil icon မပေါ်
- .pen files ဖွင်လို့ မရ

**ဖြေရှင်းနည်းများ:**
```bash
# ၁။ Claude Code login ဖြစ်မဖြစ် စစ်ပါ
claude

# ၂။ Activation ပြီးမပြီး စစ်ပါ (email code ထည့်ပါ)

# ၃။ MCP server connection စစ်ပါ
# Cursor: Settings → Tools & MCP

# ၄။ .pen file ဖန်တီးပြီး open လုပ်ကြည့်ပါ

# ၅။ IDE restart လုပ်ပါ

# ၆။ Extension reinstall လုပ်ပါ
```

### Pencil Icon မပေါ်ခြင်း

```bash
# ၁။ .pen file ဖန်တီးပါ (ဥပမာ: test.pen)
# ၂။ File ကို open လုပ်ပါ
# ၃။ Extensions panel မှာ extension version စစ်ပါ
# ၄။ Command Palette (Cmd/Ctrl + Shift + P) ထဲမှာ "Pencil" ရှာပါ
# ၅။ Extension enable ဖြစ်မဖြစ် စစ်ပါ
```

---

## 2. Authentication & Activation

### Activation Email မပေါ်ခြင်း

```bash
# ၁။ Spam/junk folder စစ်ပါ
# ၂။ မိနစ်အနည်းငယ် စောင့်ပါ
# ၃။ Email address အသစ်နဲ့ ကြိုးစားပါ
# ၄။ Extension reinstall လုပ်ပါ
```

### "Invite for your email address was not found"

```bash
# ၁။ Cursor/VS Code extension reinstall လုပ်ပါ
# ၂။ Activation ထပ်ကြိုးစားပါ
# ၃။ Support ကို ဆက်သွယ်ပါ
```

### Repeatedly Prompted for Activation

```bash
# ၁။ IDE restart လုပ်ပါ
# ၂။ Activation ထပ်ပြီးပြီးအောင် လုပ်ပါ
# ၃။ Extension reinstall လုပ်ပါ
```

### Claude Code Connection Issues

**"Claude Code isn't connected / not logged in":**
```bash
# ၁။ Project directory ထဲမှာ terminal ဖွင့်ပါ
# ၂။ claude run ပြီး authenticate လုပ်ပါ
# ၃။ Pencil ထဲ ပြန်သွားပါ
# ၄။ .pen file ဖွင့်/ပြင်ကြည့်ပါ
```

**"Invalid API key" or "Please run /login":**
```bash
# အကြောင်းရင်းများ:
# - Authentication incomplete
# - Auth methods conflict (CLI + env variables + custom providers)
# - Credentials expired

# ဖြေရှင်းနည်း:
# ၁။ claude CLI run ပြီး authenticate လုပ်ပါ
# ၂။ Conflicts စစ်ပါ:
#    - ANTHROPIC_API_KEY env variables ဖျက်ပါ (CLI auth သုံးရင်)
#    - Custom provider configs ရှင်းပါ
# ၃။ Clean login session နဲ့ ကြိုးစားပါ
# ၄။ Authenticate ပြီးနောက် IDE restart လုပ်ပါ
```

**Claude CLI works but Pencil says not logged in:**
```bash
# ၁။ Third-party/custom providers conflict မရှိအောင် စစ်ပါ
# ၂။ Clean Claude Code session နဲ့ ကြိုးစားပါ
# ၃။ IDE restart လုပ်ပါ
# ၄။ Environment variable conflicts စစ်ပါ
```

---

## 3. IDE-Specific Issues

### Cursor

**Prompt editor/prompt box မပေါ်ခြင်း:**
```bash
# ၁။ Activation/login status စစ်ပါ
# ၂။ Cursor restart လုပ်ပါ
# ၃။ Settings ထဲမှာ MCP connection စစ်ပါ
# ၄။ Extension reinstall လုပ်ပါ
```

**"You need Cursor Pro" message:**
```bash
# - Cursor Pro subscription လိုအပ်နိုင်ပါတယ်
# - Cursor ရဲ့ current plan restrictions စစ်ပါ
# - Basic features တွေကို Pro မပါဘဲ ကြိုးစားကြည့်ပါ
```

### VS Code

**Extension မ activate ဖြစ်ခြင်း:**
```bash
# ၁။ .pen file open ထားမထား စစ်ပါ
# ၂။ Extension enable ဖြစ်မဖြစ် စစ်ပါ
# ၃။ Developer Tools Console မှာ errors ကြည့်ပါ
# ၄။ Reinstall လုပ်ပါ
```

---

## 4. Canvas & Interface

### Nested Elements Navigation

```bash
# Keyboard shortcuts သုံးပါ:
# Cmd/Ctrl + Click     → Direct select (deepest element)
# Shift + Enter        → Select parent
# Cmd/Ctrl + Enter     → Select parent (alternate)

# ဒါမှမဟုတ် layers panel သုံးပါ:
# Full hierarchy ပြပေးပါတယ်
# Click နဲ့ elements ရွေးနိုင်ပါတယ်
```

### Selection Box Colors

| Color | အဓိပ္ပာယ် |
|-------|---------|
| 🔵 Blue | Regular element |
| 🟣 Purple/Magenta | Reusable component/symbol |

### Component Purple Box မပေါ်ခြင်း

```bash
# Cmd/Ctrl + Option/Alt + K နဲ့ convert လုပ်ပြီးနောက်:
# ၁။ Element ကို deselect လုပ်ပါ
# ၂။ ပြန် select လုပ်ပါ
# ၃။ Purple highlight ပေါ်လာပါလိမ့်မယ်
```

---

## 5. Importing & Exporting

### macOS မှာ Image Import မရခြင်း

```bash
# File menu dropdown သုံးရင် မရနိုင်ပါ
# ဖြေရှင်းနည်း: drag-and-drop သုံးပါ
```

### Figma ကနေ Images Paste မရခြင်း

```bash
# Known limitation:
# Figma ကနေ copy-paste လုပ်ရင် images မပါပါ
# ဖြေရှင်းနည်း: SVG သုံးပါ ဒါမှမဟုတ် images ကို separately import လုပ်ပါ
```

### Claude Code Export မရခြင်း

```bash
# "Process exited with code 1"

# အကြောင်းရင်းများ:
# - Claude Code configuration issue
# - Authentication problem
# - Permission issue

# ဖြေရှင်းနည်း:
# ၁။ Claude Code authentication စစ်ပါ: claude
# ၂။ Permissions စစ်ပါ
# ၃။ Separate Claude Code session ထဲမှာ export ကြိုးစားပါ
# ၄။ Environment variables စစ်ပါ
```

---

## 6. MCP & AI Integration

### MCP Server Issues

```bash
# MCP server က local machine ပေါ်မှာ run ပါတယ်
# Cloud dependency မရှိပါ

# Verification:
# Cursor: Settings → Tools & MCP
# VS Code: MCP configuration စစ်ပါ
# Codex: /mcp run ပြီး Pencil ပေါ်မပေါ် ကြည့်ပါ
```

### AI Can't Access Folders

```bash
# ၁။ Folder permission restrictions စစ်ပါ
# ၂။ Access prompts တွေ accept လုပ်ပါ
# ၃။ System settings ထဲမှာ permissions update လုပ်ပါ
# ၄။ IDE/Pencil ကို appropriate permissions နဲ့ run ပါ
```

### Permission Prompt Never Appeared

```bash
# ၁။ Pencil ပြင်ပမှာ separate Claude Code session ထဲမှာ operation run ပါ
# ၂။ System notification settings စစ်ပါ
# ၃။ IDE permissions စစ်ပါ
```

---

## 7. Saving & Version Control

### No Auto-save

```bash
# Auto-save မရှိသေးပါ (future release မှာ ပါလာမယ်)

# Workarounds:
# ၁။ Cmd/Ctrl + S နဲ့ မကြာခဏ save လုပ်ပါ
# ၂။ Git commits နဲ့ version history ထားပါ
# ၃။ Save reminder ထားပါ
```

### Limited Undo/Redo

```bash
# Undo/redo က standard design editors ထက် ကန့်သတ်ထားပါတယ်

# Best practices:
# ၁။ Major changes မလုပ်ခင် save လုပ်ပါ
# ၂။ Git နဲ့ frequently commit လုပ်ပါ
# ၃။ Git history ကို revert အတွက် သုံးပါ
# ၄။ Incremental changes လုပ်ပါ
```

### No Real-time Collaboration

```bash
# Real-time multiplayer မရှိသေးပါ
# Collaboration က Git ကတဆင့်ပဲ ဖြစ်ပါတယ်

# Workflow:
# ၁။ Git branches နဲ့ parallel work လုပ်ပါ
# ၂။ Pull, edit, commit, push, create PR
# ၃။ Pull requests ထဲမှာ designs review လုပ်ပါ
```

---

## 8. Performance & Platform

### Wayland/Hyprland UI Issues (Linux)

```bash
# Known issue: Wayland/Hyprland ပေါ်မှာ UI issues ရှိနိုင်ပါတယ်

# Workarounds:
# ၁။ X11 environment သုံးပါ (ပိုတည်ငြိမ်ပါတယ်)
# ၂။ Specific issues တွေကို report လုပ်ပါ
# ၃။ Desktop app က ပိုကောင်းနိုင်ပါတယ်
```

### Windows Desktop App

```bash
# Windows desktop app မရရှိနိုင်သေးပါ
# VS Code (သို့) Cursor extension ကို သုံးပါ
```

---

## 9. Common Error Messages

| Error | အကြောင်းရင်း | ဖြေရှင်းနည်း |
|-------|-------------|-------------|
| "Claude Code not connected" | Login မဝင်ထား | `claude` CLI run ပါ |
| "Invalid API key" | Auth conflict | Env vars ရှင်းပြီး re-auth |
| "Process exited with code 1" | Export/auth issue | Claude Code config စစ်ပါ |
| "Need Cursor Pro" | Plan restriction | Cursor subscription စစ်ပါ |
| "Invite not found" | Activation issue | Extension reinstall |
| "Can't access folder" | Permissions | Folder permissions update |

---

## 10. Bug Reporting

### Report လုပ်တဲ့အခါ ပါသင့်တဲ့ အချက်အလက်များ

**Environment:**
- OS and version
- IDE (VS Code/Cursor/Desktop) and version
- Pencil version
- Claude Code CLI version

**Issue details:**
- ဘာလုပ်ချင်တာလဲ
- ဘာဖြစ်သွားတာလဲ
- Error message အတိအကျ
- Reproduce လုပ်ပုံ အဆင့်ဆင့်

**Additional:**
- Screenshots
- Console logs
- Issue ကို reproduce လုပ်နိုင်တဲ့ minimal .pen file

---

## 11. Prevention Tips

```bash
# ✅ မကြာခဏ save လုပါ (auto-save မရှိသေးပါ)
# ✅ Claude Code authenticated ဖြစ်အောင် ထားပါ
# ✅ .pen files ကို project workspace ထဲမှာ ထားပါ
# ✅ Git နဲ့ regularly commit လုပ်ပါ
# ✅ Pencil နဲ့ Claude Code ကို regularly update လုပ်ပါ
# ✅ Permission prompts တွေ accept လုပ်ပါ
# ✅ Supported workflows တွေပဲ သုံးပါ (.pen files ကို manually မပြင်ပါနဲ့)
```

---

[← Cheat Sheet](04-cheatsheet.md) | [README](README.md)
