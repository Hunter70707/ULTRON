> **Note:** This is an earlier ULTRON UI prototype. The main, actively developed project is **[Ultra-Ultron-UI-](https://github.com/Hunter70707/Ultra-Ultron-UI-)** — start there.

<div align="center">

# 🤖 ULTRON — AI Assistant UI

### Think • Command • Achieve

**A Hollywood-level futuristic AI assistant desktop UI for Windows — cinematic command center, holographic robot, voice panel, and 25 screens in one immersive interface.**

![ULTRON AI Assistant UI](docs/screenshot.png)

![Platform](https://img.shields.io/badge/Platform-Windows%2011-0078D6?style=for-the-badge)
![UI](https://img.shields.io/badge/UI-HTML%20%2F%20CSS%20%2F%20JS-00E5FF?style=for-the-badge)
![Wrapper](https://img.shields.io/badge/Wrapper-Go-00ADD8?style=for-the-badge)
![Free](https://img.shields.io/badge/100%25-Free-2EE66B?style=for-the-badge)

</div>

---

## ✨ What is ULTRON?

ULTRON is an **AI Assistant UI** that turns your desktop into the command center of an advanced artificial intelligence system — obsidian black, electric blue, violet and gold, with a metallic robot holding a glowing holographic Earth at its heart.

## 🚀 Quick Start (Windows)

1. Download **`ULTRON.exe`** from the [Releases](https://github.com/Hunter70707/ULTRON/releases) page
2. Double-click it — ULTRON opens in your browser
3. Keep the small black window open while using ULTRON (close it to stop)

> Windows may show a SmartScreen warning because the exe is unsigned: **More info → Run anyway**.

## 🖥️ Screens (25)

| Area | Screens |
|---|---|
| **Main** | Home Dashboard · AI Chat · Voice Assistant · Command Center |
| **Intelligence** | AI Agents · Model Center · Research Studio · Knowledge Base |
| **Computer** | Computer Control · ULTRON Browser · File Manager · Developer Studio |
| **Automation** | Workflow Builder · Automation Center · Integrations · Schedules |
| **Management** | Projects & Tasks · Memory Center · Task History · Notifications |
| **System** | System Monitor · Security Center · API & Free Usage · Settings |
| **Plus** | Authentication · Floating Assistant |

## 🎛️ Dashboard Highlights

- 🤖 Metallic AI robot with holographic Earth and rotating orbital rings
- 🎙️ Floating voice panel — *"Hey ULTRON"* (browser speech recognition)
- 📊 System Status gauges (CPU / RAM / GPU) with live network chart
- ⚡ 6 Quick Actions + Recent Activity, AI Agents and Upcoming Tasks panels
- ⌨️ `Ctrl + K` global search, collapsible sidebar, animated waveforms & starfield
- 💬 Working command routing — type *"Research AI"* and ULTRON opens Research Studio

## 🛠️ Run From Source

```bash
# Option 1 — just open the UI
# open index.html in any modern browser

# Option 2 — build the Windows exe (Go required)
GOOS=windows GOARCH=amd64 go build -o ULTRON.exe .
```

## 📁 Project Structure

```
ULTRON/
├── ULTRON.exe        # In Releases — ready-to-run Windows app
├── index.html        # Complete UI (all 25 screens)
├── main.go           # Go wrapper — serves UI + opens browser
├── assets/           # Robot hero + background artwork
└── docs/
    └── screenshot.png
```

## 📌 Status

UI shell with working navigation, chat, voice input and command routing. System gauges show sample values; real AI backend and PC control are the next milestone.

---

<div align="center">

**ULTRON — Think • Command • Achieve**

Made by [Hunter70707](https://github.com/Hunter70707)

</div>
