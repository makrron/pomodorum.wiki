# Welcome to the Pomodorum Wiki

**Pomodorum** is a calm, local-first deep work and Pomodoro suite built with **Rust**, **Tauri v2**, **React**, and **SQLite**. Everything runs offline first with zero third-party telemetry, optional zero-knowledge end-to-end encryption (E2EE), a self-hosted web app, a companion browser extension, and an MCP server for AI assistants.

## Guides

| Guide | Topics Covered |
| :--- | :--- |
| [[Self-Hosting (Docker & Umbrel)|Self-Hosting-Docker-and-Umbrel]] | Running `pomodorum-sync-server`, `pomodorum-web`, and optional `pomodorum-mcp` via Docker Compose or Umbrel |
| [[Sync & E2EE|Sync-and-E2EE]] | Delta sync transports, live session SSE, and Argon2id + XChaCha20-Poly1305 encryption |
| [[AI Assistants (MCP)|MCP-AI-Assistants]] | Connecting Claude Desktop, Cursor, or remote AI clients via `stdio` or authenticated HTTP/SSE |
| [[Browser Extension|Browser-Extension]] | Installing and pairing the Manifest V3 distraction-blocking extension |
| [[Calendars (CalDAV & ICS)|Calendars-CalDAV-ICS]] | Connecting CalDAV servers, ICS/Webcal feeds, and native OS calendars |

## Core Principles

1. **Local-First**: All timers, tasks, notes, and analytics live in a local SQLite WAL database on your device.
2. **Zero Telemetry**: No tracking, analytics beacons, or mandatory cloud accounts.
3. **Private Multi-Device Sync**: Sync through an append-only folder, your own `pomodorum-sync-server`, or direct P2P over LAN/Tailscale — never by syncing raw `.db` files.
4. **Open Source**: Licensed under **GNU AGPLv3 or later** (`AGPL-3.0-or-later`).

## Quick Downloads

- **Desktop & CLI binaries**: [GitHub Releases](https://github.com/makrron/pomodorum/releases)
- **Container images (`amd64` & `arm64`)**:
  - `ghcr.io/makrron/pomodorum-sync-server`
  - `ghcr.io/makrron/pomodorum-web`
  - `ghcr.io/makrron/pomodorum-mcp`
