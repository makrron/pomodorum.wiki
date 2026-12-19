# Sync & End-to-End Encryption (E2EE)

Pomodorum uses a **local-first, delta-based synchronization engine**. Every mutation made to synced entities is written into SQLite alongside an entry in the transactional `sync_outbox` table inside the same database transaction.

> **Important:** Never synchronize `pomodorum.db`, `pomodorum.db-wal`, or `pomodorum.db-shm` directly using cloud drives or Syncthing across devices. Concurrent SQLite writes across machines cause corruption. Always use one of the three transports below.

## Supported Transports

### 1. Self-Hosted Sync Server (`pomodorum-sync-server`)
Recommended for multi-device setups (desktop + web + mobile/laptop).
- Pushes and pulls incremental delta envelopes over HTTP.
- Supports **live session synchronization** via Server-Sent Events (SSE) so starting/pausing a timer reflects across connected clients.
- Supports **LAN ↔ Tailscale fallback** URLs so devices stay synced both at home and remotely.
- Includes an embedded observability dashboard at `GET /` on port `8787`.

### 2. Append-Only Folder (`.pds` Delta Files)
Ideal if you already use Syncthing, Nextcloud, iCloud Drive, or Dropbox.
- Each device writes immutable delta files (`.pds`) into a shared folder.
- No central server required.
- Safe for concurrent offline edits — conflicts are merged deterministically.

### 3. Direct P2P (LAN mDNS-SD / Tailscale)
- Devices discover peers on the local network via mDNS-SD (or connect directly over Tailscale) and exchange delta envelopes directly.

## End-to-End Encryption (E2EE)

When you configure an **E2EE passphrase** on your devices (and optionally via `WEB_E2EE_PASSPHRASE` on `pomodorum-web`):
- Key derivation uses **Argon2id** + **HKDF-SHA256**.
- Envelopes are encrypted client-side with **XChaCha20-Poly1305** before leaving your device.
- The sync server only stores opaque ciphertext blobs and cannot read your tasks, notes, sessions, or categories.

### Best Practices
- Use the **exact same passphrase** on every device you want to synchronize.
- Store your passphrase in a password manager — there is no recovery backdoor because the server never sees it.
- Keep `SYNC_PAIRING_SECRET` separate from your E2EE passphrase: the pairing secret authenticates API access to the server, while the passphrase encrypts your data.
