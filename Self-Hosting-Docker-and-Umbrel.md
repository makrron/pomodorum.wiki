# Self-Hosting (Docker & Umbrel)

Pomodorum ships a unified multi-service stack under `umbrel-app/` that works on both standard **Docker Compose** hosts and **Umbrel**.

## Services Included

| Service | Default Port | Purpose |
| :--- | :---: | :--- |
| **`pomodorum-sync-server`** | `8787` | Zero-knowledge E2EE delta sync hub, live session SSE stream, and embedded dashboard (`GET /`) |
| **`pomodorum-web`** | `8788` | Full web UI backed by Rust `AppService` + SQLite WAL, connected internally to `sync-server` |
| **`pomodorum-mcp`** *(optional profile `mcp`)* | `8789` | Remote MCP Streamable HTTP / SSE server protected by a Bearer token |

Multi-architecture images (`linux/amd64` and `linux/arm64`) are published to GHCR:
- `ghcr.io/makrron/pomodorum-sync-server`
- `ghcr.io/makrron/pomodorum-web`
- `ghcr.io/makrron/pomodorum-mcp`

## Quick Start (Docker Compose)

```bash
cd umbrel-app
cp .env.example .env
# Edit .env with your secrets before starting

# Start sync-server + web app
docker compose up -d

# Or include the optional remote MCP server
docker compose --profile mcp up -d
```

Once running:
- Open `http://<your-server>:8788` for **Pomodorum Web**.
- Open `http://<your-server>:8787` for the **Sync Server Dashboard**.

## Environment Variables

| Variable | Service | Default | Description |
| :--- | :--- | :--- | :--- |
| `SYNC_PAIRING_SECRET` | `sync-server`, `web` | *(required)* | Shared secret required to pair devices and authenticate dashboard APIs |
| `SYNC_MAINTENANCE_INTERVAL_SECS` | `sync-server` | `21600` (6h) | Interval for envelope compaction and SQLite WAL checkpointing |
| `SYNC_COMPACT_KEEP_TAIL` | `sync-server` | `50` | Minimum number of recent envelopes retained after compaction |
| `WEB_E2EE_PASSPHRASE` | `web` | *(optional)* | Passphrase used to encrypt/decrypt sync envelopes (can also be configured in the web UI) |
| `MCP_AUTH_TOKEN` | `web`, `mcp` | *(required for MCP)* | Bearer token protecting `/mcp`, `/sse`, and the internal live bridge |

## Updating & Backups

- **Update images**:
  ```bash
  docker compose pull && docker compose up -d
  ```
- **Persistence**: Back up the mounted Docker data volume containing SQLite databases. Because both services use SQLite WAL mode, stop the containers or trigger a backup snapshot (`VACUUM INTO`) before copying database files.
- **Health checks**:
  - Sync Server: `GET /health` on `:8787`
  - Web App: `GET /health` on `:8788`
  - MCP Server: `GET /health` on `:8789`

> **Note:** Expose Pomodorum behind a reverse proxy (HTTPS) or a private VPN such as Tailscale/WireGuard when accessing it outside your local network.
