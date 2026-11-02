🌐 [English](Home) | [中文](Home-zh) | [한국어](Home-ko)

# HY2 SCALE

A mesh relay network built on Hysteria 2 QUIC tunnels, managed from a web UI.

Nodes connect to each other directly through QUIC; each node can act as a relay, an exit, and a proxy / VPN server (SOCKS5, HTTP, Shadowsocks, Trojan, L2TP, IKEv2, OpenVPN, WireGuard). All configuration is done from the browser; there is no coordination server.

| | |
|---|---|
| Docker Hub | `frankoong/hy2scale:latest` |
| Current version | 1.4.1 |

## Quick start

Full mode (host network — everything enabled, including transparent capture of the host's traffic):

```bash
docker run -d --name hy2scale \
  --network host --privileged \
  -v hy2scale-data:/data \
  --restart unless-stopped \
  frankoong/hy2scale:latest
```

Bridge mode (VPN + proxies; policy sets route their users; no extra privileges):

```bash
docker run -d --name hy2scale \
  -p 5565:5565/tcp -p 5565:5565/udp \
  -p 500:500/udp -p 4500:4500/udp -p 1194:1194/udp -p 51820:51820/udp \
  -v hy2scale-data:/data \
  --restart unless-stopped \
  frankoong/hy2scale:latest
```

Open `https://<host>:5565/scale/` (self-signed certificate by default) — default login `admin` / `admin`. A new password is required on first login (Settings → Account).

See [Installation](Installation) for other deployment modes.

## Screenshots

A Singapore home node (`sg-home`) with peers in Tokyo, Osaka, Seoul, Hong Kong, Los Angeles, Frankfurt, Amsterdam, Toronto and London.

![Overview](images/overview.png)

![Nodes — topology](images/nodes-graph.png)

![Nodes — map](images/nodes-map.png)

## Pages

- [Installation](Installation) — Docker deployment, compose, ports, environment variables
- [Overview](Overview) — the dashboard after login
- [Nodes](Nodes) — mesh networking, topology / list / map views, nested discovery, multi-address peers, hole punching
- [Interfaces](Interfaces) — network interfaces, sub-interfaces, egress and public IP per interface
- [Rules](Rules) — condition sets and policy sets, domain sniffing, transparent capture
- [Users](Users) — users, per-user exits, traffic limits and resets, rate limits, node access
- [Proxies](Proxies) — Hysteria 2, SOCKS5, HTTP, Shadowsocks, Trojan, L2TP, IKEv2, OpenVPN
- [Endpoints](Endpoints) — WireGuard
- [TLS](TLS) — certificates and certificate authorities
- [Tools](Tools) — ping, traceroute, throughput, terminal
- [Audit and Logs](Audit-and-Logs) — connection audit and system logs
- [Settings](Settings) — network, DNS, storage, GeoIP, account, upgrade, backup
- [Router Systems](Router-Systems) — running on router distributions
- [iKuai v4 Installation](iKuai-v4-Installation) — `.ipkg` install on iKuai firmware
- [API Reference](API-Reference) — REST endpoints

## Protocols

| Protocol | Auth | Client |
|----------|------|--------|
| Hysteria 2 | shared or per-user | Hysteria 2 client |
| SOCKS5 | user/password (RFC 1929) | any SOCKS5 client |
| HTTP / HTTPS proxy | Basic auth | any HTTP proxy client |
| Shadowsocks | per-user AEAD key | SS client |
| Trojan | per-user password over TLS | Trojan client |
| L2TP/IPsec | MSCHAPv2 | built-in OS VPN |
| IKEv2/IPsec | EAP-MSCHAPv2 or PSK | built-in OS VPN |
| OpenVPN | user/password | OpenVPN client (`.ovpn` profile) |
| WireGuard | per-peer public key | WireGuard / QR import |

L2TP, IKEv2, OpenVPN, and the six application-layer proxies share a single user database; WireGuard uses its own per-peer key store. Per-user `exit_via` paths apply to every protocol in the first group.

The VPN servers (L2TP, IKEv2, OpenVPN, WireGuard) run entirely in userspace: no `--network host`, no capabilities, no devices, no kernel modules.
