# scoop-magentical

Scoop bucket for [Magentical](https://magentical.app) — Windows service (`magentical-server`) and `mgtl` CLI for controlling local AI coding CLIs from your phone.

📖 **[Windows setup guide →](https://magentical.app/docs/setup/windows)** · 📦 **[All downloads →](https://magentical.app/downloads)**

---

## Supported Coding CLIs

Install and sign in to at least one supported coding CLI on your Windows PC:

- **Kiro CLI** (`kiro-cli`)
- **Antigravity CLI** (`agy`)
- **Codex CLI** (`codex` + `codex-acp`)
- **Claude Code CLI** (`claude` + `claude-agent-acp`)
- **GitHub Copilot CLI** (`copilot`)
- **Grok Build CLI** (`grok`)

---

## Quick Install

```powershell
scoop bucket add magentical https://github.com/JoeDorseyJr/scoop-magentical
scoop install magentical-server
mgtl setup
```

`mgtl setup` sets your projects folder and registers a user-level login startup task (no admin rights required). Then open `http://localhost:7765/pair`, right-click the system tray icon → **Scan to Pair**, or run `mgtl pair` to connect your phone via QR code or 6-character PIN.

---

## Mobile App

- **Android:** Download the latest `magentical-v*.apk` from [magentical.app/downloads](https://magentical.app/downloads) or [Magentical Releases](https://github.com/JoeDorseyJr/magentical-releases/releases/latest) and open it on your device.
- **iOS:** Install via TestFlight ([iOS setup guide](https://magentical.app/docs/setup/ios)).

---

## CLI Usage (`mgtl`)

```powershell
mgtl status    # check daemon health and connection status
mgtl pair      # display pairing banner, QR code, and PIN in terminal
mgtl logs      # tail recent daemon logs
mgtl start     # start daemon service
mgtl stop      # stop daemon service
```

---

## Update

```powershell
scoop update magentical-server
```

---

## Uninstall

```powershell
schtasks /delete /tn "MagenticalServer" /f
scoop uninstall magentical-server
```
