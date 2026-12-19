# Calendars (CalDAV, ICS & Native OS)

Pomodorum's **24h editable timeline** integrates with your existing calendars so you can time-block focus sessions around real meetings and commitments.

## Supported Integrations

### 1. CalDAV (Bidirectional, RFC 4791)
Works with Nextcloud, Radicale, Fastmail, Baïkal, iCloud (with app-specific password), and other standard CalDAV servers.
- Automatic multi-calendar discovery.
- Timezone-aware recurrence handling (`TZID` / DST transitions and `RECURRENCE-ID` overrides via `chrono-tz`).
- Credentials are stored locally — never shared with third parties.

### 2. ICS / Webcal Feeds (Read-Only)
Subscribe to any public or private `.ics` / `webcal://` URL (e.g., Google Calendar private ICS link, Outlook published calendar, team schedules).
- Uses conditional **ETag** requests to minimize bandwidth and refresh quickly.

### 3. Native OS Calendars
Where supported by the operating system, Pomodorum can read native calendar providers via its platform adapters. Availability is automatically reported through `PlatformCapabilities`.

## Tips

- **Time Budget**: Events imported onto your daily timeline count against your available focus hours so you get a realistic daily **Time Budget**.
- **Privacy**: Calendar polling happens directly from your device (or your self-hosted `pomodorum-web` container).
- **Troubleshooting CalDAV**:
  - Verify the server URL points to the CalDAV root or user principal URL (with `https://` when outside LAN).
  - For providers with 2FA (iCloud, Fastmail, Nextcloud), create an **app-specific password**.
