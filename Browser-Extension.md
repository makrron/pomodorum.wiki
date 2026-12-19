# Browser Extension (Manifest V3)

The companion **Pomodorum WebExtension** (`apps/pomodorum-extension`) blocks distracting websites during active focus sessions in **Chrome**, **Brave**, **Edge**, **Firefox**, and **LibreWolf**.

## Features

- **Path-level rules & allowlists**: Block specific paths (e.g., `youtube.com/shorts`) while allowing productive paths on the same domain.
- **Live countdown badge**: Shows remaining focus minutes right on the extension icon.
- **Strict fail-open behavior**: If the desktop app is closed or unreachable, the extension never traps you or breaks browsing.
- **Sync telemetry**: Displays connection status to the local desktop bridge.

## How It Connects

The extension pairs with the Pomodorum desktop app over a local-only HTTP bridge:
```text
http://127.0.0.1:47821
```
All communication stays strictly on `localhost` — no browser history or URLs ever leave your machine.

## Installation

1. Download `pomodorum-extension-v*.zip` (Chromium browsers) or `.xpi` (Firefox-based browsers) from [GitHub Releases](https://github.com/makrron/pomodorum/releases).
2. **Chrome / Brave / Edge**:
   - Extract the `.zip` archive.
   - Open `chrome://extensions` (or `brave://extensions` / `edge://extensions`).
   - Enable **Developer mode**.
   - Click **Load unpacked** and select the extracted folder.
3. **Firefox / LibreWolf**:
   - Open `about:debugging#/runtime/this-firefox` -> **Load Temporary Add-on** (or install the signed `.xpi` when available).
4. Open **Pomodorum Desktop → Settings → Blocker / Browser Extension** to pair and configure your blocklist and allowlist rules.
