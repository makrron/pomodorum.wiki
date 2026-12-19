# AI Assistants (MCP)

`pomodorum-mcp` implements the **Model Context Protocol (MCP)** so AI assistants (Claude Desktop, Cursor, and other MCP-compatible clients) can inspect your schedule, create or update tasks, review analytics, and help plan deep work sessions.

## Local Mode (`--stdio`)

Use `stdio` when your AI client runs on the same machine as the Pomodorum desktop app:

```json
{
  "mcpServers": {
    "pomodorum": {
      "command": "/path/to/pomodorum-mcp",
      "args": []
    }
  }
}
```

How it works:
- If the **desktop app is running**, `pomodorum-mcp` connects through an authenticated local bridge (`127.0.0.1`) so every change shows up immediately in the UI.
- If the **desktop app is closed**, it safely falls back to the local SQLite WAL database.

Pre-built binaries are included in [GitHub Releases](https://github.com/makrron/pomodorum/releases):
- `pomodorum-mcp-linux-amd64`
- `pomodorum-mcp-windows-amd64.exe`
- `pomodorum-mcp-macos-universal` (Apple Silicon & Intel)

## Remote Mode (`--http`)

Run `pomodorum-mcp` on a server (or via the `mcp` profile in `umbrel-app/docker-compose.yml`) to connect AI clients over LAN or Tailscale:

```bash
pomodorum-mcp \
  --http 0.0.0.0:8789 \
  --auth-token "$MCP_AUTH_TOKEN" \
  --data-dir /data/web
```

### Endpoints

| Method & Path | Auth | Description |
| :--- | :---: | :--- |
| `POST / GET / DELETE /mcp` | Bearer Token | Streamable HTTP MCP transport |
| `GET /sse` & `POST /messages?sessionId=<id>` | Bearer Token | Legacy SSE MCP transport |
| `GET /health` | None | Health check |

Pass the header on every authenticated request:
```text
Authorization: Bearer <MCP_AUTH_TOKEN>
```

### Security Notes
- Always generate a strong random `MCP_AUTH_TOKEN`.
- Never expose port `8789` directly to the public internet without TLS and access control (prefer a private VPN such as Tailscale/WireGuard or an authenticated reverse proxy).
- Actions that could disrupt active work follow human-in-the-loop guardrails.
