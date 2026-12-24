<div align="center">

<img src="assets/icon.png" width="192" alt="Tactic Remote">

# Tactic Remote

### Control AI coding agents from your iPhone or iPad

[![iOS](https://img.shields.io/badge/iOS-16.4%2B-blue.svg?style=flat&logo=apple&logoColor=white)](https://apps.apple.com/us/app/tactic-remote-ai-coding/id6758008464)
[![macOS](https://img.shields.io/badge/macOS-14.6%2B-green.svg?style=flat&logo=apple&logoColor=white)](https://github.com/TacticSpaceTech/TacticRemote/releases)
[![npm](https://img.shields.io/badge/npx-tacticremote-cb3837.svg?style=flat&logo=npm&logoColor=white)](https://www.npmjs.com/package/tacticremote)
[![App Store](https://img.shields.io/badge/App%20Store-Available-purple.svg?style=flat&logo=apple&logoColor=white)](https://apps.apple.com/us/app/tactic-remote-ai-coding/id6758008464)

[Website](https://tacticremote.com) • [Documentation](https://tacticremote.com/docs) • [Support](https://github.com/TacticSpaceTech/TacticRemote/issues)

</div>

---

> **Tactic Remote 1.18.1** opens your computer's screen on its main display, ready for touch, and brings any open Mac app to the front with one tap.

---

## Overview

Tactic Remote brings AI coding agents to your iPhone or iPad. Run Claude Code, OpenAI Codex, Sourcegraph Amp, Factory Droid, Antigravity CLI, or OpenCode on your computer, then monitor output, send prompts, approve blocking steps, review code changes, and keep long-running work moving from your mobile device.

It is built for developers who want to stay close to AI coding sessions without staying at their desk.

---

## What's New in 1.18.1

- Opening your computer's screen now goes straight to the main display, ready for touch.
- New app buttons above the picture bring any open app on your computer to the front.
- Swipe sideways with three fingers to switch displays, or desktops if you have one display.
- In Touch mode, tap an area once, then slide two fingers anywhere to scroll it.
- Messages sent to one session from two devices are no longer mixed together, and a locked Mac refuses ordinary remote input.
- Touch requires remote control permission on the computer. Switching apps and switching desktops on a single display require Tactic Remote 1.18.1 or later for Mac with Accessibility access.

| Component | Release version | Notes |
| --- | --- | --- |
| iPhone / iPad | [App Store](https://apps.apple.com/app/id6758008464) | The new gestures require iOS app version 1.18.1. Check your local App Store for availability. |
| Web App | 1.18.1 | Available at [app.tacticremote.com](https://app.tacticremote.com) |
| Mac app | 1.18.1, build 45 | Signed and notarized universal app with a built-in runtime |
| Windows app | 1.18.1 | [Microsoft Store](https://apps.microsoft.com/detail/9PMTJ7GKJ772) or unsigned Setup and Portable downloads |
| npm CLI | 1.18.1 | [npm package](https://www.npmjs.com/package/tacticremote) for macOS and Linux, ARM64 and x64 |
| Homebrew | 1.18.1 | [Homebrew formula](https://github.com/TacticSpaceTech/homebrew-tap/blob/main/Formula/tacticremote.rb) for macOS and Linux, ARM64 and x64 |

Private preview and public sharing are separate choices. Sharing requires the explicit review/consent step and is offered only where OpenAI services are available. Review does not establish that an application is secure; do not share credentials, customer records or administrative tools.

[Release notes](https://github.com/TacticSpaceTech/TacticRemote/releases/tag/v1.18.1)


---

## Features

<div align="center">

### **Portal Website Previews**
Discover running project websites, open private previews, and explicitly choose whether to create reviewed, expiring share links

### **Chat Mode for Agent Output**
Read agent messages, tool calls, Thinking sections, and streaming updates in a mobile-friendly layout

### **Quick Prompts Library**
Save common review, test, debug, and summary prompts so repeat workflows are always close

### **Mobile Git Review**
View changed files and diffs, and with 1.14.0+ hosts stage, unstage, commit, push, pull, and switch branches directly from iOS

### **Multi-Agent Sessions**
Choose Claude Code, OpenAI Codex, Sourcegraph Amp, or Factory Droid when creating a session

### **Git Worktree Workflow**
Group sibling worktrees and switch between parallel implementation branches

### **Smart Prompt Toolbar**
Auto-reveals shortcuts for blocking TUI prompts like confirmations and trust dialogs

### **Terminal Mode**
Full terminal with ANSI color support, real-time streaming, search, and keyboard submit

### **iPad-Optimized Layout**
Native split-view with hardware keyboard shortcuts

### **Cloud Speech-to-Text**
Dictate prompts in 25+ languages

### **File Uploads**
Send files from iOS to the remote server

### **Multi-Session Management**
Create, switch, and manage multiple Agent sessions

### **Remote File Browser**
Browse your computer's file system and select project directories from iOS

### **Local & Remote Access**
Connect on your local network, or use Tactic Relay with the current Mac companion or Windows 1.18 for remote access. Advanced tunnel connections remain available.

### **Push Notifications**
Get notified when an agent completes tasks or sends hook events

### **Live Activity & Widgets**
Real-time agent status on Lock Screen, Dynamic Island, and Home Screen widgets

### **App Lock**
Protect sessions with Face ID or Touch ID

</div>

---

## How It Works

```text
┌──────────────────────────────────────────────────────────────────────────┐
│                                                                          │
│   ┌─────────────────┐            WebSocket            ┌─────────────────┐│
│   │   iOS Device    │                                 │ Mac/Linux/Win   ││
│   │                 │  ◄─────────────────────────►    │                 ││
│   │  Tactic Remote  │    ws://local or wss://         │  Server (Node)  ││
│   │      App        │                                 │                 ││
│   └─────────────────┘                                 └────────┬────────┘│
│                                                                │         │
│                                                                ▼         │
│                                                       ┌─────────────────┐│
│                                                       │ Coding Agent    ││
│                                                       │Claude/Codex/Amp/││
│                                                       │      Droid      ││
│                                                       └─────────────────┘│
│                                                                          │
└──────────────────────────────────────────────────────────────────────────┘
```

**Four ways to run the server:**

| Method | Platform | Command |
|--------|----------|---------|
| **npx** | Mac / Linux | `npx tacticremote@1.18.1` |
| **Homebrew** | Mac / Linux | `brew install tacticspacetech/tap/tacticremote` |
| **Mac App** | macOS 14.6+ | Menu bar GUI with one-click start and auto-update |
| **Windows App** | Windows 10/11 x64 | Windows companion app |

---

## Quick Start

Install `tmux` and a supported agent CLI, complete that agent’s sign-in on the computer, then start the Mac/Linux host:

```bash
npx tacticremote@1.18.1
```

For native Windows, use the installer below. To use the npm CLI on Windows, run it inside WSL2.

Scan the QR code with the Tactic Remote iOS app and follow the pairing prompts. For a local connection, allow local-network access and keep both devices on a reachable network.

### Options

```text
npx tacticremote@1.18.1 [options]

  -p, --port <n>      Port to listen on          (default: 8765)
  --path <dir>        Allowed base directory      (default: $HOME)
  --api-key <key>     Override the host-generated access key
  --tunnel            Enable Cloudflare Tunnel for remote access
  --no-qr             Do not show QR code
  -h, --help          Show this help
```

### Alternative: Mac Menu Bar App

If you prefer a graphical interface:

1. **Download** the 1.18.1 DMG from [Releases](https://github.com/TacticSpaceTech/TacticRemote/releases/tag/v1.18.1) (macOS 14.6 or later)
2. **Install** by opening the DMG and dragging **Tactic Remote** to Applications
3. **Launch** from Applications; a menu bar icon will appear
4. **Start Server** from the menu bar app
5. **Connect** from Tactic Remote on your iPhone or iPad

The Mac app also provides:

- Tactic account host binding and encrypted Tactic Relay connections
- A bundled Node.js runtime for Apple Silicon and Intel Macs
- One-click Cloudflare Tunnel for remote access
- Live client count and session monitoring
- Copy server URL, tunnel address, and API key from the menu
- Server compatibility status
- Prevent Sleep while the server is running
- Language switcher for 8 languages
- Auto-start on login
- In-app update checks

### Windows companion app

Install from the [Microsoft Store](https://apps.microsoft.com/detail/9PMTJ7GKJ772) for Store-managed updates. Availability varies by market. For a direct installation, follow these steps.

1. **Download** the installer from [Releases](https://github.com/TacticSpaceTech/TacticRemote/releases/tag/v1.18.1): `TacticRemote-Windows-Setup-1.18.1.exe`
2. **Install** by running the installer (Windows 10 or 11, x64)
3. **Launch** Tactic Remote from the Start menu
4. **Start Server** from the app window
5. **Connect** from Tactic Remote on your iPhone or iPad

Windows installation notes

- Windows may show a SmartScreen warning for the unsigned download. Download from the official release page and follow your device’s security policy.
- The Setup installer is suitable for everyday use and upgrades. The Portable download runs without installation.
- Auto-update is not yet enabled — new versions install manually
- Please report issues at [the issue tracker](https://github.com/TacticSpaceTech/TacticRemote/issues)

---

## Download

<table align="center">
<tr>
<td align="center" width="25%">
<b>iOS App</b><br>
<i>iPhone / iPad</i><br><br>
<a href="https://apps.apple.com/us/app/tactic-remote-ai-coding/id6758008464">
<img src="https://developer.apple.com/assets/elements/badges/download-on-the-app-store.svg" width="160" alt="Download on App Store">
</a>
</td>
<td align="center" width="25%">
<b>Mac App</b><br>
<i>macOS 14.6+ · 1.18.1</i><br><br>
<a href="https://github.com/TacticSpaceTech/TacticRemote/releases/download/v1.18.1/TacticRemote-Mac-1.18.1.dmg">
<img src="https://img.shields.io/badge/Download-DMG-success.svg?style=for-the-badge&logo=apple" width="160" alt="Download DMG">
</a>
</td>
<td align="center" width="25%">
<b>Windows App</b><br>
<i>Windows 10/11 · 1.18.1</i><br><br>
<a href="https://github.com/TacticSpaceTech/TacticRemote/releases/download/v1.18.1/TacticRemote-Windows-Setup-1.18.1.exe">
<img src="https://img.shields.io/badge/Download-EXE-orange.svg?style=for-the-badge&logo=windows" width="160" alt="Download Windows Installer">
</a><br>
<a href="https://github.com/TacticSpaceTech/TacticRemote/releases/download/v1.18.1/TacticRemote-Windows-Portable-1.18.1.exe">Portable (no install)</a>
</td>
<td align="center" width="25%">
<b>CLI</b><br>
<i>Mac / Linux</i><br><br>
<code>npx tacticremote@1.18.1</code><br>
<a href="https://github.com/TacticSpaceTech/homebrew-tap/blob/main/Formula/tacticremote.rb">Homebrew 1.18.1</a>
</td>
</tr>
</table>

---

## Requirements

| Platform | Minimum Version | Notes |
|----------|----------------|-------|
| **iOS** | 16.4 | iPhone or iPad |
| **macOS** | 14.6 Sonoma | Mac app; supports Apple Silicon and Intel |
| **Windows** | 10 or 11 (x64) | For Windows companion app |
| **Linux** | Any | For CLI (`npx tacticremote@1.18.1`) |
| **Node.js** | See the CLI package requirements | Included in the Mac companion; no separate Node.js installation needed for the DMG |
| **tmux** | Latest | Required by Mac/Linux backends; auto-installed by the Mac app or Homebrew |
| **AI coding agent CLI** | Latest | Install and sign in to at least one: Claude Code, OpenAI Codex, Sourcegraph Amp, or Factory Droid |

---

## Connection Modes

### Local Network

For a direct connection, update both devices to 1.17 or later, join the same trusted network, and scan the pairing code on the computer. If only one device has been updated, use an existing Tactic Relay pairing until both are ready. Avoid retrying a saved LAN connection with an older client.

### Tactic Relay

Use the current Mac companion or Windows 1.18 to bind your computer to your Tactic account and enable Relay. On iPhone or iPad, sign in to the same account, select the computer, and follow the connection prompts. Keep the host computer running and online.

Relay transfers end-to-end encrypted terminal and file data. Your Agent tools continue to use the credentials configured on the host computer; signing in to Tactic does not copy Agent credentials between computers.

### Public Access with Cloudflare Tunnel

Connect from anywhere using a secure tunnel, without opening ports on your machine:

```bash
npx tacticremote@1.18.1 --tunnel
```

The server generates a `wss://` URL automatically. Use this URL in the iOS app.

---

## Security

### Local connection keys

The CLI generates a private key on first use and reuses it on restart. For a new setup, run `npx tacticremote@1.18.1` without `--api-key` and scan the QR code on your computer. Keep the code private.

If you used LAN before 1.17, rotate the key after both devices are updated and scan the new code. A custom LAN key must be random and contain 32–256 printable ASCII characters without spaces. A shorter key disables direct LAN connections.

### Path Restrictions

File operations are restricted to your home directory by default. Customize the allowed base path:

```bash
npx tacticremote@1.18.1 --path "/Users/yourname/Projects"
```

### Tactic Relay

Tactic Relay forwards end-to-end encrypted terminal and file data. Account binding manages access to the host; it does not move your projects or Agent credentials to another computer.

### Cloudflare Tunnel

Tunnel access uses Cloudflare's secure tunnel with TLS encryption, so you do not need to open inbound ports.

---

## Troubleshooting

### Cannot connect to server

- For local connections, verify your computer and iOS device are on the same network and the firewall allows the server port (8765 by default).
- For Tactic Relay, verify the host is bound to the expected account, Relay is online, and the host computer is awake.
- Confirm the server is running: `lsof -i :8765` on Mac/Linux or `Get-NetTCPConnection -LocalPort 8765` in Windows PowerShell

### Connection drops frequently

- Check the network connection on both devices and keep the host computer awake.
- For Relay, check the companion's Relay status and select the computer again after connectivity returns.

### Agent not starting

- Ensure your selected agent CLI is installed and signed in: `claude --version`, `codex --version`, `amp --version`, or `droid --version`
- On Mac/Linux, check tmux is available: `tmux -V`. Windows uses its own terminal backend and does not require tmux.
- Verify the working directory exists

---

## Documentation

Visit [tacticremote.com](https://tacticremote.com) for:
- Visual setup guides
- Advanced configuration
- Troubleshooting tips
- Release notes

---

## License

This software is proprietary. See [LICENSE](LICENSE) for details.

---

## Support

- [Report Issues](https://github.com/TacticSpaceTech/TacticRemote/issues)
- [Discussions](https://github.com/TacticSpaceTech/TacticRemote/discussions)
- [Website](https://tacticremote.com)

---

<div align="center">

Copyright 2025-2026 [TacticSpace Tech](https://tacticspacetech.com/). All rights reserved.

</div>
