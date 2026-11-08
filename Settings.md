🌐 [English](Settings) | [中文](Settings-zh) | [한국어](Settings-ko)

# Settings

The Settings page holds everything about the node itself that is not mesh, users, rules or certificates. It has nine tabs: **Network**, **DNS**, **Nested**, **Web**, **Storage**, **Account**, **Upgrade**, **Maintenance** and **About**.

![Settings — Network tab](images/settings.png)

Node name, exit-node flag and the Hysteria 2 user-auth switch are on the [Nodes](Nodes) page in the Edit Self dialog; **Allow User Auth** also appears on the [Proxies → Hysteria 2](Proxies) tab.

Network, DNS and Nested settings apply as soon as they are saved (*Saved — applied live.*).

## Network

| Field | Description |
|-------|-------------|
| Allow password-less admin via relay | admin requests that arrive over an authenticated peer relay (remote management from another node) skip login. Off by default. |
| Accept punched connections | nodes that reach this one through the mesh may set up a direct hole-punched connection (see [Nodes → Hole punching](Nodes#hole-punching)). Off by default. |
| Accept shared users | other nodes may share users to this one (see [Users → Shared users](Users#shared-users)). Off by default; users already shared here keep syncing when it is off. |
| No-path grace | how long a Quality / Aggregate connection survives without any working path to its exit before it is closed. 3–300 s, default 15 s. |

### Public IP Detection

Each interface's public address is detected and shown on [Interfaces](Interfaces) and to peers.

| Field | Description |
|-------|-------------|
| Method | **Public services**, or **Peer-assisted + public services** (peers report the address they see first) |
| Interval | seconds between checks, at least 60; default 600 |
| Servers | `stun:host:port` or `https://…` entries, tried in order; empty uses the built-in list (Cloudflare and Google STUN, Cloudflare trace, ipify, then China-oriented services) |

Saving re-runs the detection immediately.

## DNS

| Field | Description |
|-------|-------------|
| DNS Server | comma-separated upstream servers, e.g. `8.8.8.8,1.1.1.1`. Pushed to VPN clients (L2TP / IKEv2 / OpenVPN / WireGuard), used by the DNS resolver below and by the DNS proxy of [system traffic capture](Rules#direct-entry-and-system-traffic). |

### DNS Resolver

hy2scale's own name lookups use the upstream servers above instead of the host's `resolv.conf`.

| Field | Default |
|-------|---------|
| Enabled | on |
| Cache TTL | 300 s |
| Negative cache TTL | 30 s |
| Cache size (entries) | 1024 |
| Query timeout | 3000 ms |

## Nested

**Nested Discovery Settings** are the limits of the nested peer cache. They are safety limits against misconfiguration or hostile peers and normally need no change.

| Field | Default | Range |
|-------|---------|-------|
| Max nested depth | 5 | 1–10 |
| Max nodes per listPeers response | 1024 | 1–65536 |
| Max sub-peer cache entries | 5000 | 1–100000 |
| Max listPeers payload accepted, bytes | 1048576 | 1024–16777216 |
| Max concurrent SubPeers fetches | 8 | 1–64 |

**Restore Defaults** fills in the defaults; **Save** applies them from the next refresh.

## Web

| Field | Description |
|-------|-------------|
| Listen Address | address of the web UI, e.g. `:5565`. Takes effect after a restart. |
| Base Path | URL prefix, e.g. `/scale`. Takes effect after a restart. |
| Force HTTPS | always on: the web UI is served over HTTPS only. Plain HTTP on the same port is redirected to HTTPS. |
| HTTPS Certificate | a certificate from the [TLS](TLS) page; **Default** uses the certificate with id `default`, else a self-signed one generated in memory. Applies to new connections without a restart. |
| Session Timeout (hours) | idle time before a web session expires; default 12 |

Restart the node from [Maintenance](#maintenance) after changing the listen address or base path.

## Storage

![Settings — Storage tab](images/settings-storage.png)

### Logs and Audit

Two cards control what the node keeps on disk; both are off by default. See [Audit and Logs](Audit-and-Logs) for the pages that show them.

| Field | Description |
|-------|-------------|
| Keep on this node | turns recording on or off; saved immediately |
| Retention | days to keep, 1–3650 (default: logs 7, audit 30) |
| Size limit | MB (default: logs 100, audit 512) |
| Clear | deletes everything stored of that kind |

The card header shows the space used. While logs or audit are off, the matching sidebar item is greyed out. Turning a feature off keeps what was stored.

### GeoIP Database

A MaxMind-format database (`.mmdb`) provides country flags, locations and ASNs of addresses. It is used by the [Nodes](Nodes) map view, the flags next to addresses (Overview, Nodes, Interfaces, Tools, Audit), the location blocks of [audit](Audit-and-Logs) flow details, and the **Country** / **ASN** fields of [policy conditions](Rules#fields). Without a database none of these show, and everything else works. No database is bundled.

The segmented control in the card header picks the mode:

| Mode | Behaviour |
|------|-----------|
| **Manual** | upload databases yourself. Drop a file on the card and click **Upload**; accepted: `.mmdb`, `.mmdb.gz`, `.tar.gz` (MaxMind's release archive), up to 300 MB. The kind (**City**, **Country**, **ASN**) is detected from the file; one database per kind, a new upload replaces the old one. **Delete** removes one. |
| **Automatic** | kept up to date from DB-IP Lite (city + ASN, monthly) with IPLocate (country + ASN, daily) as a fallback. The first check runs 30–60 s after start, then about every 24 h; after a failed check it retries in about 1 h. The card shows **Source** (*primary* / *fallback*), **Status**, **Last update** and **Next check**; **Check now** starts a check. Uploads and deletes are disabled. |

Each loaded database is listed with its kind, type, build date, size and source. Lookups combine all loaded databases (a city database also answers country questions). Compatible databases include MaxMind GeoLite2 / GeoIP2, DB-IP Lite, IPLocate and ipinfo lite; their licences apply. **About → Data** shows the attribution required by the database in use.

GeoIP databases are stored in `/data/geoip/` and are not part of backups.

## Account

**Change Password** changes the admin password and, optionally, the username: **Current Password**, **New Username (optional)**, **New Password** (with a generator) and **Confirm Password**, then **Update**. Passwords are SHA-256-hashed in the browser before they are sent. After a change the browser returns to the login page.

While the node still uses the default password, every other page is disabled and this tab asks for a new password first.

> **Warning** — there is no password recovery. If the password is lost, stop the container, set `web_password` in `/data/config.yaml` to the output of `echo -n 'newpassword' | sha256sum`, and start it again.

## Upgrade

![Settings — Upgrade tab](images/settings-upgrade.png)

**Upgrade Binary** shows **Current Platform** (e.g. `linux/amd64`) and **Current Version**.

### Online update

The node checks the project's latest GitHub release and the button follows the job:

| Button | State |
|--------|-------|
| **Check for Updates** | no newer release known; checks now |
| **Online Update** | a newer release exists; downloads the package for this platform |
| **Downloading… N%** | download in progress |
| **Apply Update** | downloaded; replaces the binary and restarts after a confirmation |
| **Applying…** | installing; the page reloads when the node is back |

**Latest** shows the newest release, with *up to date* when it matches. Progress is shared by all open admin sessions. The sidebar version badge marks a new version too; its menu offers the same button, **Upload package** and a link to these settings.

### Automatic update

Off by default. When on, the node looks for a new stable release once a day at **Update time** (node local time); within an hour of that time it tries again every 10 minutes if an attempt fails. A new release is downloaded, must be an official build, is installed and the node restarts. The card shows the last run.

**Fetch from updated nodes**: when the release cannot be fetched (for example GitHub is unreachable), the node takes it from a node it reaches that already runs a newer stable release, over the fastest path first. The other node serves its binary only over the mesh, only as an official build of the same platform; the binary is checked as an online update is.

### Upload package

**Upload Package (.tar.gz)** installs a release archive `hy2scale-<platform>.tar.gz` (`.tar.gz` / `.tgz`). The binary in it must match the current platform.

### Official builds

Every binary published by the project's release workflow is signed (Ed25519; the signature file `<binary>.sig` ships in the release archive and in the Docker image). **About** shows **Official build** or **Self-built**.

- An online update must be an official build; anything else is refused as tampered.
- On a node running an official build, uploading a package that is not signed (or whose signature does not hold) shows *Not an official build*; **Install anyway** installs it.
- A self-built node installs any package without asking.

### Where the binary goes

In a container the new binary is stored in `/data/bin/` and started on every start while it is newer than the image's own binary, so an in-app upgrade survives recreating the container. Once the image is updated to the same or a newer version, the stored binary is removed. An in-app install must therefore be newer than the running version.

Upgrading from the web UI is available in Docker deployments and systemd services (native install, UniFi OS); see [Upgrading](Installation#upgrading). Other installs replace the binary and restart the service. Remote nodes can be upgraded from the [Nodes](Nodes) page.

## Maintenance

### Backup & Restore

- **Download Backup** — a `.tar` archive of `/data`: all settings (`config.yaml`), certificates and the node identity. GeoIP databases, kept logs and audit records and a stored upgrade binary are left out.
- **Restore from File** — uploads such an archive (up to 50 MB), overwrites the configuration and restarts the panel. Used for migrating to a new host or recovering.

### Restart

**Restart** restarts the node process after a confirmation; active connections drop. The page reloads once the node answers again.

## About

The project's links (source, wiki, issues, releases, Docker Hub), the build (version, commit, commit time, Go version, platform; **Modified** marks a build from uncommitted changes), the projects hy2scale is built on, **Data** attributions (GeoIP publishers, Natural Earth map data) and **Licenses**.

hy2scale is released under GPL-3.0-or-later. The licence list has two views: **Native components** bundled in the image (iptables, the patched VPN library, …) with versions and licences, and **Go dependencies** compiled into the binary.

## Limited mode

The sidebar version badge shows **Limited** when the node runs without `NET_ADMIN`. Proxies, VPN servers, WireGuard, users and policy sets for those connections work as usual; features that change the host network are unavailable: [system traffic capture](Rules#direct-entry-and-system-traffic), interface management on [Interfaces](Interfaces) and port hopping. Each feature shows its own reason where it is greyed out. Grant `NET_ADMIN` (and host networking for system traffic) and recreate the container to lift it.

## Language and theme

Three languages ship: **English**, **中文**, **한국어**. Language and theme (**System**, **Dark**, **Light**) are in the account menu at the top right, and on the login page.

## Auto-reload

Every open tab polls `/api/build-id` (every 60 s and when the window gets focus). When the node serves a different build, the tab reloads to load the new UI.

## Debug mode

Set `DEBUG=true` on the container for verbose logging: capability checks, iptables commands and per-flow tracing.

```bash
docker run -d --name hy2scale \
  -e DEBUG=true \
  --network host --cap-add NET_ADMIN \
  -v hy2scale-data:/data \
  frankoong/hy2scale:latest
```

> Use it only while troubleshooting; it produces a lot of output.

## Configuration file

Everything persists to `/data/config.yaml`, written atomically (temporary file + rename). Use the web UI or the [REST API](API-Reference) rather than editing it by hand; editing it with the node stopped remains possible for recovery.
