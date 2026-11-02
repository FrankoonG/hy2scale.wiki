🌐 [English](Installation) | [中文](Installation-zh) | [한국어](Installation-ko)

# Installation

HY2 SCALE is a single binary with an embedded web UI. Run it as a Docker container (recommended) or as a native systemd service. All configuration is done in the web UI and stored in the data directory.

## Requirements

- A Linux host: Docker, or systemd for the native install. Native binaries: `amd64`, `arm64`, `armv7`, `mips64le`, `mipsle-softfloat`; Docker image and iKuai package: `amd64`, `arm64`.
- The mesh, the proxies (SOCKS5, HTTP, Shadowsocks, Trojan) and the VPN servers (WireGuard, L2TP/IPsec, IKEv2, OpenVPN) run in userspace. They need no capabilities, no `/dev/net/tun`, no `/dev/ppp` and no kernel modules; port mapping is enough.
- [Rules](Rules) apply to proxy and VPN users in every mode.
- Only these features need more:

| Feature | Needs |
|---|---|
| System capture (**This node's traffic**, **Forwarded traffic** on the Rules page) | `--network host` + `NET_ADMIN`, working iptables with TPROXY |
| Hysteria 2 server port hopping (a listen port range) | `NET_ADMIN` and working iptables |
| Child interfaces ([Interfaces](Interfaces) page) | `--network host` + `NET_RAW` (in Docker's default set) |

## Quick Start

### Docker, host network (all features)

```bash
docker run -d --name hy2scale \
  --network host --privileged \
  -v hy2scale-data:/data \
  --restart unless-stopped \
  frankoong/hy2scale:latest
```

`--privileged` can be narrowed to `--cap-add NET_ADMIN`.

### Docker, bridge mode (VPN + proxies)

```bash
docker run -d --name hy2scale \
  -p 5565:5565/tcp -p 5565:5565/udp \
  -p 500:500/udp -p 4500:4500/udp -p 1194:1194/udp -p 51820:51820/udp \
  -v hy2scale-data:/data \
  --restart unless-stopped \
  frankoong/hy2scale:latest
```

Map the port of every other service you enable (see [Ports](#ports)). The VPN servers also run with `--cap-drop ALL`. With `--cap-drop ALL` in host network mode, binding ports below 1024 needs `--cap-add NET_BIND_SERVICE` (or `net.ipv4.ip_unprivileged_port_start=0`).

### Native binary (systemd)

```bash
curl -fsSL https://raw.githubusercontent.com/FrankoonG/hy2scale/main/install.sh | sudo sh
```

The installer detects the architecture, downloads the release tarball, verifies it against the release's `checksums-sha256.txt`, installs the binary (with its release signature) to `/usr/local/bin/hy2scale` and registers the `hy2scale` systemd service (run as root, data in `/var/lib/hy2scale`). Re-running it upgrades in place.

| Variable | Default | Description |
|---|---|---|
| `HY2SCALE_VERSION` | latest release | Release tag to install, e.g. `v1.4.2` |
| `HY2SCALE_DATA_DIR` | `/var/lib/hy2scale` | Data directory |
| `HY2SCALE_BIN` | `/usr/local/bin/hy2scale` | Binary path |
| `HY2SCALE_PLATFORM` | `auto` | `linux` or `unifios` instead of detecting the platform |

Uninstall with `curl -fsSL https://raw.githubusercontent.com/FrankoonG/hy2scale/main/install.sh | sudo sh -s -- --uninstall`. The data directory is kept.

### UniFi OS

On UniFi OS gateways (e.g. UCG Fiber, UniFi OS 5.x), run the same script as root over SSH:

```bash
curl -fsSL https://raw.githubusercontent.com/FrankoonG/hy2scale/main/install.sh | sh
```

It detects UniFi OS and installs everything under `/data/hy2scale`, which survives firmware updates:

```
/data/hy2scale/
├── hy2scale     # binary (with hy2scale.sig)
├── manage.sh    # status / update / uninstall
├── env          # optional: environment for the service
├── units/       # systemd units, copied to /etc/systemd/system
└── data/        # data directory
```

- `hy2scale.service` runs `hy2scale --data /data/hy2scale/data`. The gateway's own services come first: `GOMEMLIMIT=200MiB`, `MemoryHigh=400M`, `MemoryMax=600M` (ends and restarts only hy2scale), `OOMScoreAdjust=-500`.
- `hy2scale-ensure.timer` runs 2 minutes after boot and then hourly; it restores the units after a firmware update and starts the service if it is not running.
- Environment variables (e.g. `HY2SCALE_CHILD_PARENTS=eth0.131`) go into `/data/hy2scale/env`, one `NAME=value` per line, then `systemctl restart hy2scale`. Updates keep the file.
- The web UI is on the gateway's LAN addresses: `https://<LAN address>:5565/scale/`.
- Other nodes connecting to this one need UDP 5565 allowed by a firewall policy in UniFi Network. UDP 500 / 4500 belong to UniFi's own VPN when it is on; leave hy2scale's IKEv2 and L2TP off then.

| Command | Function |
|---|---|
| `/data/hy2scale/manage.sh status` | version (and the version of an in-app upgrade), service and timer state |
| `/data/hy2scale/manage.sh update [vX.Y.Z]` | runs the installer again; latest release by default |
| `/data/hy2scale/manage.sh uninstall` | removes the service and the binary; data kept in `/data/hy2scale/data` |
| `/data/hy2scale/manage.sh uninstall --purge` | also deletes `/data/hy2scale` |

Interfaces follow the gateway's network configuration; see [Interfaces](Interfaces#unifi-os).

### iKuai v4

Install the `.ipkg` from [Releases](https://github.com/FrankoonG/hy2scale/releases) through the app store. See [iKuai v4 Installation](iKuai-v4-Installation) and [Router Systems](Router-Systems).

## First Login

Open `https://<host>:5565/scale/`. The web UI is always served over HTTPS; plain HTTP on the same port is redirected. Until you select a certificate in **Settings → Web**, the node's self-signed `default` certificate is used, so the browser shows a certificate warning.

Default login: **admin** / **admin**. The UI asks for a new password before anything else (**Settings → Account** later).

## Docker Compose

Host network:

```yaml
services:
  hy2scale:
    image: frankoong/hy2scale:latest
    container_name: hy2scale
    restart: unless-stopped
    network_mode: host
    privileged: true
    volumes:
      - hy2scale-data:/data

volumes:
  hy2scale-data:
```

Bridge mode:

```yaml
services:
  hy2scale:
    image: frankoong/hy2scale:latest
    container_name: hy2scale
    restart: unless-stopped
    ports:
      - "5565:5565/tcp"
      - "5565:5565/udp"
      - "500:500/udp"
      - "4500:4500/udp"
      - "1194:1194/udp"
      - "51820:51820/udp"
    volumes:
      - hy2scale-data:/data

volumes:
  hy2scale-data:
```

Keep a restart policy (`always` or `unless-stopped`): **Settings → Maintenance → Restart** and upgrades end the process and rely on it to come back.

## Ports

| Port | Protocol | Service |
|------|----------|---------|
| 5565 | TCP | Web UI and API (HTTPS) |
| 5565 | UDP | Hysteria 2 server (mesh peers, Hysteria 2 users) |
| 500, 4500 | UDP | IKEv2/IPsec and L2TP/IPsec |
| 1194 | UDP and/or TCP | OpenVPN (by **Transport**: UDP, TCP or UDP + TCP) |
| 51820 | UDP | WireGuard |
| 1080 | TCP | SOCKS5 |
| 8080 | TCP | HTTP proxy |
| 8388 | TCP + UDP | Shadowsocks |
| 443 | TCP | Trojan (UDP is carried inside the TLS stream) |

All listen addresses are configurable; the values above are the defaults offered by the UI. Only services you enable listen.

- IKEv2 and L2TP/IPsec share UDP 500 + 4500 and can run at the same time. L2TP runs inside IPsec, so UDP 1701 is not used.
- A Hysteria 2 listen address with a port range (for example `0.0.0.0:5565,20000-30000`) enables port hopping: the extra ports are redirected to the first one with iptables. In bridge mode also map the range (`-p 20000-30000:20000-30000/udp`) and add `--cap-add NET_ADMIN`; without iptables only the first port is reachable.
- With `--network host` every port is available without mapping. Trojan's default 443 collides with a web server on the same host; pick another port if needed.

## Network Modes

| Feature | `--network host` + `NET_ADMIN` | Bridge (port mapping) |
|---|---|---|
| Mesh relay, Web UI | ✅ | ✅ |
| SOCKS5, HTTP, Shadowsocks, Trojan | ✅ | ✅ |
| WireGuard, L2TP/IPsec, IKEv2, OpenVPN | ✅ | ✅ |
| Rules for proxy / VPN users | ✅ | ✅ |
| System capture (host traffic, forwarded traffic) | ✅ | ❌ |
| Child interfaces | ✅ | ❌ |
| Port hopping | ✅ | with `NET_ADMIN` |

The version badge under the logo in the sidebar turns red and shows **Limited** when the process has no `NET_ADMIN`. This affects only the features in the table above that need it.

## Environment Variables

| Variable | Default | Description |
|----------|---------|-------------|
| `DEBUG` | off | `true` / `1` / `yes`: verbose logs (capability and iptables detection, exit dialing, system capture) |
| `HY2SCALE_MAX_NESTED_DEPTH` | unset | Overrides the nested discovery depth limit (1–10) |
| `HY2SCALE_CHILD_PARENTS` | unset | Comma-separated interfaces that may also parent child interfaces (e.g. the veth uplink of an LXC container) |
| `LOCAL_EXIT_GATEWAY` | auto | Address used instead of the host's own IP when an exit dials this host from inside Docker (default: `host.docker.internal` when it resolves) |
| `HY2SCALE_PPROF` | unset | Opens a Go pprof listener on this address, e.g. `127.0.0.1:6060` (for diagnostics) |

Everything else is configured in the web UI and persisted in `config.yaml`.

**Time zone.** Daily / weekly / monthly user traffic resets run at 00:00 node local time. The image contains no time zone database, so `TZ=<zone>` has no effect; mount the host's zone file instead: `-v /etc/localtime:/etc/localtime:ro` (and leave `TZ` unset). Otherwise the container uses UTC.

## Data Directory

All state lives in the data directory (`/data` in Docker):

```
/data/
├── node-id          # Node name (generated on first start)
├── config.yaml      # Configuration (atomic writes)
├── history.json     # Per-peer latency / traffic history (60 days)
├── tls/             # Certificate store: <id>.crt, <id>.key, <id>.name
├── vpn/             # IKEv2 / OpenVPN server certificates, signed from the selected CA
├── ifaces/          # Child interface state (DHCP leases)
├── geoip/           # GeoIP databases (.mmdb)
├── logs/            # Stored logs (when enabled in Settings → Storage)
├── audit/           # Audit records (when enabled in Settings → Storage)
└── bin/             # Binary installed by an in-app upgrade, with its signature
```

- A self-signed certificate `default` is generated on first start and used by the Hysteria 2 server and the web UI.
- Logs and audit records are off by default. `docker logs` output is not affected. See [Audit and Logs](Audit-and-Logs).
- A backup (**Settings → Maintenance → Backup & Restore**) contains everything except `bin/`, `geoip/`, `logs/` and `audit/`; a restore skips those too.

## Command-Line Flags

| Flag | Default | Description |
|------|---------|-------------|
| `-data` | `./hy2scale` | Data directory (the Docker image passes `--data /data`) |
| `-api` | `0.0.0.0:5565` | Web UI / API listen address; overrides **Settings → Web** |
| `-base-path` | `/scale` | URL base path; overrides **Settings → Web** |
| `-version` | | Print the version and exit |

## Upgrading

### Docker

Pull the new image and recreate the container with the same options:

```bash
docker pull frankoong/hy2scale:latest
docker stop hy2scale && docker rm hy2scale
# re-run the same docker run command
```

Or upgrade in place from **Settings → Upgrade** (**Online Update** from GitHub Releases, or **Upload Package (.tar.gz)**):

- The new binary is stored in `/data/bin/` and survives container recreation. At start the image's binary hands over to it while it is newer than the image; once the image is the same version or newer, the stored binary is removed.
- A stored binary that fails to start three times in a row is abandoned and the image's version runs.
- Releases are signed. A node running an official build warns before installing a package that is unsigned or has an invalid signature (**Settings → About** shows the build origin).
- Remote nodes can be upgraded from the **Remote** dialog on the [Nodes](Nodes) page.

Configuration and data are kept in the volume.

### Native

Re-run the install script (optionally with `HY2SCALE_VERSION`), or `/data/hy2scale/manage.sh update` on UniFi OS.

**Settings → Upgrade** also works for a systemd service: the new binary is stored in `bin/` of the data directory and takes over at the restart, as in Docker. Once the installed binary is the same version or newer, the stored one is deleted at the next start.

## Building from Source

Requires Docker with BuildKit. The Dockerfile builds the frontend with Node 20 and the binary with Go 1.27 (`golang:1.27-alpine`).

```bash
git clone https://github.com/FrankoonG/hy2scale.git
cd hy2scale
docker build -t hy2scale .
```

The image contains:

- The statically linked `hy2scale` binary with the embedded web UI and the userspace VPN servers (veepin, MIT, vendored)
- iptables (nft) and iptables-legacy 1.8.3, ipset, iproute2, conntrack-tools — used only by system capture and port hopping
- An iptables bundle for iKuai hosts
- Alpine 3.19 base

`--build-arg BIN=release` packs a signed release binary from `release/` instead of building from source.
